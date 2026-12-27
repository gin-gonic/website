---
title: "মিডলওয়্যারের ভেতরে গোরুটিন"
sidebar:
  order: 8
---

মিডলওয়্যার বা হ্যান্ডলারের ভেতরে নতুন গোরুটিন চালু করলে তার মধ্যে মূল কনটেক্সট ব্যবহার করা **উচিত নয়**; এর বদলে একটি রিড-অনলি কপি ব্যবহার করতে হবে।

### `c.Copy()` কেন অপরিহার্য

পারফরম্যান্সের জন্য Gin একটি **sync.Pool** ব্যবহার করে বিভিন্ন রিকোয়েস্টে একই `gin.Context` অবজেক্ট পুনর্ব্যবহার করে। কোনো হ্যান্ডলার শেষ হলে `gin.Context` পুলে ফেরত যায় এবং সম্পূর্ণ আলাদা একটি রিকোয়েস্টে বরাদ্দ হতে পারে। তখনও যদি কোনো গোরুটিনের কাছে মূল কনটেক্সটের রেফারেন্স থাকে, তাহলে সেটি এমন ফিল্ড পড়বে বা লিখবে যা এখন অন্য রিকোয়েস্টের। এর ফলে **রেস কন্ডিশন**, **ডেটা নষ্ট হওয়া** বা **প্যানিক** ঘটে।

`c.Copy()` কল করলে কনটেক্সটের একটি স্ন্যাপশট তৈরি হয়, যা হ্যান্ডলার শেষ হওয়ার পরেও নিরাপদে ব্যবহার করা যায়। কপিতে রিকোয়েস্ট, URL, কী এবং অন্যান্য রিড-অনলি ডেটা থাকে, তবে এটি পুলের জীবনচক্র থেকে বিচ্ছিন্ন।

```go
package main

import (
  "log"
  "time"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/long_async", func(c *gin.Context) {
    // create copy to be used inside the goroutine
    cCp := c.Copy()
    go func() {
      // simulate a long task with time.Sleep(). 5 seconds
      time.Sleep(5 * time.Second)

      // note that you are using the copied context "cCp", IMPORTANT
      log.Println("Done! in path " + cCp.Request.URL.Path)
    }()
  })

  router.GET("/long_sync", func(c *gin.Context) {
    // simulate a long task with time.Sleep(). 5 seconds
    time.Sleep(5 * time.Second)

    // since we are NOT using a goroutine, we do not have to copy the context
    log.Println("Done! in path " + c.Request.URL.Path)
  })

  // Listen and serve on 0.0.0.0:8080
  router.Run(":8080")
}
```

### গোরুটিনের প্যানিক রিকভার করা

Go-তে `recover()` শুধু সেই গোরুটিনেই কাজ করে যেখানে প্যানিক ঘটেছে। তাই হ্যান্ডলার বা মিডলওয়্যার থেকে চালু করা গোরুটিনের প্যানিক `gin.Recovery()` ধরতে পারে না, এবং সেই প্যানিক পুরো প্রোগ্রাম বন্ধ করে দেয়। প্যানিক হতে পারে এমন প্রতিটি গোরুটিনে একটি ডেফার করা `recover()` যোগ করুন:

```go
go func() {
  defer func() {
    if r := recover(); r != nil {
      log.Printf("panic in goroutine: %v", r)
    }
  }()

  doWork(cCp) // use the copied context, as shown above
}()
```
