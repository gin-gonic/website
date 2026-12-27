---
title: "ফাইল থেকে ডেটা পরিবেশন"
sidebar:
  order: 7
---

ক্লায়েন্টকে ফাইল পরিবেশন করার জন্য Gin কয়েকটি মেথড দেয়। প্রতিটি মেথড ভিন্ন ভিন্ন ক্ষেত্রে উপযোগী:

- **`c.File(path)`** -- লোকাল ফাইল সিস্টেম থেকে একটি ফাইল পরিবেশন করে। কনটেন্ট টাইপ স্বয়ংক্রিয়ভাবে শনাক্ত হয়। কম্পাইলের সময়ই ফাইলের সঠিক পাথ জানা থাকলে বা পাথটি আগেই যাচাই করা থাকলে এটি ব্যবহার করুন।
- **`c.FileFromFS(path, fs)`** -- একটি `http.FileSystem` ইন্টারফেস থেকে ফাইল পরিবেশন করে। এমবেড করা ফাইল সিস্টেম (`embed.FS`) বা কাস্টম স্টোরেজ ব্যাকএন্ড থেকে ফাইল পরিবেশন করতে, অথবা অ্যাক্সেস একটি নির্দিষ্ট ডিরেক্টরি ট্রিতে সীমাবদ্ধ রাখতে এটি কাজে লাগে।
- **`c.FileAttachment(path, filename)`** -- `Content-Disposition: attachment` হেডার সেট করে ফাইলটি ডাউনলোড হিসেবে পরিবেশন করে। ডিস্কে ফাইলটির মূল নাম যা-ই হোক, ব্রাউজার আপনার দেওয়া নামে ফাইলটি সংরক্ষণ করতে ব্যবহারকারীকে বলবে।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  // Serve a file inline (displayed in browser)
  router.GET("/local/file", func(c *gin.Context) {
    c.File("local/file.go")
  })

  // Serve a file from an http.FileSystem
  var fs http.FileSystem = http.Dir("/var/www/assets")
  router.GET("/fs/file", func(c *gin.Context) {
    c.FileFromFS("fs/file.go", fs)
  })

  // Serve a file as a downloadable attachment with a custom filename
  router.GET("/download", func(c *gin.Context) {
    c.FileAttachment("local/report-2024-q1.xlsx", "quarterly-report.xlsx")
  })

  router.Run(":8080")
}
```

curl দিয়ে আপনি ডাউনলোড এন্ডপয়েন্টটি পরীক্ষা করতে পারেন:

```sh
# The -v flag shows the Content-Disposition header
curl -v http://localhost:8080/download --output report.xlsx

# Serve a file inline
curl http://localhost:8080/local/file
```

`io.Reader` থেকে ডেটা স্ট্রিম করতে (যেমন দূরবর্তী URL বা ডায়নামিকভাবে তৈরি কনটেন্ট) এর বদলে `c.DataFromReader()` ব্যবহার করুন। বিস্তারিত জানতে [রিডার থেকে ডেটা পরিবেশন](/bn/docs/rendering/serving-data-from-reader/) দেখুন।

:::caution[নিরাপত্তা: পাথ ট্রাভার্সাল]
ব্যবহারকারীর ইনপুট কখনোই সরাসরি `c.File()` বা `c.FileAttachment()`-এ পাস করবেন না। আক্রমণকারী `../../etc/passwd`-এর মতো পাথ দিয়ে আপনার সার্ভারের যেকোনো ফাইল পড়ে ফেলতে পারে। সব সময় ফাইলের পাথ যাচাই ও স্যানিটাইজ করুন, অথবা অ্যাক্সেস একটি নির্দিষ্ট ডিরেক্টরিতে সীমাবদ্ধ রাখে এমন `http.FileSystem`-সহ `c.FileFromFS()` ব্যবহার করুন।

```go
// DANGEROUS -- never do this
router.GET("/files/:name", func(c *gin.Context) {
  c.File(c.Param("name")) // attacker controls the path
})

// SAFE -- restrict to a specific directory
var safeFS http.FileSystem = http.Dir("/var/www/public")
router.GET("/files/:name", func(c *gin.Context) {
  c.FileFromFS(c.Param("name"), safeFS)
})
```
:::
