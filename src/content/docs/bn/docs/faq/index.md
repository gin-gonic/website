---
title: "সচরাচর জিজ্ঞাসা"
sidebar:
  order: 15
---

## সাধারণ প্রশ্ন

### ডেভেলপমেন্টের সময় লাইভ রিলোড কীভাবে চালু করব?

ডেভেলপমেন্টের সময় স্বয়ংক্রিয় লাইভ রিলোডের জন্য [Air](https://github.com/air-verse/air) ব্যবহার করুন। Air আপনার ফাইলগুলোর ওপর নজর রাখে এবং পরিবর্তন শনাক্ত হলে অ্যাপ্লিকেশনটি আবার বিল্ড ও রিস্টার্ট করে।

**ইনস্টলেশন:**

```sh
go install github.com/air-verse/air@latest
```

**সেটআপ:**

আপনার প্রজেক্টের রুটে একটি `.air.toml` কনফিগারেশন ফাইল তৈরি করুন:

```sh
air init
```

এরপর প্রজেক্ট ডিরেক্টরিতে `go run`-এর বদলে `air` চালান:

```sh
air
```

Air আপনার `.go` ফাইলগুলোর ওপর নজর রাখবে এবং পরিবর্তন হলে Gin অ্যাপ্লিকেশনটি স্বয়ংক্রিয়ভাবে আবার বিল্ড ও রিস্টার্ট করবে। কনফিগারেশনের অপশনগুলোর জন্য [Air ডকুমেন্টেশন](https://github.com/air-verse/air) দেখুন।

### Gin-এ CORS কীভাবে সামলাব?

অফিসিয়াল [gin-contrib/cors](https://github.com/gin-contrib/cors) মিডলওয়্যার ব্যবহার করুন:

```go
package main

import (
  "time"

  "github.com/gin-contrib/cors"
  "github.com/gin-gonic/gin"
)

func main() {
  r := gin.Default()

  // Default CORS configuration
  r.Use(cors.Default())

  // Or customize CORS settings
  r.Use(cors.New(cors.Config{
    AllowOrigins:     []string{"https://example.com"},
    AllowMethods:     []string{"GET", "POST", "PUT", "DELETE"},
    AllowHeaders:     []string{"Origin", "Content-Type", "Authorization"},
    ExposeHeaders:    []string{"Content-Length"},
    AllowCredentials: true,
    MaxAge:           12 * time.Hour,
  }))

  r.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "pong"})
  })

  r.Run()
}
```

নিরাপত্তার পূর্ণাঙ্গ বিবরণের জন্য [নিরাপত্তার সর্বোত্তম চর্চা](/bn/docs/middleware/security-guide/) দেখুন।

### স্ট্যাটিক ফাইল কীভাবে পরিবেশন করব?

স্ট্যাটিক ফাইল পরিবেশন করতে `Static()` বা `StaticFS()` ব্যবহার করুন:

```go
func main() {
  r := gin.Default()

  // Serve files from ./assets directory at /assets/*
  r.Static("/assets", "./assets")

  // Serve a single file
  r.StaticFile("/favicon.ico", "./resources/favicon.ico")

  // Serve from embedded filesystem (Go 1.16+)
  r.StaticFS("/public", http.FS(embedFS))

  r.Run()
}
```

বিস্তারিত জানতে [ফাইল থেকে ডেটা পরিবেশন](/bn/docs/rendering/serving-data-from-file/) দেখুন।

### ফাইল আপলোড কীভাবে সামলাব?

একটি ফাইলের জন্য `FormFile()` অথবা একাধিক ফাইলের জন্য `MultipartForm()` ব্যবহার করুন:

```go
// Single file upload
r.POST("/upload", func(c *gin.Context) {
  file, _ := c.FormFile("file")
  c.SaveUploadedFile(file, "./uploads/"+file.Filename)
  c.String(200, "File %s uploaded successfully", file.Filename)
})

// Multiple files upload
r.POST("/upload-multiple", func(c *gin.Context) {
  form, _ := c.MultipartForm()
  files := form.File["files"]

  for _, file := range files {
    c.SaveUploadedFile(file, "./uploads/"+file.Filename)
  }
  c.String(200, "%d files uploaded", len(files))
})
```

বিস্তারিত জানতে [ফাইল আপলোড](/bn/docs/routing/upload-file/) ডকুমেন্টেশন দেখুন।

### JWT দিয়ে অথেনটিকেশন কীভাবে তৈরি করব?

[appleboy/gin-jwt](https://github.com/appleboy/gin-jwt) ব্যবহার করুন অথবা কাস্টম মিডলওয়্যার তৈরি করুন। এখানে একটি ছোট উদাহরণ দেওয়া হলো:

```go
package main

import (
  "net/http"
  "time"

  "github.com/gin-gonic/gin"
  "github.com/golang-jwt/jwt/v5"
)

var jwtSecret = []byte("your-secret-key")

type Claims struct {
  Username string `json:"username"`
  jwt.RegisteredClaims
}

func AuthMiddleware() gin.HandlerFunc {
  return func(c *gin.Context) {
    tokenString := c.GetHeader("Authorization")
    if tokenString == "" {
      c.JSON(http.StatusUnauthorized, gin.H{"error": "Missing authorization token"})
      c.Abort()
      return
    }

    // Remove "Bearer " prefix if present
    if len(tokenString) > 7 && tokenString[:7] == "Bearer " {
      tokenString = tokenString[7:]
    }

    token, err := jwt.ParseWithClaims(tokenString, &Claims{}, func(token *jwt.Token) (interface{}, error) {
      return jwtSecret, nil
    })

    if err != nil || !token.Valid {
      c.JSON(http.StatusUnauthorized, gin.H{"error": "Invalid token"})
      c.Abort()
      return
    }

    if claims, ok := token.Claims.(*Claims); ok {
      c.Set("username", claims.Username)
      c.Next()
    }
  }
}
```

সেশনভিত্তিক অথেনটিকেশনের জন্য [সেশন ব্যবস্থাপনা](/bn/docs/middleware/session-management/) দেখুন।

### রিকোয়েস্ট লগিং কীভাবে সেট আপ করব?

`gin.Default()` ব্যবহার করলে Gin-এর ডিফল্ট লগার মিডলওয়্যার যুক্ত থাকে। প্রোডাকশনে স্ট্রাকচার্ড JSON লগিংয়ের জন্য [স্ট্রাকচার্ড লগিং](/bn/docs/logging/structured-logging/) দেখুন।

লগ সাধারণভাবে কাস্টমাইজ করতে:

```go
r := gin.New()
r.Use(gin.LoggerWithConfig(gin.LoggerConfig{
  SkipPaths: []string{"/healthz"},
}))
r.Use(gin.Recovery())
```

কাস্টম ফরম্যাট, ফাইলে আউটপুট এবং কোয়েরি স্ট্রিং বাদ দেওয়াসহ সব অপশনের জন্য [লগিং](/bn/docs/logging/) বিভাগটি দেখুন।

### গ্রেসফুল শাটডাউন কীভাবে সামলাব?

কোডের উদাহরণসহ পূর্ণাঙ্গ নির্দেশিকার জন্য [গ্রেসফুল রিস্টার্ট বা স্টপ](/bn/docs/server-config/graceful-restart-or-stop/) দেখুন।

### "405 Method Not Allowed"-এর বদলে "404 Not Found" কেন পাচ্ছি?

কোনো রাউট অনুরোধ করা HTTP মেথড সমর্থন না করলে Gin ডিফল্টভাবে 404 ফেরত দেয়। এর বদলে 405 ফেরত দিতে `HandleMethodNotAllowed = true` সেট করুন:

```go
r := gin.Default()
r.HandleMethodNotAllowed = true

r.GET("/ping", func(c *gin.Context) {
  c.JSON(200, gin.H{"message": "pong"})
})

r.Run()
```

```sh
$ curl -X POST localhost:8080/ping

HTTP/1.1 405 Method Not Allowed
Allow: GET
```

### কোয়েরি প্যারামিটার ও POST ডেটা একসঙ্গে কীভাবে বাইন্ড করব?

`ShouldBind()` ব্যবহার করুন। এটি কনটেন্ট টাইপ অনুযায়ী স্বয়ংক্রিয়ভাবে বাইন্ডিং বেছে নেয়:

```go
type User struct {
  Name  string `form:"name" json:"name"`
  Email string `form:"email" json:"email"`
  Page  int    `form:"page"`
}

r.POST("/user", func(c *gin.Context) {
  var user User
  if err := c.ShouldBind(&user); err != nil {
    c.JSON(400, gin.H{"error": err.Error()})
    return
  }
  c.JSON(200, user)
})
```

বাইন্ডিংয়ের সব অপশনের জন্য [বাইন্ডিং](/bn/docs/binding/) বিভাগটি দেখুন।

### রিকোয়েস্টের ডেটা কীভাবে ভ্যালিডেট করব?

ভ্যালিডেশনের জন্য Gin [go-playground/validator](https://github.com/go-playground/validator) ব্যবহার করে। আপনার স্ট্রাক্টে ভ্যালিডেশন ট্যাগ যোগ করুন:

```go
type User struct {
  Name  string `json:"name" binding:"required,min=3,max=50"`
  Email string `json:"email" binding:"required,email"`
  Age   int    `json:"age" binding:"gte=0,lte=130"`
}

r.POST("/user", func(c *gin.Context) {
  var user User
  if err := c.ShouldBindJSON(&user); err != nil {
    c.JSON(400, gin.H{"error": err.Error()})
    return
  }
  c.JSON(200, gin.H{"message": "User is valid"})
})
```

কাস্টম ভ্যালিডেটর ও উন্নত ব্যবহারের জন্য [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/) দেখুন।

### Gin প্রোডাকশন মোডে কীভাবে চালাব?

`GIN_MODE` এনভায়রনমেন্ট ভ্যারিয়েবলের মান `release` সেট করুন:

```sh
export GIN_MODE=release
# or
GIN_MODE=release ./your-app
```

অথবা কোডের মাধ্যমে সেট করুন:

```go
gin.SetMode(gin.ReleaseMode)
```

রিলিজ মোড ডিবাগ লগিং বন্ধ করে এবং পারফরম্যান্স বাড়ায়।

### Gin-এ ডেটাবেস সংযোগ কীভাবে সামলাব?

`database/sql`, GORM, কানেকশন পুলিং এবং ডিপেন্ডেন্সি ইনজেকশন প্যাটার্ন নিয়ে পূর্ণাঙ্গ নির্দেশিকার জন্য [ডেটাবেস ইন্টিগ্রেশন](/bn/docs/server-config/database/) দেখুন।

### Gin হ্যান্ডলার কীভাবে টেস্ট করব?

আপনার রাউট টেস্ট করতে `net/http/httptest` ব্যবহার করুন:

```go
func TestPingRoute(t *testing.T) {
  router := gin.Default()
  router.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "pong"})
  })

  w := httptest.NewRecorder()
  req, _ := http.NewRequest("GET", "/ping", nil)
  router.ServeHTTP(w, req)

  assert.Equal(t, 200, w.Code)
  assert.Contains(t, w.Body.String(), "pong")
}
```

আরও উদাহরণের জন্য [টেস্টিং](/bn/docs/testing/) ডকুমেন্টেশন দেখুন।

## পারফরম্যান্স সংক্রান্ত প্রশ্ন

### বেশি ট্রাফিকের জন্য Gin কীভাবে অপটিমাইজ করব?

1. **রিলিজ মোড ব্যবহার করুন**: `GIN_MODE=release` সেট করুন
2. **অপ্রয়োজনীয় মিডলওয়্যার বন্ধ করুন**: শুধু যা দরকার তা-ই ব্যবহার করুন
3. মিডলওয়্যার নিজে নিয়ন্ত্রণ করতে **`gin.Default()`-এর বদলে `gin.New()` ব্যবহার করুন**
4. **কানেকশন পুলিং**: ডেটাবেস কানেকশন পুল কনফিগার করুন ([ডেটাবেস ইন্টিগ্রেশন](/bn/docs/server-config/database/) দেখুন)
5. **ক্যাশিং**: যে ডেটা ঘন ঘন ব্যবহৃত হয় তার জন্য ক্যাশিং চালু করুন
6. **লোড ব্যালেন্সিং**: রিভার্স প্রক্সি (nginx, HAProxy) ব্যবহার করুন
7. **প্রোফাইলিং**: বাধাগুলো শনাক্ত করতে Go-এর pprof ব্যবহার করুন
8. **মনিটরিং**: পারফরম্যান্স পর্যবেক্ষণের জন্য [মেট্রিক্স ও মনিটরিং](/bn/docs/server-config/metrics/) সেট আপ করুন

### Gin কি প্রোডাকশনের জন্য প্রস্তুত?

হ্যাঁ। বহু কোম্পানি প্রোডাকশনে Gin ব্যবহার করে এবং বড় পরিসরে এটি পরীক্ষিত। প্রোডাকশনে Gin ব্যবহার করে এমন প্রজেক্টের উদাহরণের জন্য [ব্যবহারকারী](/bn/docs/users/) দেখুন।

## সমস্যা সমাধান

### আমার রাউট প্যারামিটার কাজ করছে না কেন?

রাউট প্যারামিটারে `:` সিনট্যাক্স ব্যবহার করা হয়েছে এবং মান সঠিকভাবে নেওয়া হচ্ছে কি না তা নিশ্চিত করুন:

```go
// Correct
r.GET("/user/:id", func(c *gin.Context) {
  id := c.Param("id")
  c.String(200, "User ID: %s", id)
})

// Not: /user/{id} or /user/<id>
```

বিস্তারিত জানতে [পাথের প্যারামিটার](/bn/docs/routing/param-in-path/) দেখুন।

### আমার মিডলওয়্যার চলছে না কেন?

রাউট বা রাউট গ্রুপের আগে মিডলওয়্যার রেজিস্টার করতে হবে:

```go
// Correct order
r := gin.New()
r.Use(MyMiddleware()) // Register middleware first
r.GET("/ping", handler) // Then routes

// For route groups
auth := r.Group("/admin")
auth.Use(AuthMiddleware()) // Middleware for this group
{
  auth.GET("/dashboard", handler)
}
```

বিস্তারিত জানতে [মিডলওয়্যার ব্যবহার](/bn/docs/middleware/using-middleware/) দেখুন।

### রিকোয়েস্ট বাইন্ডিং ব্যর্থ হচ্ছে কেন?

সাধারণ কারণগুলো হলো:

1. **বাইন্ডিং ট্যাগ নেই**: `json:"field"` বা `form:"field"` ট্যাগ যোগ করুন
2. **Content-Type মিলছে না**: ক্লায়েন্ট সঠিক Content-Type হেডার পাঠাচ্ছে কি না তা নিশ্চিত করুন
3. **ভ্যালিডেশন ত্রুটি**: ভ্যালিডেশন ট্যাগ ও শর্তগুলো পরীক্ষা করুন
4. **এক্সপোর্ট না করা ফিল্ড**: স্ট্রাক্টের শুধু এক্সপোর্ট করা (বড় হাতের অক্ষরে শুরু) ফিল্ডই বাইন্ড হয়

```go
type User struct {
  Name  string `json:"name" binding:"required"` // ✓ Correct
  Email string `json:"email"`                    // ✓ Correct
  age   int    `json:"age"`                      // ✗ Won't bind (unexported)
}
```

বিস্তারিত জানতে [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/) দেখুন।
