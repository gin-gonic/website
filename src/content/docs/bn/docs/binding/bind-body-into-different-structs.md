---
title: "রিকোয়েস্ট বডি বিভিন্ন স্ট্রাক্টে বাইন্ড করার চেষ্টা"
sidebar:
  order: 13
---

`c.ShouldBind`-এর মতো সাধারণ বাইন্ডিং মেথডগুলো `c.Request.Body` পড়ে শেষ করে ফেলে। এটি একটি `io.ReadCloser`, তাই একবার পড়া হলে আর পড়া যায় না। অর্থাৎ ভিন্ন ভিন্ন স্ট্রাক্ট দিয়ে চেষ্টা করার জন্য একই রিকোয়েস্টে `c.ShouldBind` একাধিকবার কল করা যায় না।

এর সমাধান হলো `c.ShouldBindBodyWith` ব্যবহার করা। এটি বডি একবার পড়ে কনটেক্সটে জমা রাখে, ফলে পরের বাইন্ডিংগুলো ক্যাশ করা বডি আবার ব্যবহার করতে পারে।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
  "github.com/gin-gonic/gin/binding"
)

type formA struct {
  Foo string `json:"foo" xml:"foo" binding:"required"`
}

type formB struct {
  Bar string `json:"bar" xml:"bar" binding:"required"`
}

func main() {
  router := gin.Default()

  router.POST("/bind", func(c *gin.Context) {
    objA := formA{}
    objB := formB{}
    // This reads c.Request.Body and stores the result into the context.
    if errA := c.ShouldBindBodyWith(&objA, binding.JSON); errA == nil {
      c.JSON(http.StatusOK, gin.H{"message": "matched formA", "foo": objA.Foo})
      return
    }
    // At this time, it reuses body stored in the context.
    if errB := c.ShouldBindBodyWith(&objB, binding.JSON); errB == nil {
      c.JSON(http.StatusOK, gin.H{"message": "matched formB", "bar": objB.Bar})
      return
    }

    c.JSON(http.StatusBadRequest, gin.H{"error": "request body did not match any known format"})
  })

  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# Body matches formA
curl -X POST http://localhost:8080/bind \
  -H "Content-Type: application/json" \
  -d '{"foo":"hello"}'
# Output: {"foo":"hello","message":"matched formA"}

# Body matches formB
curl -X POST http://localhost:8080/bind \
  -H "Content-Type: application/json" \
  -d '{"bar":"world"}'
# Output: {"bar":"world","message":"matched formB"}
```

:::note
`c.ShouldBindBodyWith` বাইন্ড করার আগে বডি কনটেক্সটে জমা রাখে। এতে পারফরম্যান্সে সামান্য প্রভাব পড়ে, তাই বডি একাধিকবার বাইন্ড করার দরকার হলেই কেবল এটি ব্যবহার করুন। যেসব ফরম্যাট বডি পড়ে না, যেমন `Query`, `Form`, `FormPost`, `FormMultipart`, সেগুলোর ক্ষেত্রে `c.ShouldBind()` একাধিকবার কল করলেও সমস্যা নেই।
:::

## বাইন্ডিংয়ের পর আবার বডি পড়া

`c.ShouldBindBodyWith` `c.Request.Body` শেষ পর্যন্ত পড়ে এবং তা আগের অবস্থায় ফিরিয়ে দেয় না। পরের কোনো কোড সরাসরি বডি পড়লে, যেমন রিকোয়েস্টটি অন্য সার্ভিসে ফরোয়ার্ড করতে গেলে, খালি বডি পাবে। তাই আগে `gin.BodyBytesKey` কী-তে Gin যে কপি জমা রাখে, তা থেকে বডি পুনরুদ্ধার করুন:

```go
// import "bytes" and "io"
if cached, ok := c.Get(gin.BodyBytesKey); ok {
  if body, ok := cached.([]byte); ok {
    c.Request.Body = io.NopCloser(bytes.NewReader(body))
  }
}
```

## আরও দেখুন

- [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/)
- [কোয়েরি স্ট্রিং বা POST ডেটা বাইন্ড করা](/bn/docs/binding/bind-query-or-post/)
