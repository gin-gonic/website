---
title: "রিডাইরেক্ট"
sidebar:
  order: 9
---

Gin দুই ধরনের রিডাইরেক্ট সাপোর্ট করে: HTTP রিডাইরেক্ট (ক্লায়েন্টকে অন্য URL-এ পাঠানো) এবং রাউটার রিডাইরেক্ট (ক্লায়েন্টের কাছে ফিরে না গিয়ে সার্ভারের ভেতরেই রিকোয়েস্ট অন্য হ্যান্ডলারে পাঠানো)।

## HTTP রিডাইরেক্ট

ক্লায়েন্টকে রিডাইরেক্ট করতে উপযুক্ত HTTP স্ট্যাটাস কোডসহ `c.Redirect` ব্যবহার করুন:

- **301 (`http.StatusMovedPermanently`)** — রিসোর্সটি স্থায়ীভাবে সরে গেছে। ব্রাউজার ও সার্চ ইঞ্জিন তাদের ক্যাশ হালনাগাদ করে।
- **302 (`http.StatusFound`)** — অস্থায়ী রিডাইরেক্ট। ব্রাউজার নতুন URL-এ যায়, কিন্তু সেটি ক্যাশ করে না। POST-এর পর ব্রাউজার সাধারণত GET ব্যবহার করে, তাই ব্যবহারকারীকে ফলাফলের পেজে পাঠাতে এটি ব্যবহার করুন।
- **307 (`http.StatusTemporaryRedirect`)** — 302-এর মতো, তবে ব্রাউজারকে মূল HTTP মেথড বজায় রাখতে হয় (POST রিডাইরেক্টের জন্য উপযোগী)।
- **308 (`http.StatusPermanentRedirect`)** — 301-এর মতো, তবে ব্রাউজারকে মূল HTTP মেথড বজায় রাখতে হয়।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  // External redirect (GET)
  router.GET("/old", func(c *gin.Context) {
    c.Redirect(http.StatusMovedPermanently, "https://www.google.com/")
  })

  // Redirect from POST to a result page -- browsers follow a 302 with GET
  router.POST("/submit", func(c *gin.Context) {
    c.Redirect(http.StatusFound, "/result")
  })

  // Internal router redirect (no HTTP round-trip)
  router.GET("/test", func(c *gin.Context) {
    c.Request.URL.Path = "/final"
    router.HandleContext(c)
  })

  router.GET("/final", func(c *gin.Context) {
    c.JSON(http.StatusOK, gin.H{"hello": "world"})
  })

  router.GET("/result", func(c *gin.Context) {
    c.String(http.StatusOK, "Redirected here!")
  })

  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# GET redirect -- follows to Google (use -L to follow, -I to see headers only)
curl -I http://localhost:8080/old
# Output includes: HTTP/1.1 301 Moved Permanently
# Output includes: Location: https://www.google.com/

# POST redirect -- returns 302 with new location
curl -X POST -I http://localhost:8080/submit
# Output includes: HTTP/1.1 302 Found
# Output includes: Location: /result

# Internal redirect -- handled server-side, client sees final response
curl http://localhost:8080/test
# Output: {"hello":"world"}
```

:::caution
POST হ্যান্ডলার থেকে রিডাইরেক্ট করার সময় ক্লায়েন্টকে একই মেথড ও বডি দিয়ে রিকোয়েস্টটি আবার পাঠাতে হলে `307` বা `308` ব্যবহার করুন। `301` বা `302`-এর পর ব্রাউজার সাধারণত POST-কে GET-এ বদলে দেয় এবং বডি বাদ দেয়। শুধু এমনটি চাইলেই `302` ব্যবহার করুন, যেমন ফর্ম জমা দেওয়ার পর ফলাফলের পেজ দেখাতে।
:::

:::tip
`router.HandleContext(c)` দিয়ে করা অভ্যন্তরীণ রিডাইরেক্ট ক্লায়েন্টকে কোনো রিডাইরেক্ট রেসপন্স পাঠায় না। রিকোয়েস্টটি সার্ভারের ভেতরেই নতুন করে রাউট করা হয়। এটি দ্রুততর এবং ক্লায়েন্ট তা টের পায় না।
:::

## আরও দেখুন

- [রাউট গ্রুপ করা](/bn/docs/routing/grouping-routes/)
