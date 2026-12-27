---
title: "কোয়েরি স্ট্রিং বা পোস্ট ফর্ম প্যারামিটার হিসেবে ম্যাপ"
sidebar:
  order: 6
---

কখনও কখনও এমন কী-ভ্যালু জোড়া গ্রহণ করতে হয় যার কী-গুলো আগে থেকে জানা থাকে না — যেমন, ডায়নামিক ফিল্টার বা ব্যবহারকারীর নির্ধারিত মেটাডেটা। ব্র্যাকেট নোটেশনের প্যারামিটার (যেমন `ids[a]=1234`) পার্স করে `map[string]string`-এ রূপান্তর করতে Gin-এ `c.QueryMap` ও `c.PostFormMap` রয়েছে।

- `c.QueryMap("key")` — URL কোয়েরি স্ট্রিং থেকে `key[subkey]=value` জোড়া পার্স করে।
- `c.PostFormMap("key")` — রিকোয়েস্ট বডি থেকে `key[subkey]=value` জোড়া পার্স করে।

```go
package main

import (
  "fmt"
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.POST("/post", func(c *gin.Context) {
    ids := c.QueryMap("ids")
    names := c.PostFormMap("names")

    fmt.Printf("ids: %v; names: %v\n", ids, names)
    c.JSON(http.StatusOK, gin.H{
      "ids":   ids,
      "names": names,
    })
  })

  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
curl --globoff -X POST "http://localhost:8080/post?ids[a]=1234&ids[b]=hello" \
  -d "names[first]=thinkerou&names[second]=tianou"
# Output: {"ids":{"a":"1234","b":"hello"},"names":{"first":"thinkerou","second":"tianou"}}
```

:::note
`ids[a]=1234`-এর মতো ব্র্যাকেট নোটেশন একটি প্রচলিত রীতি। Gin ব্র্যাকেটের ভেতরের অংশকে ম্যাপের কী হিসেবে পার্স করে। শুধু এক স্তরের ব্র্যাকেট সাপোর্ট করে — `ids[a][b]=value`-এর মতো নেস্টেড ব্র্যাকেট নেস্টেড ম্যাপ হিসেবে পার্স হয় না।
:::

## আরও দেখুন

- [কোয়েরি স্ট্রিং প্যারামিটার](/bn/docs/routing/querystring-param/)
- [কোয়েরি ও পোস্ট ফর্ম](/bn/docs/routing/query-and-post-form/)
