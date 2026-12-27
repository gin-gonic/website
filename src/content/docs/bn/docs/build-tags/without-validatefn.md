---
title: "validateFn নিয়ম ছাড়া বিল্ড করা"
sidebar:
  order: 3
---

Gin [validator](https://github.com/go-playground/validator) দিয়ে রিকোয়েস্ট ভ্যালিডেট করে। এর `validateFn` নিয়মটি এমন নাম ধরে মেথড কল করে, যা কেবল রানটাইমে জানা যায়। তাই Go লিংকারকে আপনার বাইনারিতে প্রতিটি এক্সপোর্ট করা মেথড রেখে দিতে হয়, এমনকি যেগুলো কোথাও ব্যবহৃত হয় না সেগুলোও।

আপনি এই নিয়ম ব্যবহার না করলে `validator_novalidatefn` বিল্ড ট্যাগ (v1.13+) দিয়ে এটি বাদ দিতে পারেন এবং ছোট বাইনারি পেতে পারেন।

## validateFn ছাড়া বিল্ড করা

`go build`-এ `validator_novalidatefn` ট্যাগ দিন:

```sh
go build -tags=validator_novalidatefn .
```

আকার আরও কমাতে এর সঙ্গে `nomsgpack` ব্যবহার করতে পারেন:

```sh
go build -tags=validator_novalidatefn,nomsgpack .
```

Gin ডকুমেন্টেশন অনুযায়ী, `ShouldBindJSON` কল করে এমন একটি ছোট অ্যাপের আকার প্রথম কমান্ডে এক-চতুর্থাংশের বেশি কমে, আর দুটি ট্যাগ একসঙ্গে দিলে তা মূল আকারের অর্ধেকেরও কম হয়। আপনার অ্যাপ্লিকেশনে কতটা সাশ্রয় হবে তা এর অন্যান্য ডিপেন্ডেন্সির ওপর নির্ভর করে।

## কী কী বদলায়

অন্য সব ভ্যালিডেশন নিয়ম আগের মতোই কাজ করে। শুধু `validateFn` নিয়মটি প্রভাবিত হয়। নিচের কোডটি সাধারণ বিল্ডে কাজ করে, কিন্তু `validator_novalidatefn` দিয়ে বিল্ড করলে ভ্যালিডেশনের সময় প্যানিক ঘটায়:

```go
package main

import (
  "errors"
  "net/http"

  "github.com/gin-gonic/gin"
)

type Status string

func (s Status) Validate() error {
  if s != "open" && s != "closed" {
    return errors.New("unknown status")
  }
  return nil
}

type Ticket struct {
  // Calls Status.Validate
  Status Status `json:"status" binding:"validateFn"`
}

func main() {
  router := gin.Default()

  router.POST("/tickets", func(c *gin.Context) {
    var ticket Ticket
    if err := c.ShouldBindJSON(&ticket); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    c.JSON(http.StatusOK, gin.H{"status": ticket.Status})
  })

  router.Run(":8080")
}
```

:::caution
আপনার কোডে `validateFn` ব্যবহৃত হলেও বিল্ড সফল হয়। নিয়মটি চলার সময়ই কেবল প্যানিক ঘটে এবং Gin-এর Recovery মিডলওয়্যার সেটিকে `500` রেসপন্সে রূপান্তর করে। এই ট্যাগ ব্যবহারের আগে আপনার কোড ও ডিপেন্ডেন্সিগুলোতে `validateFn` খুঁজে দেখুন।
:::

## ফলাফল যাচাই করা

```sh
# Standard build
go build -o gin-app .
ls -lh gin-app

# Build without validateFn
go build -tags=validator_novalidatefn -o gin-app-novalidatefn .
ls -lh gin-app-novalidatefn
```

আরও প্রেক্ষাপট জানতে [validator-এর পুল রিকোয়েস্টটি](https://github.com/go-playground/validator/pull/1542) দেখুন।

## আরও দেখুন

- [MsgPack ছাড়া বিল্ড করা](/bn/docs/build-tags/nomsgpack/)
- [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/)
