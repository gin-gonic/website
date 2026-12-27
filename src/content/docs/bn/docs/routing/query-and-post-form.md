---
title: "কোয়েরি ও পোস্ট ফর্ম"
sidebar:
  order: 5
---

`POST` রিকোয়েস্ট সামলানোর সময় প্রায়ই URL কোয়েরি স্ট্রিং ও রিকোয়েস্ট বডি দুই জায়গা থেকেই মান পড়তে হয়। Gin এই দুটি উৎস আলাদা রাখে, তাই আপনি প্রতিটি স্বাধীনভাবে অ্যাক্সেস করতে পারেন:

- `c.Query("key")` / `c.DefaultQuery("key", "default")` — URL কোয়েরি স্ট্রিং থেকে পড়ে।
- `c.PostForm("key")` / `c.DefaultPostForm("key", "default")` — `application/x-www-form-urlencoded` বা `multipart/form-data` রিকোয়েস্ট বডি থেকে পড়ে।

REST API-তে এটি প্রায়ই দেখা যায়, যেখানে রাউট রিসোর্সটি চিহ্নিত করে (`id`-এর মতো কোয়েরি প্যারামিটার দিয়ে) আর বডি মূল ডেটা বহন করে (যেমন `name` ও `message`)।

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
    id := c.Query("id")
    page := c.DefaultQuery("page", "0")
    name := c.PostForm("name")
    message := c.PostForm("message")

    fmt.Printf("id: %s; page: %s; name: %s; message: %s\n", id, page, name, message)
    c.String(http.StatusOK, "id: %s; page: %s; name: %s; message: %s", id, page, name, message)
  })

  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# Query params in URL, form data in body
curl -X POST "http://localhost:8080/post?id=1234&page=1" \
  -d "name=manu&message=this_is_great"
# Output: id: 1234; page: 1; name: manu; message: this_is_great

# Missing page -- falls back to default value "0"
curl -X POST "http://localhost:8080/post?id=1234" \
  -d "name=manu&message=hello"
# Output: id: 1234; page: 0; name: manu; message: hello
```

:::note
`c.Query` শুধু URL কোয়েরি স্ট্রিং থেকে পড়ে, আর `c.PostForm` শুধু রিকোয়েস্ট বডি থেকে পড়ে। একটি কখনো অন্যটির উৎস থেকে পড়ে না। আপনি যদি চান Gin স্বয়ংক্রিয়ভাবে দুটি উৎসই দেখুক, তাহলে এর বদলে একটি স্ট্রাক্টসহ `c.ShouldBind` ব্যবহার করুন।
:::

## আরও দেখুন

- [কোয়েরি স্ট্রিং প্যারামিটার](/bn/docs/routing/querystring-param/)
- [কোয়েরি স্ট্রিং বা পোস্ট ফর্ম প্যারামিটার হিসেবে ম্যাপ](/bn/docs/routing/map-as-querystring-or-postform/)
- [Multipart/urlencoded ফর্ম](/bn/docs/routing/multipart-urlencoded-form/)
