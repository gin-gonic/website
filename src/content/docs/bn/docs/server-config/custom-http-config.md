---
title: "কাস্টম HTTP কনফিগারেশন"
sidebar:
  order: 1
---

ডিফল্টভাবে `router.Run()` একটি সাধারণ HTTP সার্ভার চালু করে। প্রোডাকশনে ব্যবহারের জন্য আপনার টাইমআউট, হেডারের সীমা বা TLS সেটিংস কাস্টমাইজ করার প্রয়োজন হতে পারে। এজন্য নিজের `http.Server` তৈরি করে Gin রাউটারকে `Handler` হিসেবে দিন।

## সাধারণ ব্যবহার

Gin রাউটারটি সরাসরি `http.ListenAndServe`-এ দিন:

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  http.ListenAndServe(":8080", router)
}
```

## কাস্টম সার্ভার সেটিংস সহ

রিড/রাইট টাইমআউট ও অন্যান্য অপশন কনফিগার করতে একটি `http.Server` স্ট্রাক্ট তৈরি করুন:

```go
package main

import (
  "net/http"
  "time"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  s := &http.Server{
    Addr:              ":8080",
    Handler:           router,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      10 * time.Second,
    MaxHeaderBytes:    1 << 20,
  }
  s.ListenAndServe()
}
```

## হেডার পড়ার টাইমআউট (v1.13+)

রিকোয়েস্ট হেডারের জন্য সার্ভার কতক্ষণ অপেক্ষা করবে শুধু সেটুকু সীমিত করতে চাইলে নিজের `http.Server` দরকার নেই। `Engine.ReadHeaderTimeout` সেট করুন। এটি `Run`, `RunTLS`, `RunUnix`, `RunFd` ও `RunListener` দিয়ে চালু করা সার্ভারে প্রযোজ্য:

```go
router := gin.Default()
router.ReadHeaderTimeout = 5 * time.Second
router.Run(":8080")
```

ডিফল্ট মান 10 সেকেন্ড, যা Slowloris আক্রমণ থেকে সুরক্ষা দেয়। শূন্য বা ঋণাত্মক মান দিলেও ডিফল্ট মানই ব্যবহৃত হয়, তাই এভাবে টাইমআউট বন্ধ করা যায় না। আপনার নিজের তৈরি `http.Server`-এ Gin এই সেটিং প্রয়োগ করে না। সেক্ষেত্রে ওপরের উদাহরণের মতো এর `ReadHeaderTimeout` ফিল্ড সেট করুন।

## পরীক্ষা করুন

```sh
curl http://localhost:8080/ping
# Output: pong
```

## আরও দেখুন

- [গ্রেসফুল রিস্টার্ট বা স্টপ](/bn/docs/server-config/graceful-restart-or-stop/)
- [একাধিক সার্ভিস চালানো](/bn/docs/server-config/run-multiple-service/)
