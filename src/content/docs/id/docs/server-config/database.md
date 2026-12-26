---
title: "Integrasi Database"
sidebar:
  order: 10
---

Sebagian besar aplikasi Gin dunia nyata membutuhkan database. Panduan ini membahas cara menyusun akses database secara bersih, mengonfigurasi connection pooling, dan menerapkan pola yang menjaga handler Anda dapat diuji dan koneksi Anda sehat.

## Menggunakan database/sql dengan Gin

Paket `database/sql` dari pustaka standar Go bekerja dengan baik bersama Gin. Buka koneksi satu kali di `main` lalu teruskan ke handler Anda.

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

Selalu teruskan `c.Request.Context()` ke pemanggilan database agar kueri dibatalkan secara otomatis saat klien terputus.

## Konfigurasi connection pooling

Paket `database/sql` mengelola pool koneksi secara internal. Untuk beban kerja produksi, konfigurasikan pool agar sesuai dengan database dan profil lalu lintas Anda.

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

- `SetMaxOpenConns` mencegah aplikasi Anda membebani server database secara berlebihan saat beban tinggi.
- `SetMaxIdleConns` menjaga koneksi tetap siap digunakan sehingga permintaan baru tidak perlu menanggung biaya pembuatan koneksi.
- `SetConnMaxLifetime` merotasi koneksi agar aplikasi Anda mengikuti perubahan DNS dan tidak menahan sesi sisi server yang sudah usang.
- `SetConnMaxIdleTime` menutup koneksi yang terlalu lama menganggur, sehingga membebaskan sumber daya di kedua sisi.

## Pola dependency injection

### Closure

Pendekatan paling sederhana adalah menggunakan closure atas `*sql.DB` di fungsi handler Anda.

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

### Middleware

Simpan koneksi di context Gin agar handler mana pun dapat mengambilnya.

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

### Struct dengan method

Kelompokkan handler terkait ke dalam struct yang menyimpan handle database. Pendekatan ini cocok saat Anda memiliki banyak handler yang berbagi dependensi yang sama.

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

Pola closure dan struct umumnya lebih disukai daripada middleware karena memberikan keamanan tipe pada waktu kompilasi dan menghindari type assertion saat runtime.

## Menggunakan GORM dengan Gin

[GORM](https://gorm.io) adalah ORM Go yang populer. GORM membungkus `database/sql` serta menambahkan migrasi, asosiasi, dan pembangun kueri.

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

## Penanganan transaksi di handler permintaan

Ketika sebuah permintaan perlu melakukan beberapa penulisan yang harus berhasil atau gagal bersama-sama, gunakan transaksi database.

### Dengan database/sql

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

### Dengan GORM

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

Method `Transaction` dari GORM menangani `Begin`, `Commit`, dan `Rollback` secara otomatis berdasarkan error yang dikembalikan.

## Praktik terbaik

- **Inisialisasi koneksi database di `main`** dan bagikan melalui closure, struct, atau middleware. Jangan pernah membuka koneksi baru untuk setiap permintaan.
- **Selalu gunakan kueri berparameter.** Berikan input pengguna sebagai argumen (`$1`, `?`), bukan dengan menggabungkan string. Ini mencegah SQL injection.
- **Konfigurasikan connection pool untuk produksi.** Atur `MaxOpenConns`, `MaxIdleConns`, dan `ConnMaxLifetime` ke nilai yang sesuai dengan batas server database dan lalu lintas yang Anda perkirakan.
- **Tangani error koneksi dengan baik.** Panggil `db.Ping()` saat startup agar kegagalan segera terdeteksi. Di handler, kembalikan kode status HTTP yang bermakna dan hindari membocorkan detail error internal ke klien.
- **Teruskan context permintaan ke kueri.** Gunakan `c.Request.Context()` agar kueri yang berjalan lama dibatalkan saat klien terputus atau waktu tunggu habis.
- **Tutup `*sql.Rows` dengan `defer`.** Jika baris tidak ditutup, koneksi akan bocor dan tidak kembali ke pool.

## Lihat juga

- [Konfigurasi HTTP kustom](/id/docs/server-config/custom-http-config/)
- [Middleware Kustom](/id/docs/middleware/custom-middleware/)
- [Menggunakan middleware](/id/docs/middleware/using-middleware/)
