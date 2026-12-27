---
title: "কাস্টম স্ট্রাক্ট ট্যাগ দিয়ে form-data বাইন্ড করা"
sidebar:
  order: 14
---

ডিফল্টভাবে Gin ফর্ম ডেটা বাইন্ড করতে `form` স্ট্রাক্ট ট্যাগ ব্যবহার করে। ভিন্ন ট্যাগ ব্যবহার করে এমন কোনো স্ট্রাক্ট বাইন্ড করতে হলে — যেমন, বাইরের কোনো টাইপ, যা আপনি পরিবর্তন করতে পারবেন না — আপনি একটি কাস্টম বাইন্ডিং তৈরি করতে পারেন, যা আপনার নিজের ট্যাগ থেকে পড়ে।

যেসব থার্ড-পার্টি লাইব্রেরির স্ট্রাক্টে `form`-এর বদলে `url`, `query` বা অন্য কোনো কাস্টম নামের ট্যাগ থাকে, সেগুলোর সঙ্গে কাজ করার সময় এটি উপযোগী।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
  "github.com/gin-gonic/gin/binding"
)

const (
  customerTag   = "url"
  defaultMemory = 32 << 20
)

type customerBinding struct{}

func (customerBinding) Name() string {
  return "form"
}

func (customerBinding) Bind(req *http.Request, obj any) error {
  if err := req.ParseForm(); err != nil {
    return err
  }
  if err := req.ParseMultipartForm(defaultMemory); err != nil {
    if err != http.ErrNotMultipart {
      return err
    }
  }
  if err := binding.MapFormWithTag(obj, req.Form, customerTag); err != nil {
    return err
  }
  return validate(obj)
}

func validate(obj any) error {
  if binding.Validator == nil {
    return nil
  }
  return binding.Validator.ValidateStruct(obj)
}

// FormA is an external type that we can't modify its tag
type FormA struct {
  FieldA string `url:"field_a"`
}

func main() {
  router := gin.Default()

  router.GET("/list", func(c *gin.Context) {
    var urlBinding = customerBinding{}
    var opt FormA
    if err := c.MustBindWith(&opt, urlBinding); err != nil {
      return
    }
    c.JSON(http.StatusOK, gin.H{"field_a": opt.FieldA})
  })

  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# The custom binding reads from the "url" struct tag instead of "form"
curl "http://localhost:8080/list?field_a=hello"
# Output: {"field_a":"hello"}

# Missing parameter -- empty string
curl "http://localhost:8080/list"
# Output: {"field_a":""}
```

:::note
কাস্টম বাইন্ডিংটি `binding.Binding` ইন্টারফেস ইমপ্লিমেন্ট করে। এই ইন্টারফেসের জন্য একটি `Name() string` মেথড ও একটি `Bind(*http.Request, any) error` মেথড প্রয়োজন। আপনার কাস্টম ট্যাগ অনুযায়ী ফর্মের মানগুলো স্ট্রাক্টের ফিল্ডে ম্যাপ করার আসল কাজটি করে `binding.MapFormWithTag` হেল্পার।
:::

## আরও দেখুন

- [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/)
- [কাস্টম স্ট্রাক্টে form-data রিকোয়েস্ট বাইন্ড করা](/bn/docs/binding/bind-form-data-request-with-custom-struct/)
