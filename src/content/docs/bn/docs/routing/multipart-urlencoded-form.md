---
title: "Multipart/Urlencoded ফর্ম"
sidebar:
  order: 4
---

জমা দেওয়া ফর্ম থেকে মান পড়তে `c.PostForm()` ও `c.DefaultPostForm()` ব্যবহার করুন। এই মেথডগুলো `application/x-www-form-urlencoded` ও `multipart/form-data` দুই কনটেন্ট টাইপেই কাজ করে -- ব্রাউজার এই দুটি প্রমিত উপায়েই ফর্ম ডেটা জমা দেয়।

- `c.PostForm("field")` মানটি ফেরত দেয়, আর ফিল্ডটি না থাকলে খালি স্ট্রিং ফেরত দেয়।
- `c.DefaultPostForm("field", "fallback")` মানটি ফেরত দেয়, আর ফিল্ডটি না থাকলে উল্লেখ করা ডিফল্ট মান ফেরত দেয়।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.POST("/form_post", func(c *gin.Context) {
    message := c.PostForm("message")
    nick := c.DefaultPostForm("nick", "anonymous")

    c.JSON(http.StatusOK, gin.H{
      "status":  "posted",
      "message": message,
      "nick":    nick,
    })
  })
  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# URL-encoded form
curl -X POST http://localhost:8080/form_post \
  -d "message=hello&nick=world"
# Output: {"message":"hello","nick":"world","status":"posted"}

# Multipart form
curl -X POST http://localhost:8080/form_post \
  -F "message=hello" -F "nick=world"
# Output: {"message":"hello","nick":"world","status":"posted"}

# Missing nick -- falls back to default "anonymous"
curl -X POST http://localhost:8080/form_post \
  -d "message=hello"
# Output: {"message":"hello","nick":"anonymous","status":"posted"}
```

## আরও দেখুন

- [ফাইল আপলোড](/bn/docs/routing/upload-file/)
- [কোয়েরি ও পোস্ট ফর্ম](/bn/docs/routing/query-and-post-form/)
