---
title: "গ্রেসফুল রিস্টার্ট বা স্টপ"
sidebar:
  order: 5
---

সার্ভার প্রসেস বন্ধ হওয়ার সিগন্যাল পেলে (যেমন ডিপ্লয়মেন্ট বা স্কেলিংয়ের সময়) সঙ্গে সঙ্গে বন্ধ হয়ে গেলে চলমান সব রিকোয়েস্ট হারিয়ে যায়। এতে ক্লায়েন্টের সংযোগ ছিন্ন হয় এবং চলমান কাজ অসম্পূর্ণ বা ত্রুটিপূর্ণ থেকে যেতে পারে। **গ্রেসফুল শাটডাউন** এই সমস্যার সমাধান করে এভাবে:

- **চলমান রিকোয়েস্ট শেষ করা** -- যেসব রিকোয়েস্ট ইতিমধ্যে প্রসেস হচ্ছে, সেগুলো শেষ হওয়ার সময় পায়। ফলে ক্লায়েন্ট কানেকশন রিসেটের বদলে সঠিক রেসপন্স পায়।
- **কানেকশন ধাপে ধাপে খালি করা** -- সার্ভার নতুন কানেকশন নেওয়া বন্ধ করে, তবে বিদ্যমান কানেকশনগুলোকে শেষ হতে দেয়। ফলে হঠাৎ সংযোগ বিচ্ছিন্ন হয় না।
- **রিসোর্স গুছিয়ে বন্ধ করা** -- খোলা ডেটাবেস কানেকশন, ফাইল হ্যান্ডল ও ব্যাকগ্রাউন্ড ওয়ার্কার ঠিকভাবে বন্ধ হয়। এতে ডেটা নষ্ট হওয়া বা রিসোর্স লিক এড়ানো যায়।
- **ডাউনটাইম ছাড়া ডিপ্লয়মেন্ট** -- লোড ব্যালান্সারের সঙ্গে গ্রেসফুল শাটডাউন ব্যবহার করলে ব্যবহারকারীর চোখে পড়ার মতো কোনো এরর ছাড়াই নতুন ভার্সন চালু করা যায়।

Go-তে এটি করার কয়েকটি উপায় আছে।

ডিফল্ট `ListenAndServe`-এর বদলে [fvbock/endless](https://github.com/fvbock/endless) ব্যবহার করা যায়। বিস্তারিত জানতে ইস্যু [#296](https://github.com/gin-gonic/gin/issues/296) দেখুন।

```go
router := gin.Default()
router.GET("/", handler)
// [...]
endless.ListenAndServe(":4242", router)
```

endless-এর বিকল্প:

* [manners](https://github.com/braintree/manners): একটি ভদ্র Go HTTP সার্ভার, যা গ্রেসফুলভাবে বন্ধ হয়।
* [graceful](https://github.com/tylerb/graceful): Graceful একটি Go প্যাকেজ, যা http.Handler সার্ভারের গ্রেসফুল শাটডাউন সম্ভব করে।
* [grace](https://github.com/facebookgo/grace): Go সার্ভারের জন্য গ্রেসফুল রিস্টার্ট ও ডাউনটাইম ছাড়া ডিপ্লয়।

Go 1.8 বা তার পরের ভার্সন ব্যবহার করলে এই লাইব্রেরি আপনার না-ও লাগতে পারে! গ্রেসফুল শাটডাউনের জন্য `http.Server`-এর বিল্ট-ইন [Shutdown()](https://golang.org/pkg/net/http/#Server.Shutdown) মেথড ব্যবহারের কথা ভাবুন। Gin-সহ সম্পূর্ণ [graceful-shutdown](https://github.com/gin-gonic/examples/tree/master/graceful-shutdown) উদাহরণটি দেখুন।

```go
//go:build go1.8
// +build go1.8

package main

import (
  "context"
  "log"
  "net/http"
  "os"
  "os/signal"
  "syscall"
  "time"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()
  router.GET("/", func(c *gin.Context) {
    time.Sleep(5 * time.Second)
    c.String(http.StatusOK, "Welcome Gin Server")
  })

  srv := &http.Server{
    Addr:    ":8080",
    Handler: router.Handler(),
  }

  go func() {
    // service connections
    if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
      log.Fatalf("listen: %s\n", err)
    }
  }()

  // Wait for interrupt signal to gracefully shutdown the server with
  // a timeout of 5 seconds.
  quit := make(chan os.Signal, 1)
  // kill (no params) by default sends syscall.SIGTERM
  // kill -2 is syscall.SIGINT
  // kill -9 is syscall.SIGKILL but can't be caught, so don't need add it
  signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
  <-quit
  log.Println("Shutdown Server ...")

  ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
  defer cancel()
  if err := srv.Shutdown(ctx); err != nil {
    log.Println("Server Shutdown:", err)
  }
  log.Println("Server exiting")
}
```
