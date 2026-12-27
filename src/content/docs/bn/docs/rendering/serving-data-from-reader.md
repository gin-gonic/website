---
title: "রিডার থেকে ডেটা পরিবেশন"
sidebar:
  order: 8
---

`DataFromReader` দিয়ে আপনি যেকোনো `io.Reader` থেকে ডেটা সরাসরি HTTP রেসপন্সে স্ট্রিম করতে পারেন, আগে পুরো কনটেন্ট মেমরিতে বাফার করতে হয় না। প্রক্সি এন্ডপয়েন্ট তৈরি করতে বা দূরবর্তী উৎস থেকে বড় ফাইল দক্ষতার সঙ্গে পরিবেশন করতে এটি অপরিহার্য।

**সাধারণ ব্যবহার:**

- **দূরবর্তী রিসোর্স প্রক্সি করা** — বাইরের কোনো সার্ভিস (যেমন ক্লাউড স্টোরেজ API বা CDN) থেকে ফাইল এনে ক্লায়েন্টের কাছে পাঠানো। ডেটা পুরোপুরি মেমরিতে লোড না হয়েই আপনার সার্ভারের মধ্য দিয়ে প্রবাহিত হয়।
- **তৈরি করা কনটেন্ট পরিবেশন** — ডাইনামিকভাবে তৈরি ডেটা (যেমন CSV এক্সপোর্ট বা রিপোর্ট ফাইল) তৈরি হওয়ার সঙ্গে সঙ্গে স্ট্রিম করা।
- **বড় ফাইল ডাউনলোড** — মেমরিতে রাখার পক্ষে বেশি বড় ফাইল ডিস্ক বা দূরবর্তী উৎস থেকে খণ্ডে খণ্ডে পড়ে পরিবেশন করা।

মেথডটির সিগনেচার হলো `c.DataFromReader(code, contentLength, contentType, reader, extraHeaders)`। আপনাকে দিতে হবে HTTP স্ট্যাটাস কোড, কনটেন্টের দৈর্ঘ্য (যাতে ক্লায়েন্ট মোট আকার জানতে পারে), MIME টাইপ, যে `io.Reader` থেকে স্ট্রিম করা হবে সেটি এবং চাইলে অতিরিক্ত রেসপন্স হেডারের একটি ম্যাপ (যেমন ফাইল ডাউনলোডের জন্য `Content-Disposition`)।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()
  router.GET("/someDataFromReader", func(c *gin.Context) {
    response, err := http.Get("https://raw.githubusercontent.com/gin-gonic/logo/master/color.png")
    if err != nil {
      c.Status(http.StatusServiceUnavailable)
      return
    }

    reader := response.Body
    defer reader.Close()

    if response.StatusCode != http.StatusOK {
      c.Status(http.StatusServiceUnavailable)
      return
    }

    contentLength := response.ContentLength
    contentType := response.Header.Get("Content-Type")

    extraHeaders := map[string]string{
      "Content-Disposition": `attachment; filename="gopher.png"`,
    }

    c.DataFromReader(http.StatusOK, contentLength, contentType, reader, extraHeaders)
  })
  router.Run(":8080")
}
```

এই উদাহরণে Gin GitHub থেকে একটি ছবি এনে ডাউনলোডযোগ্য অ্যাটাচমেন্ট হিসেবে সরাসরি ক্লায়েন্টের কাছে স্ট্রিম করে। ছবির বাইটগুলো কোনো বাফারে জমা না হয়ে আপস্ট্রিম HTTP রেসপন্স বডি থেকে ক্লায়েন্টের রেসপন্সে চলে যায়। `DataFromReader` রিডারটি বন্ধ করে না, তাই হ্যান্ডলারকেই `response.Body` বন্ধ করতে হবে। রিকোয়েস্ট সফল হওয়ার পর `defer reader.Close()` প্রতিটি পথেই এই কাজটি করে, এমনকি আপস্ট্রিম স্ট্যাটাস `200` না হলেও।
