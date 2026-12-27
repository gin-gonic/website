---
title: "শুধু কোয়েরি স্ট্রিং বাইন্ড করা"
sidebar:
  order: 3
---

`ShouldBindQuery` শুধু URL-এর কোয়েরি স্ট্রিং প্যারামিটার স্ট্রাক্টে বাইন্ড করে, রিকোয়েস্ট বডি পুরোপুরি উপেক্ষা করে। POST বডির ডেটা যেন ভুলবশত কোয়েরি প্যারামিটারের মান বদলে না দেয়, তা নিশ্চিত করতে এটি কাজে লাগে। যেমন, যেসব এন্ডপয়েন্ট কোয়েরি ফিল্টার ও JSON বডি দুটোই নেয়।

অন্যদিকে, GET রিকোয়েস্টে `ShouldBind`-ও কোয়েরি বাইন্ডিং ব্যবহার করে, কিন্তু POST রিকোয়েস্টে এটি আগে বডি যাচাই করে। HTTP মেথড যা-ই হোক, শুধু কোয়েরি বাইন্ডিং চাইলে `ShouldBindQuery` ব্যবহার করুন।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

type Person struct {
  Name    string `form:"name"`
  Address string `form:"address"`
}

func main() {
  route := gin.Default()
  route.Any("/testing", startPage)
  route.Run(":8085")
}

func startPage(c *gin.Context) {
  var person Person
  if err := c.ShouldBindQuery(&person); err != nil {
    c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
    return
  }

  c.JSON(http.StatusOK, gin.H{
    "name":    person.Name,
    "address": person.Address,
  })
}
```

## পরীক্ষা করুন

```sh
# GET with query parameters
curl "http://localhost:8085/testing?name=appleboy&address=xyz"
# Output: {"address":"xyz","name":"appleboy"}

# POST with query parameters -- body is ignored, only query is bound
curl -X POST "http://localhost:8085/testing?name=appleboy&address=xyz" \
  -d "name=ignored&address=ignored"
# Output: {"address":"xyz","name":"appleboy"}
```

## আরও দেখুন

- [কোয়েরি স্ট্রিং বা POST ডেটা বাইন্ড করা](/bn/docs/binding/bind-query-or-post/)
- [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/)
