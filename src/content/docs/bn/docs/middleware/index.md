---
title: "মিডলওয়্যার"
sidebar:
  order: 0
---

Gin-এ মিডলওয়্যারের মাধ্যমে HTTP রিকোয়েস্ট রাউট হ্যান্ডলারে পৌঁছানোর আগেই সেটি প্রক্রিয়া করা যায়। মিডলওয়্যার ফাংশনের সিগনেচার রাউট হ্যান্ডলারের মতোই -- `gin.HandlerFunc` -- এবং এটি সাধারণত `c.Next()` কল করে চেইনের পরবর্তী হ্যান্ডলারের কাছে নিয়ন্ত্রণ হস্তান্তর করে।

## মিডলওয়্যার যেভাবে কাজ করে

মিডলওয়্যার চালানোর জন্য Gin **অনিয়ন মডেল** (পেঁয়াজের মতো স্তরবিন্যাস) ব্যবহার করে। প্রতিটি মিডলওয়্যার দুটি ধাপে চলে:

1. **হ্যান্ডলারের আগে** -- `c.Next()`-এর আগের কোড রাউট হ্যান্ডলারের আগে চলে।
2. **হ্যান্ডলারের পরে** -- `c.Next()`-এর পরের কোড রাউট হ্যান্ডলারের কাজ শেষ হওয়ার পরে চলে।

অর্থাৎ মিডলওয়্যার পেঁয়াজের স্তরের মতো হ্যান্ডলারকে ঘিরে রাখে। সবার আগে যুক্ত করা মিডলওয়্যারটি থাকে সবচেয়ে বাইরের স্তরে।

```go
func Logger() gin.HandlerFunc {
  return func(c *gin.Context) {
    start := time.Now()

    // Pre-handler phase
    c.Next()

    // Post-handler phase
    latency := time.Since(start)
    log.Printf("Request took %v", latency)
  }
}
```

## মিডলওয়্যার যুক্ত করা

Gin-এ তিনভাবে মিডলওয়্যার যুক্ত করা যায়:

```go
// 1. Global -- applies to all routes
router := gin.New()
router.Use(Logger(), Recovery())

// 2. Group -- applies to all routes in the group
v1 := router.Group("/v1")
v1.Use(AuthRequired())
{
  v1.GET("/users", listUsers)
}

// 3. Per-route -- applies to a single route
router.GET("/benchmark", BenchmarkMiddleware(), benchHandler)
```

বিস্তৃত পরিসরে যুক্ত করা মিডলওয়্যার আগে চলে। ওপরের উদাহরণে `GET /v1/users`-এ রিকোয়েস্ট এলে প্রথমে `Logger`, তারপর `Recovery`, তারপর `AuthRequired` এবং সবশেষে `listUsers` চলবে।

## এই বিভাগে

- [**মিডলওয়্যার ব্যবহার**](./using-middleware/) -- গ্লোবালভাবে, গ্রুপে বা আলাদা রাউটে মিডলওয়্যার যুক্ত করুন
- [**কাস্টম মিডলওয়্যার**](./custom-middleware/) -- নিজের মিডলওয়্যার ফাংশন লিখুন
- [**BasicAuth মিডলওয়্যার ব্যবহার**](./using-basicauth-middleware/) -- HTTP Basic Authentication
- [**মিডলওয়্যারের ভেতরে গোরুটিন**](./goroutines-inside-a-middleware/) -- মিডলওয়্যার থেকে নিরাপদে ব্যাকগ্রাউন্ড টাস্ক চালান
- [**কাস্টম HTTP কনফিগারেশন**](../server-config/custom-http-config/) -- সার্ভারের টাইমআউট ও সীমা কাস্টমাইজ করুন
- [**সিকিউরিটি হেডার**](./security-headers/) -- প্রচলিত সিকিউরিটি হেডার সেট করুন
