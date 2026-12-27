---
title: "ডেটাবেস ইন্টিগ্রেশন"
sidebar:
  order: 10
---

বাস্তবের বেশিরভাগ Gin অ্যাপ্লিকেশনে ডেটাবেস লাগে। ডেটাবেস অ্যাক্সেস কীভাবে গুছিয়ে সাজাবেন, কানেকশন পুলিং কনফিগার করবেন এবং কোন প্যাটার্নে হ্যান্ডলার টেস্টযোগ্য ও কানেকশন সুস্থ থাকবে, তা এই গাইডে দেখানো হয়েছে।

## Gin-এর সঙ্গে database/sql ব্যবহার

Go-এর স্ট্যান্ডার্ড লাইব্রেরির `database/sql` প্যাকেজ Gin-এর সঙ্গে ভালোভাবে কাজ করে। `main`-এ একবার কানেকশন খুলে তা হ্যান্ডলারগুলোতে পাঠান।

```go
package main

import (
	"database/sql"
	"log"
	"net/http"

	"github.com/gin-gonic/gin"
	_ "github.com/lib/pq"
)

func main() {
	db, err := sql.Open("postgres", "host=localhost port=5432 user=app dbname=mydb sslmode=disable")
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	// Verify the connection is alive
	if err := db.Ping(); err != nil {
		log.Fatal(err)
	}

	r := gin.Default()

	r.GET("/users/:id", func(c *gin.Context) {
		var name string
		err := db.QueryRowContext(c.Request.Context(), "SELECT name FROM users WHERE id = $1", c.Param("id")).Scan(&name)
		if err == sql.ErrNoRows {
			c.JSON(http.StatusNotFound, gin.H{"error": "user not found"})
			return
		}
		if err != nil {
			c.JSON(http.StatusInternalServerError, gin.H{"error": "database error"})
			return
		}
		c.JSON(http.StatusOK, gin.H{"name": name})
	})

	r.Run(":8080")
}
```

ডেটাবেস কলে সবসময় `c.Request.Context()` পাঠান, যাতে ক্লায়েন্ট সংযোগ বিচ্ছিন্ন করলে কোয়েরি স্বয়ংক্রিয়ভাবে বাতিল হয়।

## কানেকশন পুলিং কনফিগারেশন

`database/sql` প্যাকেজ নিজেই ভেতরে একটি কানেকশন পুল রাখে। প্রোডাকশনে আপনার ডেটাবেস ও ট্রাফিকের ধরন অনুযায়ী পুলটি কনফিগার করুন।

```go
db, err := sql.Open("postgres", dsn)
if err != nil {
	log.Fatal(err)
}

// Maximum number of open connections to the database.
db.SetMaxOpenConns(25)

// Maximum number of idle connections retained in the pool.
db.SetMaxIdleConns(10)

// Maximum amount of time a connection may be reused.
db.SetConnMaxLifetime(5 * time.Minute)

// Maximum amount of time a connection may sit idle before being closed.
db.SetConnMaxIdleTime(1 * time.Minute)
```

- `SetMaxOpenConns` বেশি লোডের সময় আপনার অ্যাপ্লিকেশনকে ডেটাবেস সার্ভারের ওপর অতিরিক্ত চাপ ফেলতে দেয় না।
- `SetMaxIdleConns` কিছু কানেকশন প্রস্তুত রাখে, ফলে নতুন রিকোয়েস্টে নতুন করে সংযোগ করার খরচ লাগে না।
- `SetConnMaxLifetime` নির্দিষ্ট সময় পরপর কানেকশন বদলায়, ফলে আপনার অ্যাপ DNS-এর পরিবর্তন ধরতে পারে এবং সার্ভারের পুরোনো সেশন ধরে রাখে না।
- `SetConnMaxIdleTime` দীর্ঘ সময় অলস থাকা কানেকশন বন্ধ করে দুই দিকেরই রিসোর্স মুক্ত করে।

## ডিপেন্ডেন্সি ইনজেকশন প্যাটার্ন

### ক্লোজার

সবচেয়ে সহজ পদ্ধতি হলো হ্যান্ডলার ফাংশনে ক্লোজারের মাধ্যমে `*sql.DB` ব্যবহার করা।

