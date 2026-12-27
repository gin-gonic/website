---
title: "কাস্টম রিকভারি আচরণ"
sidebar:
  order: 4
---

Gin-এর বিল্ট-ইন `gin.Recovery()` মিডলওয়্যার রিকোয়েস্ট প্রক্রিয়া করার সময় ঘটা যেকোনো প্যানিক ধরে ফেলে, একটি `500` রেসপন্স লেখে এবং সার্ভার চালু রাখে। রিকভারির সময় কী ঘটবে তা নিজে নিয়ন্ত্রণ করতে চাইলে -- যেমন ব্যবহারকারীকে প্যানিকের কথা জানানো, ডেটাবেসে সংরক্ষণ করা বা কোনো এরর-ট্র্যাকিং সেবায় পাঠানো -- এর বদলে `gin.CustomRecovery()` ব্যবহার করুন।

`gin.CustomRecovery()` একটি হ্যান্ডলার নেয়, যার সিগনেচার `func(c *gin.Context, recovered any)`। `panic()`-এ যা পাঠানো হয়েছিল, `recovered`-এর মান সেটিই। হ্যান্ডলারের ভেতরে আপনি ঠিক করবেন কী রেসপন্স দেবেন, তারপর `c.AbortWithStatus()` (বা অন্য কোনো abort মেথড) কল করবেন, যাতে বাকি হ্যান্ডলারগুলো আর না চলে।

```go
package main

import (
  "fmt"
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  // Creates a router without any middleware by default
  r := gin.New()

  // Global middleware
  // Logger middleware will write the logs to gin.DefaultWriter even if you set with GIN_MODE=release.
  // By default gin.DefaultWriter = os.Stdout
  r.Use(gin.Logger())

  // Recovery middleware recovers from panics in the request's goroutine and writes a 500 if there was one.
  r.Use(gin.CustomRecovery(func(c *gin.Context, recovered any) {
    if err, ok := recovered.(string); ok {
      c.String(http.StatusInternalServerError, fmt.Sprintf("error: %s", err))
    }
    c.AbortWithStatus(http.StatusInternalServerError)
  }))

  r.GET("/panic", func(c *gin.Context) {
    // panic with a string -- the custom middleware could save this to a database or report it to the user
    panic("foo")
  })

  r.GET("/", func(c *gin.Context) {
    c.String(http.StatusOK, "ohai")
  })

  // Listen and serve on 0.0.0.0:8080
  r.Run(":8080")
}
```

## চেষ্টা করে দেখুন

```bash
# Triggers the panic; the custom recovery handler returns the message
curl http://localhost:8080/panic
# => error: foo

# A normal request still works
curl http://localhost:8080/
# => ohai
```

:::note
v1.13 থেকে `gin.Recovery()` রিকভার করা প্যানিকটি `c.Errors`-এও যোগ করে। `gin.CustomRecovery()`-এর ক্ষেত্রে এটি আপনার হ্যান্ডলারের নিয়ন্ত্রণে: প্যানিকটি নথিবদ্ধ করতে চাইলে হ্যান্ডলারের ভেতরে `c.Error()` কল করুন। ব্যতিক্রম হলো ক্লায়েন্টের সংযোগ বিচ্ছিন্ন হওয়া; সে ক্ষেত্রে Gin নিজেই এররটি যোগ করে এবং আপনার হ্যান্ডলার কল করে না। কেবল রিকভারি মিডলওয়্যারের আগে নিবন্ধিত মিডলওয়্যারই `c.Next()`-এর পরে এন্ট্রিটি পড়তে পারে, কারণ প্যানিক হলে এর পরে নিবন্ধিত মিডলওয়্যারের বাকি অংশ আর চলে না।

রিকভারি শুধু সেই গোরুটিনেই কাজ করে, যেটি রিকোয়েস্টটি সামলায়। আপনার নিজের চালু করা গোরুটিনে প্যানিক হলে পুরো প্রোগ্রামই ক্র্যাশ করবে, তাই [সেই গোরুটিনের ভেতরেই রিকভার করুন](/bn/docs/middleware/goroutines-inside-a-middleware/)।
:::

## আরও দেখুন

- [কাস্টম মিডলওয়্যার](/bn/docs/middleware/custom-middleware/)
- [ডিফল্ট মিডলওয়্যার ছাড়া Gin](/bn/docs/middleware/without-middleware/)
- [এরর হ্যান্ডলিং মিডলওয়্যার](/bn/docs/middleware/error-handling-middleware/)
