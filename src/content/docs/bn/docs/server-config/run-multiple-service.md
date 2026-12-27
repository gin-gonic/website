---
title: "একাধিক সার্ভিস চালানো"
sidebar:
  order: 4
---

`golang.org/x/sync/errgroup` প্যাকেজের `errgroup.Group` ব্যবহার করে আপনি একই প্রসেসে একাধিক Gin সার্ভার চালাতে পারেন, প্রতিটি আলাদা পোর্টে। আলাদা বাইনারি ডিপ্লয় না করেই পৃথক API চালু করতে চাইলে (যেমন 8080 পোর্টে একটি পাবলিক API এবং 8081 পোর্টে একটি অ্যাডমিন API) এটি কাজে লাগে।

প্রতিটি সার্ভারের নিজস্ব রাউটার, মিডলওয়্যার স্ট্যাক এবং `http.Server` কনফিগারেশন থাকে।

```go
package main

import (
  "log"
  "net/http"
  "time"

  "github.com/gin-gonic/gin"
  "golang.org/x/sync/errgroup"
)

var (
  g errgroup.Group
)

func router01() http.Handler {
  e := gin.New()
  e.Use(gin.Recovery())
  e.GET("/", func(c *gin.Context) {
    c.JSON(http.StatusOK, gin.H{
      "code":    http.StatusOK,
      "message": "Welcome server 01",
    })
  })

  return e
}

func router02() http.Handler {
  e := gin.New()
  e.Use(gin.Recovery())
  e.GET("/", func(c *gin.Context) {
    c.JSON(http.StatusOK, gin.H{
      "code":    http.StatusOK,
      "message": "Welcome server 02",
    })
  })

  return e
}

func main() {
  server01 := &http.Server{
    Addr:         ":8080",
    Handler:      router01(),
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
  }

  server02 := &http.Server{
    Addr:         ":8081",
    Handler:      router02(),
    ReadTimeout:  5 * time.Second,
    WriteTimeout: 10 * time.Second,
  }

  g.Go(func() error {
    return server01.ListenAndServe()
  })

  g.Go(func() error {
    return server02.ListenAndServe()
  })

  if err := g.Wait(); err != nil {
    log.Fatal(err)
  }
}
```

## পরীক্ষা করুন

```sh
# Server 01 on port 8080
curl http://localhost:8080/
# Output: {"code":200,"message":"Welcome server 01"}

# Server 02 on port 8081
curl http://localhost:8081/
# Output: {"code":200,"message":"Welcome server 02"}
```

:::note
কোনো একটি সার্ভার চালু হতে ব্যর্থ হলে (যেমন পোর্ট আগে থেকেই ব্যবহৃত হলে) `g.Wait()` প্রথম এররটি রিটার্ন করে। প্রসেসটি চালু থাকতে হলে দুটি সার্ভারই সফলভাবে শুরু হতে হবে।
:::

## আরও দেখুন

- [কাস্টম HTTP কনফিগারেশন](/bn/docs/server-config/custom-http-config/)
- [গ্রেসফুল রিস্টার্ট বা স্টপ](/bn/docs/server-config/graceful-restart-or-stop/)
