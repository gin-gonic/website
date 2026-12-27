---
title: "রাউটিং"
sidebar:
  order: 3
---

Gin-এ [httprouter](https://github.com/julienschmidt/httprouter)-এর ওপর তৈরি একটি শক্তিশালী রাউটিং ব্যবস্থা রয়েছে, যা উচ্চ পারফরম্যান্সে URL মেলায়। রাউট সংরক্ষণ ও খোঁজার জন্য httprouter ভেতরে একটি [রেডিক্স ট্রি](https://en.wikipedia.org/wiki/Radix_tree) (একে কম্প্রেসড ট্রাইও বলা হয়) ব্যবহার করে। ফলে রাউট মেলানো অত্যন্ত দ্রুত হয় এবং প্রতিবার খোঁজার সময় কোনো মেমরি অ্যালোকেশন লাগে না। এ কারণে Gin সবচেয়ে দ্রুত Go ওয়েব ফ্রেমওয়ার্কগুলোর একটি।

রাউট রেজিস্টার করতে ইঞ্জিনের (বা কোনো রাউট গ্রুপের) একটি HTTP মেথড কল করে URL প্যাটার্ন এবং এক বা একাধিক হ্যান্ডলার ফাংশন দিতে হয়:

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/hello", func(c *gin.Context) {
    c.String(http.StatusOK, "Hello, World!")
  })

  router.POST("/users", func(c *gin.Context) {
    name := c.PostForm("name")
    c.JSON(http.StatusCreated, gin.H{"user": name})
  })

  router.Run(":8080")
}
```

## রেজিস্টার করা রাউটের তালিকা

`router.Routes()` গ্রুপের রাউটসহ রেজিস্টার করা প্রতিটি রাউটের মেথড, পাথ ও হ্যান্ডলারের নাম ফেরত দেয়। এই উদাহরণে একটি এন্ডপয়েন্টের মাধ্যমে সেগুলো দেখানো হয়েছে:

```go
router.GET("/routes", func(c *gin.Context) {
  routes := []gin.H{}
  for _, route := range router.Routes() {
    routes = append(routes, gin.H{
      "method":  route.Method,
      "path":    route.Path,
      "handler": route.Handler,
    })
  }
  c.JSON(http.StatusOK, routes)
})
```

## এই বিভাগে

নিচের পেজগুলোতে রাউটিংয়ের প্রতিটি বিষয় বিস্তারিত আলোচনা করা হয়েছে:

- [**HTTP মেথড ব্যবহার করা**](./http-method/) -- GET, POST, PUT, DELETE, PATCH, HEAD ও OPTIONS-এর জন্য রাউট রেজিস্টার করুন।
- [**QUERY মেথড ব্যবহার করা**](./query-method/) -- QUERY মেথড দিয়ে রিকোয়েস্ট বডিতে কোয়েরি পাঠান (v1.13+)।
- [**পাথের প্যারামিটার**](./param-in-path/) -- URL পাথের ডাইনামিক অংশ গ্রহণ করুন (যেমন `/user/:name`)।
- [**কোয়েরি স্ট্রিং প্যারামিটার**](./querystring-param/) -- রিকোয়েস্ট URL থেকে কোয়েরি স্ট্রিংয়ের মান পড়ুন।
- [**কোয়েরি ও পোস্ট ফর্ম**](./query-and-post-form/) -- একই হ্যান্ডলারে কোয়েরি স্ট্রিং ও POST ফর্মের ডেটা দুটিই ব্যবহার করুন।
- [**কোয়েরি স্ট্রিং বা পোস্ট ফর্ম হিসেবে ম্যাপ**](./map-as-querystring-or-postform/) -- কোয়েরি স্ট্রিং বা POST ফর্ম থেকে ম্যাপ প্যারামিটার বাইন্ড করুন।
- [**Multipart/urlencoded ফর্ম**](./multipart-urlencoded-form/) -- `multipart/form-data` ও `application/x-www-form-urlencoded` বডি পার্স করুন।
- [**ফাইল আপলোড**](./upload-file/) -- একটি বা একাধিক ফাইল আপলোড সামলান।
- [**রাউট গ্রুপ করা**](./grouping-routes/) -- একই প্রিফিক্স ও অভিন্ন মিডলওয়্যারের অধীনে রাউট গুছিয়ে রাখুন।
- [**রিডাইরেক্ট**](./redirects/) -- HTTP ও রাউটার স্তরে রিডাইরেক্ট করুন।
