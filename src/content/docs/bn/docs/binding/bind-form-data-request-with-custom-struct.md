---
title: "কাস্টম স্ট্রাক্টে form-data রিকোয়েস্ট বাইন্ড করা"
sidebar:
  order: 12
---

Gin স্বয়ংক্রিয়ভাবে নেস্টেড স্ট্রাক্টে ফর্ম ডেটা বাইন্ড করতে পারে। আপনার ডেটা মডেল যদি ছোট ছোট স্ট্রাক্ট দিয়ে গঠিত হয় — এমবেডেড ফিল্ড, পয়েন্টার ফিল্ড বা বেনামি ইনলাইন স্ট্রাক্ট, যেভাবেই হোক — Gin স্ট্রাক্টের পুরো স্তরবিন্যাস ধরে এগোয় এবং প্রতিটি `form` ট্যাগকে সংশ্লিষ্ট কোয়েরি প্যারামিটার বা ফর্ম ফিল্ডের সঙ্গে মিলিয়ে দেয়।

অনেক ফিল্ডসহ একটি মাত্র সমতল স্ট্রাক্ট না বানিয়ে জটিল ফর্মকে পুনর্ব্যবহারযোগ্য উপ-কাঠামোয় সাজাতে এটি কাজে লাগে।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

type StructA struct {
  FieldA string `form:"field_a"`
}

type StructB struct {
  NestedStruct StructA
  FieldB       string `form:"field_b"`
}

type StructC struct {
  NestedStructPointer *StructA
  FieldC              string `form:"field_c"`
}

type StructD struct {
  NestedAnonyStruct struct {
    FieldX string `form:"field_x"`
  }
  FieldD string `form:"field_d"`
}

func main() {
  router := gin.Default()

  router.GET("/getb", func(c *gin.Context) {
    var b StructB
    c.Bind(&b)
    c.JSON(http.StatusOK, gin.H{
      "a": b.NestedStruct,
      "b": b.FieldB,
    })
  })

  router.GET("/getc", func(c *gin.Context) {
    var b StructC
    c.Bind(&b)
    c.JSON(http.StatusOK, gin.H{
      "a": b.NestedStructPointer,
      "c": b.FieldC,
    })
  })

  router.GET("/getd", func(c *gin.Context) {
    var b StructD
    c.Bind(&b)
    c.JSON(http.StatusOK, gin.H{
      "x": b.NestedAnonyStruct,
      "d": b.FieldD,
    })
  })

  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# Nested struct -- fields from StructA are bound alongside StructB's own fields
curl "http://localhost:8080/getb?field_a=hello&field_b=world"
# Output: {"a":{"FieldA":"hello"},"b":"world"}

# Nested struct pointer -- works the same way, Gin allocates the pointer automatically
curl "http://localhost:8080/getc?field_a=hello&field_c=world"
# Output: {"a":{"FieldA":"hello"},"c":"world"}

# Anonymous inline struct -- fields are bound by their form tags as usual
curl "http://localhost:8080/getd?field_x=hello&field_d=world"
# Output: {"d":"world","x":{"FieldX":"hello"}}
```

:::note
নেস্টেড স্ট্রাক্ট, নেস্টেড স্ট্রাক্ট পয়েন্টার এবং বেনামি ইনলাইন স্ট্রাক্ট — তিনটি ধরনই একই সমতল কোয়েরি প্যারামিটার দিয়ে বাইন্ড হয়। প্যারামিটারের নামে কোনো প্রিফিক্স বা নেস্টিংয়ের বিশেষ রীতি Gin-এর দরকার হয় না।
:::

## আরও দেখুন

- [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/)
- [কাস্টম স্ট্রাক্ট ট্যাগ দিয়ে form-data বাইন্ড করা](/bn/docs/binding/bind-form-data-custom-struct-tag/)
