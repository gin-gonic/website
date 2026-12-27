---
title: "নিরাপত্তার সর্বোত্তম চর্চা"
sidebar:
  order: 10
---

ওয়েব অ্যাপ্লিকেশন আক্রমণকারীদের অন্যতম প্রধান লক্ষ্য। যে Gin অ্যাপ্লিকেশন ব্যবহারকারীর ইনপুট নেয়, ডেটা সংরক্ষণ করে বা রিভার্স প্রক্সির পেছনে চলে, প্রোডাকশনে যাওয়ার আগে তার নিরাপত্তা ভেবেচিন্তে কনফিগার করা দরকার। এই গাইডে সবচেয়ে গুরুত্বপূর্ণ প্রতিরক্ষাগুলো আলোচনা করা হয়েছে এবং Gin মিডলওয়্যার ও Go-এর স্ট্যান্ডার্ড লাইব্রেরি দিয়ে সেগুলো কীভাবে প্রয়োগ করবেন তা দেখানো হয়েছে।

:::note
নিরাপত্তা স্তরে স্তরে গড়ে ওঠে। এই তালিকার কোনো একটি কৌশল একা যথেষ্ট নয়। বহুস্তরীয় প্রতিরক্ষা গড়তে প্রাসঙ্গিক সব অংশ প্রয়োগ করুন।
:::

## CORS কনফিগারেশন

Cross-Origin Resource Sharing (CORS) নিয়ন্ত্রণ করে কোন কোন বাইরের ডোমেইন আপনার API-তে রিকোয়েস্ট পাঠাতে পারবে। CORS ভুলভাবে কনফিগার করলে ক্ষতিকর ওয়েবসাইট অথেনটিকেট করা ব্যবহারকারীর হয়ে আপনার সার্ভারের রেসপন্স পড়তে পারে।

