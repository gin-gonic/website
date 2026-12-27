---
title: "এরর হ্যান্ডলিং মিডলওয়্যার"
sidebar:
  order: 5
---

একটি সাধারণ RESTful অ্যাপ্লিকেশনে যেকোনো রাউটেই ত্রুটি ঘটতে পারে — ভুল ইনপুট, ডেটাবেসের ব্যর্থতা, অননুমোদিত অ্যাক্সেস বা অভ্যন্তরীণ বাগ। প্রতিটি হ্যান্ডলারে আলাদাভাবে ত্রুটি সামলালে একই কোড বারবার লিখতে হয় এবং রেসপন্সে সামঞ্জস্য থাকে না।

একটি কেন্দ্রীয় এরর হ্যান্ডলিং মিডলওয়্যার এই সমস্যার সমাধান করে। এটি প্রতিটি রিকোয়েস্টের পরে চলে এবং `c.Error(err)` দিয়ে Gin কনটেক্সটে কোনো ত্রুটি যোগ করা হয়েছে কি না তা পরীক্ষা করে। ত্রুটি পাওয়া গেলে এটি সঠিক স্ট্যাটাস কোডসহ একটি সুগঠিত JSON রেসপন্স পাঠায়।

```go
package main

import (
  "errors"
  "net/http"

  "github.com/gin-gonic/gin"
)

// ErrorHandler captures errors and returns a consistent JSON error response
func ErrorHandler() gin.HandlerFunc {
  return func(c *gin.Context) {
    c.Next() // Process the request first

    // Check if any errors were added to the context
    if len(c.Errors) > 0 {
      err := c.Errors.Last().Err

      c.JSON(http.StatusInternalServerError, gin.H{
        "success": false,
        "message": err.Error(),
      })
    }
  }
}

func main() {
  r := gin.Default()

  // Attach the error-handling middleware
  r.Use(ErrorHandler())

  r.GET("/ok", func(c *gin.Context) {
    c.JSON(http.StatusOK, gin.H{
      "success": true,
      "message": "Everything is fine!",
    })
  })

  r.GET("/error", func(c *gin.Context) {
    c.Error(errors.New("something went wrong"))
  })

  r.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# Successful request
curl http://localhost:8080/ok
# Output: {"message":"Everything is fine!","success":true}

# Error request -- middleware catches the error
curl http://localhost:8080/error
# Output: {"message":"something went wrong","success":false}
```

:::tip
এই প্যাটার্নটি বাড়িয়ে আপনি নির্দিষ্ট ধরনের ত্রুটিকে ভিন্ন ভিন্ন HTTP স্ট্যাটাস কোডের সঙ্গে মেলাতে পারেন, অথবা রেসপন্স দেওয়ার আগে ত্রুটিগুলো কোনো বাহ্যিক সার্ভিসে লগ করতে পারেন।
:::

## আরও দেখুন

- [কাস্টম মিডলওয়্যার](/bn/docs/middleware/custom-middleware/)
- [মিডলওয়্যার ব্যবহার](/bn/docs/middleware/using-middleware/)
