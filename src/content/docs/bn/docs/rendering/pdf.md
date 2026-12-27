---
title: "PDF রেন্ডারিং"
sidebar:
  order: 12
---

`c.PDF()` (v1.13+) রেসপন্সে PDF ডেটা লেখে এবং `Content-Type`-এর মান `application/pdf` সেট করে। এটি সম্পূর্ণ ডকুমেন্টটি `[]byte` হিসেবে নেয়, যা কোনো PDF লাইব্রেরি বা ফাইল থেকে আসতে পারে। Gin নিজে PDF তৈরি করে না।

```go
package main

import (
  "net/http"
  "os"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  // Display the PDF in the browser
  router.GET("/report", func(c *gin.Context) {
    data, err := os.ReadFile("report.pdf")
    if err != nil {
      c.JSON(http.StatusInternalServerError, gin.H{"error": "cannot read report"})
      return
    }

    c.PDF(http.StatusOK, data)
  })

  // Download the PDF as a file
  router.GET("/report/download", func(c *gin.Context) {
    data, err := os.ReadFile("report.pdf")
    if err != nil {
      c.JSON(http.StatusInternalServerError, gin.H{"error": "cannot read report"})
      return
    }

    c.Header("Content-Disposition", `attachment; filename="report.pdf"`)
    c.PDF(http.StatusOK, data)
  })

  router.Run(":8080")
}
```

ব্রাউজার সাধারণত PDF রেসপন্স সরাসরি দেখায়। ব্রাউজারকে দিয়ে এটি ডাউনলোড করাতে চাইলে `c.PDF()` কল করার আগে `Content-Disposition` হেডারের মান `attachment` সেট করুন।

## পরীক্ষা করুন

যে ডিরেক্টরি থেকে প্রোগ্রামটি চালাবেন, সেখানে `report.pdf` নামে একটি PDF ফাইল রাখুন। তারপর রেসপন্স হেডার যাচাই করুন:

```sh
curl -s -o /dev/null -D - http://localhost:8080/report
# Output includes: Content-Type: application/pdf

curl -s -o /dev/null -D - http://localhost:8080/report/download
# Output includes: Content-Disposition: attachment; filename="report.pdf"
# Output includes: Content-Type: application/pdf
```

:::note
`c.PDF()`-এর জন্য পুরো ডকুমেন্টটি মেমরিতে থাকতে হয়। বড় ফাইলের জন্য এর বদলে `c.File()`, `c.FileAttachment()` বা `c.DataFromReader()` ব্যবহার করুন।
:::

## আরও দেখুন

- [ফাইল থেকে ডেটা পরিবেশন](/bn/docs/rendering/serving-data-from-file/)
- [রিডার থেকে ডেটা পরিবেশন](/bn/docs/rendering/serving-data-from-reader/)
