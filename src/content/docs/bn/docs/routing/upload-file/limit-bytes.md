---
title: "আপলোডের আকার সীমিত করা"
sidebar:
  order: 3
---

আপলোড করা ফাইলের সর্বোচ্চ আকার কঠোরভাবে সীমিত করতে `http.MaxBytesReader` ব্যবহার করুন। সীমা পার হলে রিডার একটি ত্রুটি ফেরত দেয় এবং আপনি `413 Request Entity Too Large` স্ট্যাটাস দিয়ে রেসপন্স দিতে পারেন।

ডিনায়াল-অব-সার্ভিস আক্রমণ ঠেকাতে এটি গুরুত্বপূর্ণ। এ ধরনের আক্রমণে ক্লায়েন্ট অতিরিক্ত বড় ফাইল পাঠিয়ে সার্ভারের মেমোরি বা ডিস্কের জায়গা শেষ করে দেয়।

## যেভাবে কাজ করে

1. **সীমা নির্ধারণ** — `MaxUploadSize` কনস্ট্যান্ট (1 MB) আপলোডের সর্বোচ্চ সীমা ঠিক করে।
2. **সীমা প্রয়োগ** — `http.MaxBytesReader` `c.Request.Body`-কে মুড়ে রাখে। ক্লায়েন্ট অনুমোদিত পরিমাণের বেশি বাইট পাঠালে রিডার থেমে যায় এবং একটি ত্রুটি ফেরত দেয়।
3. **পার্স ও যাচাই** — `c.Request.ParseMultipartForm` পড়া শুরু করে। কোডটি `*http.MaxBytesError` আছে কি না দেখে স্পষ্ট বার্তাসহ `413` স্ট্যাটাস ফেরত দেয়।

```go
package main

import (
  "fmt"
  "net/http"

  "github.com/gin-gonic/gin"
)

const (
  MaxUploadSize = 1 << 20 // 1 MB
)

func uploadHandler(c *gin.Context) {
  // Wrap the body reader so only MaxUploadSize bytes are allowed
  c.Request.Body = http.MaxBytesReader(c.Writer, c.Request.Body, MaxUploadSize)

  // Parse multipart form
  if err := c.Request.ParseMultipartForm(MaxUploadSize); err != nil {
    if _, ok := err.(*http.MaxBytesError); ok {
      c.JSON(http.StatusRequestEntityTooLarge, gin.H{
        "error": fmt.Sprintf("file too large (max: %d bytes)", MaxUploadSize),
      })
      return
    }
    c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
    return
  }

  file, _, err := c.Request.FormFile("file")
  if err != nil {
    c.JSON(http.StatusBadRequest, gin.H{"error": "file form required"})
    return
  }
  defer file.Close()

  c.JSON(http.StatusOK, gin.H{
    "message": "upload successful",
  })
}

func main() {
  r := gin.Default()
  r.POST("/upload", uploadHandler)
  r.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# Upload a small file (under 1 MB) -- succeeds
curl -X POST http://localhost:8080/upload \
  -F "file=@/path/to/small-file.txt"
# Output: {"message":"upload successful"}

# Upload a large file (over 1 MB) -- rejected
curl -X POST http://localhost:8080/upload \
  -F "file=@/path/to/large-file.zip"
# Output: {"error":"file too large (max: 1048576 bytes)"}
```

## আরও দেখুন

- [একক ফাইল](/bn/docs/routing/upload-file/single-file/)
- [একাধিক ফাইল](/bn/docs/routing/upload-file/multiple-file/)
