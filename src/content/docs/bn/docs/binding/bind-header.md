---
title: "হেডার বাইন্ড করা"
sidebar:
  order: 9
---

`ShouldBindHeader` স্ট্রাক্ট ট্যাগ `header` ব্যবহার করে HTTP রিকোয়েস্ট হেডার সরাসরি একটি স্ট্রাক্টে বাইন্ড করে। আগত রিকোয়েস্ট থেকে API-এর রেট লিমিট, অথেনটিকেশন টোকেন বা কাস্টম ডোমেইন হেডারের মতো মেটাডেটা বের করতে এটি কাজে লাগে।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

type testHeader struct {
  Rate   int    `header:"Rate"`
  Domain string `header:"Domain"`
}

func main() {
  r := gin.Default()

  r.GET("/", func(c *gin.Context) {
    h := testHeader{}

    if err := c.ShouldBindHeader(&h); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }

    c.JSON(http.StatusOK, gin.H{"Rate": h.Rate, "Domain": h.Domain})
  })

  r.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# Pass custom headers
curl -H "Rate:300" -H "Domain:music" http://localhost:8080/
# Output: {"Domain":"music","Rate":300}

# Missing headers -- zero values are used
curl http://localhost:8080/
# Output: {"Domain":"","Rate":0}
```

:::note
HTTP স্পেসিফিকেশন অনুযায়ী হেডারের নামে বড় ও ছোট হাতের অক্ষরের পার্থক্য ধরা হয় না। `header` স্ট্রাক্ট ট্যাগের মানও এই পার্থক্য উপেক্ষা করে মেলানো হয়, তাই `header:"Rate"` দিলে `Rate`, `rate` বা `RATE` যেভাবেই হেডার পাঠানো হোক, তা মিলবে।
:::

:::tip
আবশ্যক হেডার না থাকলে রিকোয়েস্ট প্রত্যাখ্যান করতে `header` ট্যাগের সঙ্গে `binding:"required"` ব্যবহার করতে পারেন:

```go
type authHeader struct {
  Token string `header:"Authorization" binding:"required"`
}
```

:::

## আরও দেখুন

- [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/)
- [কোয়েরি স্ট্রিং বা POST ডেটা বাইন্ড করা](/bn/docs/binding/bind-query-or-post/)
