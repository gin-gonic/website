---
title: "একাধিক ফাইল"
sidebar:
  order: 2
---

একটি রিকোয়েস্টে আপলোড করা একাধিক ফাইল গ্রহণ করতে `c.MultipartForm` ব্যবহার করুন। ফাইলগুলো ফর্ম ফিল্ডের নাম অনুযায়ী গ্রুপ করা থাকে — যেসব ফাইল একসঙ্গে আপলোড করতে চান, সেগুলোর জন্য একই ফিল্ডের নাম ব্যবহার করুন।

```go
package main

import (
  "fmt"
  "log"
  "net/http"
  "path/filepath"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()
  // Set a lower memory limit for multipart forms (default is 32 MiB)
  router.MaxMultipartMemory = 8 << 20 // 8 MiB

  router.POST("/upload", func(c *gin.Context) {
    // Multipart form
    form, err := c.MultipartForm()
    if err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    files := form.File["files"]

    for _, file := range files {
      log.Println(file.Filename)

      // Upload the file to specific dst.
      dst := filepath.Join("./files/", filepath.Base(file.Filename))
      c.SaveUploadedFile(file, dst)
    }
    c.String(http.StatusOK, fmt.Sprintf("%d files uploaded!", len(files)))
  })

  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
curl -X POST http://localhost:8080/upload \
  -F "files=@/path/to/test1.zip" \
  -F "files=@/path/to/test2.zip" \
  -H "Content-Type: multipart/form-data"
# Output: 2 files uploaded!
```

## আরও দেখুন

- [একক ফাইল](/bn/docs/routing/upload-file/single-file/)
- [আপলোডের আকার সীমিত করা](/bn/docs/routing/upload-file/limit-bytes/)
