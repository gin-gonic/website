---
title: "Let's Encrypt সমর্থন"
sidebar:
  order: 3
---

[gin-gonic/autotls](https://github.com/gin-gonic/autotls) প্যাকেজটি Let's Encrypt-এর মাধ্যমে স্বয়ংক্রিয় HTTPS সুবিধা দেয়। এটি সার্টিফিকেট ইস্যু ও নবায়ন নিজে থেকেই সামলায়, তাই খুব সামান্য কনফিগারেশনেই আপনি HTTPS চালু করতে পারেন।

## দ্রুত শুরু

সবচেয়ে সহজ উপায় হলো আপনার রাউটার এবং এক বা একাধিক ডোমেইন নাম দিয়ে `autotls.Run` কল করা:

```go
package main

import (
  "log"

  "github.com/gin-gonic/autotls"
  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(200, "pong")
  })

  log.Fatal(autotls.Run(router, "example1.com", "example2.com"))
}
```

## কাস্টম autocert ম্যানেজার

আরও নিয়ন্ত্রণ চাইলে — যেমন সার্টিফিকেট ক্যাশের ডিরেক্টরি নির্ধারণ করা বা অনুমোদিত হোস্টনেম সীমিত করা — একটি কাস্টম `autocert.Manager`-সহ `autotls.RunWithManager` ব্যবহার করুন:

```go
package main

import (
  "log"

  "github.com/gin-gonic/autotls"
  "github.com/gin-gonic/gin"
  "golang.org/x/crypto/acme/autocert"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(200, "pong")
  })

  m := autocert.Manager{
    Prompt:     autocert.AcceptTOS,
    HostPolicy: autocert.HostWhitelist("example1.com", "example2.com"),
    Cache:      autocert.DirCache("/var/www/.cache"),
  }

  log.Fatal(autotls.RunWithManager(router, &m))
}
```

:::note
Let's Encrypt-এর জন্য আপনার সার্ভারের পোর্ট 80 ও 443 পাবলিক ইন্টারনেট থেকে অ্যাক্সেসযোগ্য হতে হবে। localhost-এ বা আগত সংযোগ ব্লক করে এমন ফায়ারওয়ালের পেছনে এটি কাজ করবে না।
:::

## আরও দেখুন

- [কাস্টম HTTP কনফিগারেশন](/bn/docs/server-config/custom-http-config/)