```go
package main

import (
	"database/sql"
	"net/http"

	"github.com/gin-gonic/gin"
)

func listUsers(db *sql.DB) gin.HandlerFunc {
	return func(c *gin.Context) {
		rows, err := db.QueryContext(c.Request.Context(), "SELECT id, name FROM users")
		if err != nil {
			c.JSON(http.StatusInternalServerError, gin.H{"error": "query failed"})
			return
		}
		defer rows.Close()

		type User struct {
			ID   int    `json:"id"`
			Name string `json:"name"`
		}
		var users []User
		for rows.Next() {
			var u User
			if err := rows.Scan(&u.ID, &u.Name); err != nil {
				c.JSON(http.StatusInternalServerError, gin.H{"error": "scan failed"})
				return
			}
			users = append(users, u)
		}
		c.JSON(http.StatusOK, users)
	}
}

func main() {
	db, _ := sql.Open("postgres", "your-dsn")
	defer db.Close()

	r := gin.Default()
	r.GET("/users", listUsers(db))
	r.Run(":8080")
}
```

### মিডলওয়্যার

কানেকশনটি Gin কনটেক্সটে রাখুন, যাতে যেকোনো হ্যান্ডলার তা নিতে পারে।

```go
func DatabaseMiddleware(db *sql.DB) gin.HandlerFunc {
	return func(c *gin.Context) {
		c.Set("db", db)
		c.Next()
	}
}

func main() {
	db, _ := sql.Open("postgres", "your-dsn")
	defer db.Close()

	r := gin.Default()
	r.Use(DatabaseMiddleware(db))

	r.GET("/users/:id", func(c *gin.Context) {
		db := c.MustGet("db").(*sql.DB)
		// use db...
		_ = db
	})

	r.Run(":8080")
}
```

### মেথডসহ স্ট্রাক্ট

সম্পর্কিত হ্যান্ডলারগুলোকে এমন একটি স্ট্রাক্টে রাখুন, যার মধ্যে ডেটাবেস হ্যান্ডল থাকে। অনেক হ্যান্ডলার একই ডিপেন্ডেন্সি ব্যবহার করলে এই পদ্ধতি বেশ সুবিধাজনক।

```go
type UserHandler struct {
	DB *sql.DB
}

func (h *UserHandler) Get(c *gin.Context) {
	var name string
	err := h.DB.QueryRowContext(c.Request.Context(), "SELECT name FROM users WHERE id = $1", c.Param("id")).Scan(&name)
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "query failed"})
		return
	}
	c.JSON(http.StatusOK, gin.H{"name": name})
}

func main() {
	db, _ := sql.Open("postgres", "your-dsn")
	defer db.Close()

	uh := &UserHandler{DB: db}

	r := gin.Default()
	r.GET("/users/:id", uh.Get)
	r.Run(":8080")
}
```

সাধারণত মিডলওয়্যারের চেয়ে ক্লোজার ও স্ট্রাক্ট প্যাটার্ন বেশি পছন্দনীয়। কারণ এতে কম্পাইলের সময়েই টাইপ সেফটি পাওয়া যায় এবং রানটাইমে টাইপ অ্যাসারশন লাগে না।

## Gin-এর সঙ্গে GORM ব্যবহার

[GORM](https://gorm.io) একটি জনপ্রিয় Go ORM। এটি `database/sql`-এর ওপর তৈরি এবং এতে মাইগ্রেশন, অ্যাসোসিয়েশন ও কোয়েরি বিল্ডার যোগ করা হয়েছে।

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
	"gorm.io/driver/postgres"
	"gorm.io/gorm"
)

type Product struct {
	gorm.Model
	Name  string  `json:"name"`
	Price float64 `json:"price"`
}

