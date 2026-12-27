---
title: "একক ফাইল"
sidebar:
  order: 1
---

`multipart/form-data` রিকোয়েস্ট থেকে আপলোড করা একটি ফাইল গ্রহণ করতে `c.FormFile` ব্যবহার করুন, তারপর ফাইলটি ডিস্কে সংরক্ষণ করতে `c.SaveUploadedFile` ব্যবহার করুন।

`router.MaxMultipartMemory` সেট করে multipart পার্সিংয়ের সময় ব্যবহৃত সর্বোচ্চ মেমোরি নিয়ন্ত্রণ করতে পারেন (ডিফল্ট 32 MiB)। এই সীমার চেয়ে বড় ফাইল মেমোরির বদলে ডিস্কের অস্থায়ী ফাইলে রাখা হয়।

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
    // single file
    file, err := c.FormFile("file")
    if err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    log.Println(file.Filename)

    // Upload the file to specific dst.
    dst := filepath.Join("./files/", filepath.Base(file.Filename))
    c.SaveUploadedFile(file, dst)

    c.String(http.StatusOK, fmt.Sprintf("'%s' uploaded!", file.Filename))
  })

  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
curl -X POST http://localhost:8080/upload \
  -F "file=@/path/to/your/file.zip" \
  -H "Content-Type: multipart/form-data"
# Output: 'file.zip' uploaded!
```

:::caution
ক্লায়েন্ট থেকে আসা `file.Filename` কখনও বিশ্বাস করবেন না। ফাইল পাথে ব্যবহারের আগে সব সময় ফাইলের নাম স্যানিটাইজ করুন। ডিরেক্টরির অংশ বাদ দিতে এবং পাথ ট্রাভার্সাল আক্রমণ ঠেকাতে `filepath.Base` ব্যবহার করুন।
:::

## আরও দেখুন

- [একাধিক ফাইল](/bn/docs/routing/upload-file/multiple-file/)
- [আপলোডের আকার সীমিত করা](/bn/docs/routing/upload-file/limit-bytes/)
