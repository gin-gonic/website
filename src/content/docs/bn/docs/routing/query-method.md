---
title: "QUERY মেথড ব্যবহার করা"
sidebar:
  order: 11
---

`QUERY` হলো [RFC 10008](https://www.rfc-editor.org/info/rfc10008/)-এ সংজ্ঞায়িত নিরাপদ ও আইডেমপোটেন্ট HTTP মেথড। `GET`-এর বিপরীতে এটি রিকোয়েস্ট বডিতে কোয়েরি বহন করে। Gin `router.QUERY` (v1.13+) দিয়ে এটি সাপোর্ট করে।

কোয়েরি যখন URL-এর জন্য বেশি বড় বা বেশি জটিল কাঠামোর হয়, অথচ রিকোয়েস্টটি শুধু ডেটা পড়ে এবং `POST` ব্যবহার করলে বিভ্রান্তি হবে, তখন এটি ব্যবহার করুন। `ShouldBind` `Content-Type` হেডার দেখে বাইন্ডিং বেছে নেয়, তাই একই হ্যান্ডলার JSON ও URL-encoded দুই ধরনের বডিই গ্রহণ করে।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

type SearchQuery struct {
  Term  string `json:"term" form:"term" binding:"required"`
  Limit int    `json:"limit" form:"limit"`
}

func main() {
  router := gin.Default()

  router.QUERY("/search", func(c *gin.Context) {
    var query SearchQuery
    // Uses the json or form tags, depending on Content-Type
    if err := c.ShouldBind(&query); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }

    c.JSON(http.StatusOK, gin.H{"term": query.Term, "limit": query.Limit})
  })

  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# JSON body
curl -X QUERY http://localhost:8080/search \
  -H "Content-Type: application/json" \
  -d '{"term":"gin","limit":10}'
# Output: {"limit":10,"term":"gin"}

# URL-encoded body
curl -X QUERY http://localhost:8080/search \
  -d "term=gin&limit=10"
# Output: {"limit":10,"term":"gin"}
```

## `gin.MethodQuery` কনস্ট্যান্ট

স্ট্যান্ডার্ড লাইব্রেরিতে এখনো এই মেথডের জন্য কোনো কনস্ট্যান্ট নেই, তাই Gin `gin.MethodQuery` দেয়। যেখানেই মেথডের নাম দিতে হয়, সেখানে এটি ব্যবহার করুন, যেমন টেস্টে রিকোয়েস্ট তৈরি করার সময়:

```go
body := strings.NewReader(`{"term":"gin"}`)
req := httptest.NewRequest(gin.MethodQuery, "/search", body)
req.Header.Set("Content-Type", "application/json")
```

## `Any`-তে QUERY অন্তর্ভুক্ত

`router.Any` স্ট্যান্ডার্ড HTTP মেথডগুলোর সঙ্গে `QUERY`-ও রেজিস্টার করে। `QUERY` নিরাপদ ও আইডেমপোটেন্ট, তাই `Any` দিয়ে রেজিস্টার করা হ্যান্ডলারের `QUERY` রিকোয়েস্ট প্রসেস করার সময় কোনো স্টেট পরিবর্তন করা উচিত নয়।

:::caution
একই পাথে `router.Any` ও `router.QUERY` দুটিই রেজিস্টার করলে চালু হওয়ার সময় প্যানিক হয়, কারণ `QUERY` রাউটটি আগে থেকেই আছে। `Any` ব্যবহার করে এমন পাথে `QUERY` যোগ করতে চাইলে এর বদলে প্রয়োজনীয় মেথডগুলো একে একে রেজিস্টার করুন।
:::

## ইন্টারফেসের মাধ্যমে QUERY ব্যবহার করা

`*gin.Engine` ও `*gin.RouterGroup`-এ `QUERY` মেথড আছে, কিন্তু `gin.IRoutes` ইন্টারফেসে এটি নেই। আপনার কাছে শুধু একটি `gin.IRoutes` মান থাকলে আগে সেটিকে `gin.IQueryRoutes`-এ টাইপ অ্যাসার্ট করুন:

```go
func register(routes gin.IRoutes) {
  if q, ok := routes.(gin.IQueryRoutes); ok {
    q.QUERY("/search", searching)
  }
}
```

## আরও দেখুন

- [HTTP মেথড ব্যবহার করা](/bn/docs/routing/http-method/)
- [কোয়েরি স্ট্রিং বা POST ডেটা বাইন্ড করা](/bn/docs/binding/bind-query-or-post/)
- [নিরাপত্তার সর্বোত্তম চর্চা](/bn/docs/middleware/security-guide/)