func main() {
	dsn := "host=localhost user=app dbname=mydb port=5432 sslmode=disable"
	db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
	if err != nil {
		panic("failed to connect to database")
	}

	// Auto-migrate the schema
	db.AutoMigrate(&Product{})

	r := gin.Default()

	r.POST("/products", func(c *gin.Context) {
		var p Product
		if err := c.ShouldBindJSON(&p); err != nil {
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}
		if err := db.Create(&p).Error; err != nil {
			c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to create product"})
			return
		}
		c.JSON(http.StatusCreated, p)
	})

	r.GET("/products/:id", func(c *gin.Context) {
		var p Product
		if err := db.First(&p, c.Param("id")).Error; err != nil {
			c.JSON(http.StatusNotFound, gin.H{"error": "product not found"})
			return
		}
		c.JSON(http.StatusOK, p)
	})

	r.Run(":8080")
}
```

## রিকোয়েস্ট হ্যান্ডলারে ট্রানজ্যাকশন ব্যবহার

কোনো রিকোয়েস্টে যদি একাধিক রাইট করতে হয়, যেগুলো হয় সব সফল হবে নয়তো সব ব্যর্থ হবে, তাহলে ডেটাবেস ট্রানজ্যাকশন ব্যবহার করুন।

### database/sql দিয়ে

```go
r.POST("/transfer", func(c *gin.Context) {
	tx, err := db.BeginTx(c.Request.Context(), nil)
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "could not begin transaction"})
		return
	}
	// Ensure rollback runs if we return early due to an error.
	defer tx.Rollback()

	_, err = tx.ExecContext(c.Request.Context(),
		"UPDATE accounts SET balance = balance - $1 WHERE id = $2", 100, 1)
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "debit failed"})
		return
	}

	_, err = tx.ExecContext(c.Request.Context(),
		"UPDATE accounts SET balance = balance + $1 WHERE id = $2", 100, 2)
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "credit failed"})
		return
	}

	if err := tx.Commit(); err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "commit failed"})
		return
	}

	c.JSON(http.StatusOK, gin.H{"status": "transfer complete"})
})
```

### GORM দিয়ে

```go
r.POST("/transfer", func(c *gin.Context) {
	err := db.Transaction(func(tx *gorm.DB) error {
		if err := tx.Model(&Account{}).Where("id = ?", 1).
			Update("balance", gorm.Expr("balance - ?", 100)).Error; err != nil {
			return err
		}
		if err := tx.Model(&Account{}).Where("id = ?", 2).
			Update("balance", gorm.Expr("balance + ?", 100)).Error; err != nil {
			return err
		}
		return nil
	})

	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "transfer failed"})
		return
	}
	c.JSON(http.StatusOK, gin.H{"status": "transfer complete"})
})
```

GORM-এর `Transaction` মেথড ফেরত আসা এররের ভিত্তিতে `Begin`, `Commit` ও `Rollback` স্বয়ংক্রিয়ভাবে সামলায়।

## সেরা অনুশীলন

- **ডেটাবেস কানেকশন `main`-এ ইনিশিয়ালাইজ করুন** এবং ক্লোজার, স্ট্রাক্ট বা মিডলওয়্যার দিয়ে তা শেয়ার করুন। প্রতিটি রিকোয়েস্টে কখনোই নতুন কানেকশন খুলবেন না।
- **সবসময় প্যারামিটারাইজড কোয়েরি ব্যবহার করুন।** স্ট্রিং জোড়া না লাগিয়ে ব্যবহারকারীর ইনপুট আর্গুমেন্ট (`$1`, `?`) হিসেবে পাঠান। এতে SQL injection ঠেকানো যায়।
- **প্রোডাকশনের জন্য কানেকশন পুল কনফিগার করুন।** ডেটাবেস সার্ভারের সীমা ও প্রত্যাশিত ট্রাফিকের সঙ্গে মিলিয়ে `MaxOpenConns`, `MaxIdleConns` ও `ConnMaxLifetime`-এর মান দিন।
- **কানেকশনের এরর ঠিকভাবে সামলান।** সমস্যা থাকলে যেন শুরুতেই ধরা পড়ে, সেজন্য চালু হওয়ার সময় `db.Ping()` কল করুন। হ্যান্ডলারে অর্থবহ HTTP স্ট্যাটাস কোড ফেরত দিন এবং ক্লায়েন্টের কাছে অভ্যন্তরীণ এররের বিস্তারিত প্রকাশ করবেন না।
- **কোয়েরিতে রিকোয়েস্ট কনটেক্সট পাঠান।** `c.Request.Context()` ব্যবহার করুন, যাতে ক্লায়েন্ট সংযোগ বিচ্ছিন্ন করলে বা টাইমআউট হলে দীর্ঘ কোয়েরি বাতিল হয়।
- **`defer` দিয়ে `*sql.Rows` বন্ধ করুন।** Rows বন্ধ না করলে কানেকশন পুলে ফেরে না, অর্থাৎ কানেকশন লিক হয়।

## আরও দেখুন

- [কাস্টম HTTP কনফিগারেশন](/bn/docs/server-config/custom-http-config/)
- [কাস্টম মিডলওয়্যার](/bn/docs/middleware/custom-middleware/)
- [মিডলওয়্যার ব্যবহার](/bn/docs/middleware/using-middleware/)
