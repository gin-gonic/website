---
title: "কীভাবে লগ ফাইল লিখবেন"
sidebar:
  order: 1
---

যেসব প্রোডাকশন অ্যাপ্লিকেশনে ডিবাগিং, অডিট বা মনিটরিংয়ের জন্য রিকোয়েস্টের ইতিহাস সংরক্ষণ করতে হয়, সেখানে ফাইলে লগ লেখা অপরিহার্য। ডিফল্টভাবে Gin সব লগ আউটপুট `os.Stdout`-এ লেখে। রাউটার তৈরি করার আগে `gin.DefaultWriter` সেট করে আপনি এটি অন্য জায়গায় পাঠাতে পারেন।

```go
package main

import (
  "io"
  "os"

  "github.com/gin-gonic/gin"
)

func main() {
    // Disable Console Color, you don't need console color when writing the logs to file.
    gin.DisableConsoleColor()

    // Logging to a file.
    f, _ := os.Create("gin.log")
    gin.DefaultWriter = io.MultiWriter(f)

    // Use the following code if you need to write the logs to file and console at the same time.
    // gin.DefaultWriter = io.MultiWriter(f, os.Stdout)

    router := gin.Default()
    router.GET("/ping", func(c *gin.Context) {
        c.String(200, "pong")
    })

    router.Run(":8080")
}
```

### ফাইল ও কনসোল দুই জায়গায় লেখা

Go-এর স্ট্যান্ডার্ড লাইব্রেরির `io.MultiWriter` ফাংশন একাধিক `io.Writer` মান নেয় এবং প্রতিটি রাইট সবগুলোতে পাঠায়। ডেভেলপমেন্টের সময় টার্মিনালে লগ দেখার পাশাপাশি তা ডিস্কেও সংরক্ষণ করতে চাইলে এটি কাজে লাগে:

```go
f, _ := os.Create("gin.log")
gin.DefaultWriter = io.MultiWriter(f, os.Stdout)
```

এই সেটআপে প্রতিটি লগ এন্ট্রি একই সঙ্গে `gin.log` ও কনসোলে লেখা হয়।

### প্রোডাকশনে লগ রোটেশন

উপরের উদাহরণে `os.Create` ব্যবহার করা হয়েছে, যা প্রতিবার অ্যাপ্লিকেশন চালু হওয়ার সময় লগ ফাইলের আগের সব লেখা মুছে ফেলে। প্রোডাকশনে সাধারণত আগের লগের শেষে নতুন লগ যোগ করতে হয় এবং আকার বা সময় অনুযায়ী ফাইল রোটেট করতে হয়। এর জন্য [lumberjack](https://github.com/natefinch/lumberjack)-এর মতো একটি লগ রোটেশন লাইব্রেরি ব্যবহারের কথা বিবেচনা করুন:

```go
import "gopkg.in/natefinch/lumberjack.v2"

func main() {
    gin.DisableConsoleColor()

    gin.DefaultWriter = &lumberjack.Logger{
        Filename:   "gin.log",
        MaxSize:    100, // megabytes
        MaxBackups: 3,
        MaxAge:     28, // days
    }

    router := gin.Default()
    router.GET("/ping", func(c *gin.Context) {
        c.String(200, "pong")
    })

    router.Run(":8080")
}
```

### আরও দেখুন

- [কাস্টম লগ ফরম্যাট](../custom-log-format/) -- লগ লাইনের নিজস্ব ফরম্যাট নির্ধারণ করুন।
- [লগ আউটপুটের রং নিয়ন্ত্রণ](../controlling-log-output-coloring/) -- রঙিন আউটপুট বন্ধ করুন বা বাধ্যতামূলকভাবে চালু রাখুন।
- [লগিং এড়িয়ে যাওয়া](../skip-logging/) -- নির্দিষ্ট রাউটকে লগ থেকে বাদ দিন।
