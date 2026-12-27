---
title: "কাস্টম মিডলওয়্যার"
sidebar:
  order: 3
---

Gin মিডলওয়্যার হলো এমন একটি ফাংশন, যা একটি `gin.HandlerFunc` রিটার্ন করে। মিডলওয়্যার মূল হ্যান্ডলারের আগে, পরে বা উভয় সময়েই চলতে পারে। তাই লগিং, অথেনটিকেশন, এরর হ্যান্ডলিং এবং অ্যাপ্লিকেশনজুড়ে প্রয়োজন হয় এমন অন্যান্য কাজে এটি উপযোগী।

### মিডলওয়্যার এক্সিকিউশনের ধারা

একটি মিডলওয়্যার ফাংশনের দুটি পর্যায় থাকে, যেগুলোকে `c.Next()` কল আলাদা করে:

- **`c.Next()`-এর আগে** -- এখানকার কোড রিকোয়েস্ট মূল হ্যান্ডলারে পৌঁছানোর আগে চলে। শুরুর সময় রেকর্ড করা, টোকেন যাচাই করা বা `c.Set()` দিয়ে কনটেক্সটে মান সেট করার মতো প্রস্তুতিমূলক কাজে এই পর্যায়টি ব্যবহার করুন।
- **`c.Next()`** -- এটি চেইনের পরবর্তী হ্যান্ডলারকে কল করে (সেটি আরেকটি মিডলওয়্যার বা চূড়ান্ত রাউট হ্যান্ডলার হতে পারে)। পরবর্তী সব হ্যান্ডলার শেষ না হওয়া পর্যন্ত এক্সিকিউশন এখানে থেমে থাকে।
- **`c.Next()`-এর পরে** -- এখানকার কোড মূল হ্যান্ডলার শেষ হওয়ার পর চলে। ক্লিনআপ, রেসপন্সের স্ট্যাটাস লগ করা বা লেটেন্সি মাপার জন্য এই পর্যায়টি ব্যবহার করুন।

চেইনটি পুরোপুরি থামাতে চাইলে (যেমন অথেনটিকেশন ব্যর্থ হলে) `c.Next()`-এর বদলে `c.Abort()` কল করুন। এতে বাকি হ্যান্ডলারগুলো আর চলে না। এর সঙ্গে একটি রেসপন্সও দিতে পারেন, যেমন `c.AbortWithStatusJSON(401, gin.H{"error": "unauthorized"})`।

```go
package main

import (
  "log"
  "time"

  "github.com/gin-gonic/gin"
)

func Logger() gin.HandlerFunc {
  return func(c *gin.Context) {
    t := time.Now()

    // Set example variable
    c.Set("example", "12345")

    // before request

    c.Next()

    // after request
    latency := time.Since(t)
    log.Print(latency)

    // access the status we are sending
    status := c.Writer.Status()
    log.Println(status)
  }
}

func main() {
  r := gin.New()
  r.Use(Logger())

  r.GET("/test", func(c *gin.Context) {
    example := c.MustGet("example").(string)

    // it would print: "12345"
    log.Println(example)
  })

  // Listen and serve on 0.0.0.0:8080
  r.Run(":8080")
}
```

### চেষ্টা করে দেখুন

```bash
curl http://localhost:8080/test
```

`Logger` মিডলওয়্যারের মধ্য দিয়ে যাওয়া প্রতিটি রিকোয়েস্টের লেটেন্সি ও HTTP স্ট্যাটাস কোড সার্ভারের লগে দেখা যাবে।

## আরও দেখুন

- [এরর হ্যান্ডলিং মিডলওয়্যার](/bn/docs/middleware/error-handling-middleware/)
- [মিডলওয়্যার ব্যবহার](/bn/docs/middleware/using-middleware/)