ভালোভাবে পরীক্ষিত সমাধান হিসেবে [`gin-contrib/cors`](https://github.com/gin-contrib/cors) প্যাকেজটি ব্যবহার করুন।

```go
package main

import (
  "time"

  "github.com/gin-contrib/cors"
  "github.com/gin-gonic/gin"
)

func main() {
  r := gin.Default()

  r.Use(cors.New(cors.Config{
    AllowOrigins:     []string{"https://example.com"},
    AllowMethods:     []string{"GET", "POST", "PUT", "DELETE"},
    AllowHeaders:     []string{"Origin", "Content-Type", "Authorization"},
    ExposeHeaders:    []string{"Content-Length"},
    AllowCredentials: true,
    MaxAge:           12 * time.Hour,
  }))

  r.GET("/api/data", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "ok"})
  })

  r.Run()
}
```

:::note
`AllowOrigins: []string{"*"}` কখনও `AllowCredentials: true`-এর সঙ্গে ব্যবহার করবেন না। এতে ব্রাউজারকে বলা হয় যে, যেকোনো সাইট আপনার API-তে অথেনটিকেট করা রিকোয়েস্ট পাঠাতে পারে।
:::

## CSRF সুরক্ষা

Cross-Site Request Forgery অথেনটিকেট করা ব্যবহারকারীর ব্রাউজারকে কৌশলে আপনার অ্যাপ্লিকেশনে অবাঞ্ছিত রিকোয়েস্ট পাঠাতে বাধ্য করে। যেসব এন্ডপয়েন্ট স্টেট পরিবর্তন করে (POST, PUT, DELETE) এবং অথেনটিকেশনের জন্য কুকির ওপর নির্ভর করে, সেগুলোর CSRF সুরক্ষা দরকার।

Go 1.25 থেকে স্ট্যান্ডার্ড লাইব্রেরিতে [`http.CrossOriginProtection`](https://pkg.go.dev/net/http#CrossOriginProtection) রয়েছে। ব্রাউজার থেকে আসা ক্রস-অরিজিন রিকোয়েস্ট প্রত্যাখ্যান করতে একটি মিডলওয়্যারে এর `Check` মেথড কল করুন:

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func CrossOriginProtection() gin.HandlerFunc {
  protection := http.NewCrossOriginProtection()
  // Optional: allow another origin that you control
  if err := protection.AddTrustedOrigin("https://app.example.com"); err != nil {
    panic(err)
  }

  return func(c *gin.Context) {
    if err := protection.Check(c.Request); err != nil {
      c.AbortWithStatusJSON(http.StatusForbidden, gin.H{"error": "cross-origin request rejected"})
      return
    }
    c.Next()
  }
}

func main() {
  r := gin.Default()
  r.Use(CrossOriginProtection())

  r.POST("/form", func(c *gin.Context) {
    c.JSON(http.StatusOK, gin.H{"message": "submitted"})
  })

  r.Run()
}
```

এটি কোনো টোকেন নয়, রিকোয়েস্টটি কোথা থেকে এসেছে তা যাচাই করে। তাই আপনার ফর্মে লুকানো CSRF ফিল্ড লাগে না। এটি `Sec-Fetch-Site` হেডার ব্যবহার করে, আর সেই হেডার না থাকলে `Origin`-এর সঙ্গে `Host` তুলনা করে। যেসব রিকোয়েস্টে দুটি হেডারের কোনোটিই নেই, সেগুলো অনুমোদিত হয়, কারণ ধরে নেওয়া হয় সেগুলো একই অরিজিনের অথবা curl-এর মতো ব্রাউজার নয় এমন ক্লায়েন্ট থেকে এসেছে।

:::caution
`GET`, `HEAD` এবং `OPTIONS` রিকোয়েস্ট সব সময় অনুমোদিত, তাই এই মেথডগুলোর হ্যান্ডলার কখনও স্টেট পরিবর্তন করবে না। `QUERY` এই তালিকায় নেই: এটি নিরাপদ মেথড হলেও, অরিজিনকে বিশ্বস্ত হিসেবে চিহ্নিত না করলে ক্রস-অরিজিন `QUERY` রিকোয়েস্ট প্রত্যাখ্যান করা হয়।
:::

:::note
কুকি-ভিত্তিক অথেনটিকেশন ব্যবহার করা অ্যাপ্লিকেশনের জন্য CSRF সুরক্ষা অত্যন্ত গুরুত্বপূর্ণ। যেসব API শুধু `Authorization` হেডারের (যেমন, Bearer টোকেন) ওপর নির্ভর করে, সেগুলো CSRF-এর ঝুঁকিতে নেই, কারণ ব্রাউজার এই হেডার স্বয়ংক্রিয়ভাবে যুক্ত করে না।
:::

## রেট লিমিটিং

রেট লিমিটিং অপব্যবহার, ব্রুট-ফোর্স আক্রমণ এবং রিসোর্স নিঃশেষ হওয়া প্রতিরোধ করে। স্ট্যান্ডার্ড লাইব্রেরির `golang.org/x/time/rate` প্যাকেজ দিয়ে আপনি মিডলওয়্যার হিসেবে প্রতি ক্লায়েন্টের জন্য একটি সহজ রেট লিমিটার তৈরি করতে পারেন।

```go
package main

import (
  "net/http"
  "sync"

  "github.com/gin-gonic/gin"
  "golang.org/x/time/rate"
)

func RateLimiter() gin.HandlerFunc {
  type client struct {
    limiter *rate.Limiter
  }

  var (
    mu      sync.Mutex
    clients = make(map[string]*client)
  )

  return func(c *gin.Context) {
    ip := c.ClientIP()

    mu.Lock()
    if _, exists := clients[ip]; !exists {
      // Allow 10 requests per second with a burst of 20
      clients[ip] = &client{limiter: rate.NewLimiter(10, 20)}
    }
    cl := clients[ip]
    mu.Unlock()

    if !cl.limiter.Allow() {
      c.AbortWithStatusJSON(http.StatusTooManyRequests, gin.H{
        "error": "rate limit exceeded",
      })
      return
    }

    c.Next()
  }
}

func main() {
  r := gin.Default()
  r.Use(RateLimiter())

  r.GET("/api/resource", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "ok"})
  })

  r.Run()
}
```

:::note
ওপরের উদাহরণে লিমিটারগুলো মেমোরির একটি ম্যাপে রাখা হয়। প্রোডাকশনে পুরোনো এন্ট্রি নিয়মিত মুছে ফেলার ব্যবস্থা রাখুন, আর অ্যাপ্লিকেশনের একাধিক ইনস্ট্যান্স চালালে ডিস্ট্রিবিউটেড রেট লিমিটার (যেমন, Redis-ভিত্তিক) বিবেচনা করুন।
:::

## ইনপুট ভ্যালিডেশন ও SQL ইনজেকশন প্রতিরোধ

সব সময় স্ট্রাক্ট ট্যাগসহ Gin-এর মডেল বাইন্ডিং ব্যবহার করে ইনপুট ভ্যালিডেট ও বাইন্ড করুন। ব্যবহারকারীর ইনপুট জোড়া দিয়ে কখনও SQL কোয়েরি তৈরি করবেন না।

### স্ট্রাক্ট ট্যাগ দিয়ে ইনপুট ভ্যালিডেট করা

```go
type CreateUser struct {
  Username string `json:"username" binding:"required,alphanum,min=3,max=30"`
  Email    string `json:"email"    binding:"required,email"`
  Age      int    `json:"age"      binding:"required,gte=1,lte=130"`
}

