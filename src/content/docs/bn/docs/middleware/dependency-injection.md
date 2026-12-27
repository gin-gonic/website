---
title: "ডিপেন্ডেন্সি ইনজেকশন প্যাটার্ন"
sidebar:
  order: 12
---

আপনার Gin অ্যাপ্লিকেশন বড় হতে থাকলে ডেটাবেস কানেকশন, কনফিগারেশন ও সার্ভিসের মতো ডিপেন্ডেন্সি হ্যান্ডলারগুলোর মধ্যে ভাগ করে নেওয়ার একটি পরিচ্ছন্ন উপায় দরকার হয়। Go-এর সরলতা ভারী DI ফ্রেমওয়ার্কের বদলে সহজ প্যাটার্ন ব্যবহারে উৎসাহ দেয়।

## ক্লোজার প্যাটার্ন

Go-তে সবচেয়ে প্রচলিত পদ্ধতি হলো ক্লোজারের মাধ্যমে ডিপেন্ডেন্সি পাঠানো।

```go
package main

import (
  "database/sql"
  "net/http"

  "github.com/gin-gonic/gin"
  _ "github.com/lib/pq"
)

func PingHandler(db *sql.DB) gin.HandlerFunc {
  return func(c *gin.Context) {
    if err := db.Ping(); err != nil {
      c.JSON(http.StatusServiceUnavailable, gin.H{"error": "database unreachable"})
      return
    }
    c.JSON(http.StatusOK, gin.H{"status": "ok"})
  }
}

func GetUserHandler(db *sql.DB) gin.HandlerFunc {
  return func(c *gin.Context) {
    id := c.Param("id")
    var name string
    err := db.QueryRowContext(c.Request.Context(), "SELECT name FROM users WHERE id = $1", id).Scan(&name)
    if err != nil {
      c.JSON(http.StatusNotFound, gin.H{"error": "user not found"})
      return
    }
    c.JSON(http.StatusOK, gin.H{"name": name})
  }
}

func main() {
  db, err := sql.Open("postgres", "postgres://user:pass@localhost/dbname?sslmode=disable")
  if err != nil {
    panic(err)
  }
  defer db.Close()

  r := gin.Default()
  r.GET("/ping", PingHandler(db))
  r.GET("/users/:id", GetUserHandler(db))
  r.Run(":8080")
}
```

ছোট থেকে মাঝারি অ্যাপ্লিকেশনে এই প্যাটার্ন ভালো কাজ করে। প্রতিটি হ্যান্ডলার তার ডিপেন্ডেন্সি স্পষ্টভাবে ঘোষণা করে।

## স্ট্রাক্ট-ভিত্তিক হ্যান্ডলার

যেসব অ্যাপ্লিকেশনে অনেক শেয়ার করা ডিপেন্ডেন্সি আছে, সেখানে হ্যান্ডলারগুলোকে একটি স্ট্রাক্টে একত্র করুন:

```go
package main

import (
  "database/sql"
  "log/slog"
  "net/http"

  "github.com/gin-gonic/gin"
  _ "github.com/lib/pq"
)

type App struct {
  DB     *sql.DB
  Logger *slog.Logger
}

func (a *App) GetUser(c *gin.Context) {
  id := c.Param("id")
  var name string
  err := a.DB.QueryRowContext(c.Request.Context(), "SELECT name FROM users WHERE id = $1", id).Scan(&name)
  if err != nil {
    a.Logger.Error("user not found", slog.String("id", id), slog.String("error", err.Error()))
    c.JSON(http.StatusNotFound, gin.H{"error": "user not found"})
    return
  }
  c.JSON(http.StatusOK, gin.H{"id": id, "name": name})
}

func (a *App) CreateUser(c *gin.Context) {
  var input struct {
    Name string `json:"name" binding:"required"`
  }
  if err := c.ShouldBindJSON(&input); err != nil {
    c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
    return
  }

  _, err := a.DB.ExecContext(c.Request.Context(), "INSERT INTO users (name) VALUES ($1)", input.Name)
  if err != nil {
    c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to create user"})
    return
  }
  c.JSON(http.StatusCreated, gin.H{"name": input.Name})
}

func main() {
  db, err := sql.Open("postgres", "postgres://user:pass@localhost/dbname?sslmode=disable")
  if err != nil {
    panic(err)
  }
  defer db.Close()

  app := &App{
    DB:     db,
    Logger: slog.Default(),
  }

  r := gin.Default()
  r.GET("/users/:id", app.GetUser)
  r.POST("/users", app.CreateUser)
  r.Run(":8080")
}
```

## মিডলওয়্যার ইনজেকশন

রিকোয়েস্ট কনটেক্সটে ডিপেন্ডেন্সি ইনজেক্ট করতে মিডলওয়্যার ব্যবহার করুন। অনেক হ্যান্ডলারের একই ডিপেন্ডেন্সি দরকার হলে এটি কাজে আসে:

```go
func DatabaseMiddleware(db *sql.DB) gin.HandlerFunc {
  return func(c *gin.Context) {
    c.Set("db", db)
    c.Next()
  }
}

func GetUser(c *gin.Context) {
  db := c.MustGet("db").(*sql.DB)
  // Use db...
}

func main() {
  db, _ := sql.Open("postgres", "postgres://user:pass@localhost/dbname?sslmode=disable")

  r := gin.Default()
  r.Use(DatabaseMiddleware(db))
  r.GET("/users/:id", GetUser)
  r.Run(":8080")
}
```

:::note
মিডলওয়্যার প্যাটার্নে `interface{}` ও টাইপ অ্যাসারশন ব্যবহৃত হয়, ফলে কম্পাইল-টাইমের টাইপ নিরাপত্তা থাকে না। সম্ভব হলে ক্লোজার বা স্ট্রাক্ট প্যাটার্ন বেছে নিন।
:::

## প্যাটার্নগুলোর তুলনা

| প্যাটার্ন | টাইপ নিরাপত্তা | টেস্ট করার সুবিধা | যেখানে সবচেয়ে উপযোগী |
|---------|-------------|-------------|----------|
| ক্লোজার | কম্পাইল-টাইম | সহজে মক করা যায় | ছোট অ্যাপ, অল্প ডিপেন্ডেন্সি |
| স্ট্রাক্ট | কম্পাইল-টাইম | সহজে মক করা যায় | মাঝারি থেকে বড় অ্যাপ |
| মিডলওয়্যার | রানটাইম | মাঝারি | সব হ্যান্ডলারে প্রযোজ্য সাধারণ বিষয়, শেয়ার করা স্টেট |

## ডিপেন্ডেন্সি ইনজেকশনসহ টেস্টিং

সব প্যাটার্নেই টেস্টিং সহজ — টেস্ট ডাবল ইনজেক্ট করুন:

```go
func TestGetUser(t *testing.T) {
  // Set up test database or mock
  db := setupTestDB(t)

  router := gin.New()
  router.GET("/users/:id", GetUserHandler(db)) // closure pattern

  w := httptest.NewRecorder()
  req, _ := http.NewRequest("GET", "/users/1", nil)
  router.ServeHTTP(w, req)

  assert.Equal(t, 200, w.Code)
}
```

## আরও দেখুন

- [ডেটাবেস ইন্টিগ্রেশন](/bn/docs/server-config/database/)
- [টেস্টিং](/bn/docs/testing/)
- [মিডলওয়্যার ব্যবহার](/bn/docs/middleware/using-middleware/)
