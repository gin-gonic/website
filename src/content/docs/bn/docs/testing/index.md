---
title: "টেস্টিং"
sidebar:
  order: 9
---

## Gin-এর জন্য টেস্ট কেস কীভাবে লিখবেন?

HTTP টেস্টিংয়ের জন্য `net/http/httptest` প্যাকেজ ব্যবহার করাই শ্রেয়।

### ডিবাগ আউটপুট বন্ধ রাখা

v1.13 থেকে `go test`-এর অধীনে Gin স্বয়ংক্রিয়ভাবে টেস্ট মোড ব্যবহার করে। এতে Gin ডিফল্টভাবে রাউট নিবন্ধনের যে ডিবাগ-স্তরের লগ প্রিন্ট করে তা বন্ধ থাকে এবং টেস্টের আউটপুট পরিচ্ছন্ন থাকে। তাই `gin.SetMode(gin.TestMode)` কল করা ঐচ্ছিক।

ব্যতিক্রম হলো যখন `GIN_MODE` এনভায়রনমেন্ট ভ্যারিয়েবল সেট করা থাকে: তখন Gin সেই মোড ব্যবহার করে। সব সময় টেস্ট মোড ব্যবহার করতে চাইলে, অথবা আগের কোনো সংস্করণ ব্যবহার করলে, রাউটার তৈরির আগে `gin.SetMode` কল করুন। এটি `TestMain`-এ রাখতে পারেন, যাতে প্যাকেজের সব টেস্টে প্রযোজ্য হয়:

```go
func TestMain(m *testing.M) {
  gin.SetMode(gin.TestMode)
  os.Exit(m.Run())
}
```

### উদাহরণ অ্যাপ্লিকেশন

```go
package main

import "github.com/gin-gonic/gin"

type User struct {
  Username string `json:"username"`
  Gender   string `json:"gender"`
}

func setupRouter() *gin.Engine {
  router := gin.Default()
  router.GET("/ping", func(c *gin.Context) {
    c.String(200, "pong")
  })
  return router
}

func postUser(router *gin.Engine) *gin.Engine {
  router.POST("/user/add", func(c *gin.Context) {
    var user User
    c.BindJSON(&user)
    c.JSON(200, user)
  })
  return router
}

func main() {
  router := setupRouter()
  router = postUser(router)
  router.Run(":8080")
}
```

### সাধারণ টেস্ট

```go
package main

import (
  "net/http"
  "net/http/httptest"
  "encoding/json"
  "testing"
  "strings"

  "github.com/stretchr/testify/assert"
)

func TestPingRoute(t *testing.T) {
  router := setupRouter()

  w := httptest.NewRecorder()
  req, _ := http.NewRequest("GET", "/ping", nil)
  router.ServeHTTP(w, req)

  assert.Equal(t, 200, w.Code)
  assert.Equal(t, "pong", w.Body.String())
}

// Test for POST /user/add
func TestPostUser(t *testing.T) {
  router := setupRouter()
  router = postUser(router)

  w := httptest.NewRecorder()

  // Create an example user for testing
  exampleUser := User{
    Username: "test_name",
    Gender:   "male",
  }
  userJson, _ := json.Marshal(exampleUser)
  req, _ := http.NewRequest("POST", "/user/add", strings.NewReader(string(userJson)))
  router.ServeHTTP(w, req)

  assert.Equal(t, 200, w.Code)
  // Compare the response body with the json data of exampleUser
  assert.Equal(t, string(userJson), w.Body.String())
}
```

### টেবিল-চালিত টেস্ট

টেবিল-চালিত টেস্ট দিয়ে টেস্টের লজিক বারবার না লিখেই ইনপুট/আউটপুটের অনেক সমন্বয় যাচাই করা যায়। এটি Go-এর একটি প্রচলিত প্যাটার্ন এবং Gin-এর সঙ্গে ভালো কাজ করে:

```go
func TestPingRouteTableDriven(t *testing.T) {
  router := setupRouter()

  tests := []struct {
    name       string
    method     string
    path       string
    wantCode   int
    wantBody   string
  }{
    {"ping endpoint", "GET", "/ping", 200, "pong"},
    {"not found", "GET", "/nonexistent", 404, ""},
  }

  for _, tt := range tests {
    t.Run(tt.name, func(t *testing.T) {
      w := httptest.NewRecorder()
      req, _ := http.NewRequest(tt.method, tt.path, nil)
      router.ServeHTTP(w, req)

      assert.Equal(t, tt.wantCode, w.Code)
      if tt.wantBody != "" {
        assert.Equal(t, tt.wantBody, w.Body.String())
      }
    })
  }
}
```

### মিডলওয়্যার টেস্ট করা

কোনো মিডলওয়্যার আলাদাভাবে টেস্ট করতে সেই মিডলওয়্যারসহ একটি ন্যূনতম রাউটার এবং ফলাফল রেকর্ড করে এমন একটি সাধারণ হ্যান্ডলার তৈরি করুন:

```go
func TestAuthMiddleware(t *testing.T) {
  gin.SetMode(gin.TestMode)

  // Create a router with the middleware under test
  router := gin.New()
  router.Use(AuthRequired()) // your middleware

  router.GET("/protected", func(c *gin.Context) {
    c.String(200, "ok")
  })

  // Test without credentials -- expect 401
  w := httptest.NewRecorder()
  req, _ := http.NewRequest("GET", "/protected", nil)
  router.ServeHTTP(w, req)
  assert.Equal(t, 401, w.Code)

  // Test with valid credentials -- expect 200
  w = httptest.NewRecorder()
  req, _ = http.NewRequest("GET", "/protected", nil)
  req.Header.Set("Authorization", "Bearer valid-token")
  router.ServeHTTP(w, req)
  assert.Equal(t, 200, w.Code)
}
```