func createUserHandler(c *gin.Context) {
  var req CreateUser
  if err := c.ShouldBindJSON(&req); err != nil {
    c.JSON(400, gin.H{"error": err.Error()})
    return
  }
  // req is now validated; proceed safely
}
```

### প্যারামিটারাইজড কোয়েরি ব্যবহার করা

```go
// DANGEROUS -- SQL injection vulnerability
row := db.QueryRow("SELECT id FROM users WHERE username = '" + username + "'")

// SAFE -- parameterized query
row := db.QueryRow("SELECT id FROM users WHERE username = $1", username)
```

এটি প্রতিটি ডেটাবেস লাইব্রেরির ক্ষেত্রে প্রযোজ্য। আপনি `database/sql`, GORM, sqlx বা অন্য কোনো ORM যা-ই ব্যবহার করুন, সব সময় প্যারামিটার প্লেসহোল্ডার ব্যবহার করুন, কখনও স্ট্রিং জোড়া দেবেন না।

:::note
ইনজেকশন আক্রমণের বিরুদ্ধে ইনপুট ভ্যালিডেশন ও প্যারামিটারাইজড কোয়েরি আপনার সবচেয়ে গুরুত্বপূর্ণ দুটি প্রতিরক্ষা। কোনোটিই একা যথেষ্ট নয় -- দুটোই ব্যবহার করুন।
:::

## XSS প্রতিরোধ

আক্রমণকারী যখন এমন ক্ষতিকর স্ক্রিপ্ট ঢুকিয়ে দেয় যা অন্য ব্যবহারকারীদের ব্রাউজারে চলে, তখন Cross-Site Scripting (XSS) ঘটে। একাধিক স্তরে এর বিরুদ্ধে প্রতিরক্ষা গড়ুন।

### HTML আউটপুট এস্কেপ করা

HTML টেমপ্লেট রেন্ডার করার সময় Go-এর `html/template` প্যাকেজ ডিফল্টভাবে আউটপুট এস্কেপ করে। ব্যবহারকারীর দেওয়া ডেটা JSON হিসেবে ফেরত দিলে `Content-Type` হেডার সঠিকভাবে সেট হয়েছে কি না নিশ্চিত করুন, যাতে ব্রাউজার JSON-কে HTML হিসেবে না ধরে।

```go
// Gin sets Content-Type automatically for JSON responses.
// Use c.JSON, not c.String, when returning structured data.
c.JSON(200, gin.H{"input": userInput})
```

### JSONP সুরক্ষার জন্য SecureJSON ব্যবহার করা

Gin-এর `c.SecureJSON` JSON হাইজ্যাকিং ঠেকাতে রেসপন্সের শুরুতে `while(1);` যোগ করে।

```go
c.SecureJSON(200, gin.H{"data": userInput})
```

### প্রয়োজনে Content-Type স্পষ্টভাবে সেট করা

```go
// For API endpoints, always return JSON
c.Header("Content-Type", "application/json; charset=utf-8")
c.Header("X-Content-Type-Options", "nosniff")
```

`X-Content-Type-Options: nosniff` হেডার ব্রাউজারের MIME-টাইপ স্নিফিং বন্ধ করে। ফলে সার্ভার রেসপন্সকে অন্য কিছু হিসেবে ঘোষণা করলে ব্রাউজার সেটিকে HTML হিসেবে ধরে না।

## সিকিউরিটি হেডার মিডলওয়্যার

সিকিউরিটি হেডার যোগ করা সুরক্ষা জোরদারের সবচেয়ে সহজ ও কার্যকর পদক্ষেপগুলোর একটি। বিস্তারিত উদাহরণের জন্য পূর্ণাঙ্গ [সিকিউরিটি হেডার](/bn/docs/middleware/security-headers/) পৃষ্ঠাটি দেখুন। নিচে অপরিহার্য হেডারগুলোর একটি সংক্ষিপ্ত সারাংশ দেওয়া হলো।

```go
func SecurityHeaders() gin.HandlerFunc {
  return func(c *gin.Context) {
    c.Header("X-Frame-Options", "DENY")
    c.Header("X-Content-Type-Options", "nosniff")
    c.Header("Strict-Transport-Security", "max-age=31536000; includeSubDomains")
    c.Header("Content-Security-Policy", "default-src 'self'")
    c.Header("Referrer-Policy", "strict-origin")
    c.Header("Permissions-Policy", "geolocation=(), camera=(), microphone=()")
    c.Next()
  }
}
```

| হেডার | যা প্রতিরোধ করে |
|--------|-----------------|
| `X-Frame-Options: DENY` | iframe-এর মাধ্যমে ক্লিকজ্যাকিং |
| `X-Content-Type-Options: nosniff` | MIME-টাইপ স্নিফিং আক্রমণ |
| `Strict-Transport-Security` | প্রোটোকল ডাউনগ্রেড ও কুকি হাইজ্যাকিং |
| `Content-Security-Policy` | XSS ও ডেটা ইনজেকশন |
| `Referrer-Policy` | তৃতীয় পক্ষের কাছে সংবেদনশীল URL প্যারামিটার ফাঁস হওয়া |
| `Permissions-Policy` | ব্রাউজার API-এর (ক্যামেরা, মাইক ইত্যাদি) অননুমোদিত ব্যবহার |

## বিশ্বস্ত প্রক্সি

আপনার অ্যাপ্লিকেশন রিভার্স প্রক্সি বা লোড ব্যালান্সারের পেছনে চললে কোন প্রক্সিগুলোকে বিশ্বাস করতে হবে তা Gin-কে জানাতে হবে। এই কনফিগারেশন না থাকলে আক্রমণকারীরা `X-Forwarded-For` হেডার জাল করে IP-ভিত্তিক অ্যাক্সেস নিয়ন্ত্রণ ও রেট লিমিটিং এড়িয়ে যেতে পারে।

```go
// Trust only your known proxy addresses
router.SetTrustedProxies([]string{"10.0.0.1", "192.168.1.0/24"})
```

পূর্ণ ব্যাখ্যা ও কনফিগারেশন অপশনের জন্য [বিশ্বস্ত প্রক্সি](/bn/docs/server-config/trusted-proxies/) পৃষ্ঠাটি দেখুন।

## HTTPS ও TLS

প্রোডাকশনের সব Gin অ্যাপ্লিকেশনের ট্রাফিক HTTPS-এর মাধ্যমে পরিবেশন করা উচিত। Gin, Let's Encrypt-এর মাধ্যমে স্বয়ংক্রিয় TLS সার্টিফিকেট সাপোর্ট করে।

```go
import "github.com/gin-gonic/autotls"

func main() {
  r := gin.Default()
  // ... routes ...
  log.Fatal(autotls.Run(r, "example.com"))
}
```

কাস্টম সার্টিফিকেট ম্যানেজারসহ সেটআপের সম্পূর্ণ নির্দেশনার জন্য [Let's Encrypt সমর্থন](/bn/docs/server-config/support-lets-encrypt/) পৃষ্ঠাটি দেখুন।

:::note
প্রোটোকল ডাউনগ্রেড আক্রমণ ঠেকাতে সব সময় HTTPS-এর সঙ্গে `Strict-Transport-Security` হেডার (HSTS) ব্যবহার করুন। একবার HSTS হেডার সেট হলে ব্রাউজার সাধারণ HTTP-তে সংযোগ করতে অস্বীকার করবে।
:::

## আরও দেখুন

- [সিকিউরিটি হেডার](/bn/docs/middleware/security-headers/)
- [বিশ্বস্ত প্রক্সি](/bn/docs/server-config/trusted-proxies/)
- [Let's Encrypt সমর্থন](/bn/docs/server-config/support-lets-encrypt/)
- [কাস্টম মিডলওয়্যার](/bn/docs/middleware/custom-middleware/)
- [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/)
