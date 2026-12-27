---
title: "কোয়েরি স্ট্রিং বা POST ডেটা বাইন্ড করা"
sidebar:
  order: 4
---

`ShouldBind` HTTP মেথড ও `Content-Type` হেডার দেখে স্বয়ংক্রিয়ভাবে বাইন্ডিং ইঞ্জিন বেছে নেয়:

- **GET** রিকোয়েস্টে এটি কোয়েরি স্ট্রিং বাইন্ডিং (`form` ট্যাগ) ব্যবহার করে।
- **POST/PUT** রিকোয়েস্টে এটি `Content-Type` যাচাই করে। `application/json` হলে JSON বাইন্ডিং, `application/xml` হলে XML, আর `application/x-www-form-urlencoded` বা `multipart/form-data` হলে ফর্ম বাইন্ডিং ব্যবহার করে।

অর্থাৎ ডেটার উৎস নিজে থেকে বেছে না দিয়েও একটি হ্যান্ডলার কোয়েরি স্ট্রিং ও রিকোয়েস্ট বডি দুটো থেকেই ডেটা নিতে পারে।

```go
package main

import (
  "log"
  "net/http"
  "time"

  "github.com/gin-gonic/gin"
)

type Person struct {
  Name     string    `form:"name"`
  Address  string    `form:"address"`
  Birthday time.Time `form:"birthday" time_format:"2006-01-02" time_utc:"1"`
}

func main() {
  route := gin.Default()
  route.GET("/testing", startPage)
  route.POST("/testing", startPage)
  route.Run(":8085")
}

func startPage(c *gin.Context) {
  var person Person
  if err := c.ShouldBind(&person); err != nil {
    c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
    return
  }

  log.Printf("Name: %s, Address: %s, Birthday: %s\n", person.Name, person.Address, person.Birthday)
  c.JSON(http.StatusOK, gin.H{
    "name":     person.Name,
    "address":  person.Address,
    "birthday": person.Birthday,
  })
}
```

## পরীক্ষা করুন

```sh
# GET with query string parameters
curl "http://localhost:8085/testing?name=appleboy&address=xyz&birthday=1992-03-15"
# Output: {"address":"xyz","birthday":"1992-03-15T00:00:00Z","name":"appleboy"}

# POST with form data
curl -X POST http://localhost:8085/testing \
  -d "name=appleboy&address=xyz&birthday=1992-03-15"
# Output: {"address":"xyz","birthday":"1992-03-15T00:00:00Z","name":"appleboy"}

# POST with JSON body
curl -X POST http://localhost:8085/testing \
  -H "Content-Type: application/json" \
  -d '{"name":"appleboy","address":"xyz","birthday":"1992-03-15T00:00:00Z"}'
# Output: {"address":"xyz","birthday":"1992-03-15T00:00:00Z","name":"appleboy"}
```

:::note
`time_format` ট্যাগ Go-এর [রেফারেন্স টাইম লেআউট](https://pkg.go.dev/time#pkg-constants) ব্যবহার করে। `2006-01-02` ফরম্যাটের অর্থ "বছর-মাস-দিন"। `time_utc:"1"` ট্যাগ নিশ্চিত করে যে পার্স করা সময় UTC-তে থাকবে।

`time_format` ও `time_utc` শুধু কোয়েরি স্ট্রিং ও ফর্ম বাইন্ডিংয়ে প্রযোজ্য। JSON বডিতে `time.Time` ফিল্ডকে অবশ্যই RFC 3339 ফরম্যাটে দিতে হবে, যেমন `1992-03-15T00:00:00Z`। `"1992-03-15"` পাঠালে `400` এরর ফেরত আসে।

JSON বাইন্ডিং `form` ট্যাগ উপেক্ষা করে। উদাহরণটি কাজ করে, কারণ Go বড় হাতের ও ছোট হাতের অক্ষরের পার্থক্য না ধরে JSON কী-কে ফিল্ডের নামের সঙ্গে মেলায়। তবে `role_id`-এর মতো কী `RoleId` নামের ফিল্ডের সঙ্গে মেলে না। ফর্ম ও JSON দুই ধরনের ডেটা নিতে চাইলে দুটো ট্যাগই দিন: `form:"role_id" json:"role_id"`।
:::

## আরও দেখুন

- [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/)
- [শুধু কোয়েরি স্ট্রিং বাইন্ড করা](/bn/docs/binding/only-bind-query-string/)
- [হেডার বাইন্ড করা](/bn/docs/binding/bind-header/)
