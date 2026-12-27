---
title: "লগিং এড়িয়ে যাওয়া"
sidebar:
  order: 3
---

`LoggerConfig` ব্যবহার করে আপনি নির্দিষ্ট পাথের জন্য বা নিজস্ব লজিকের ভিত্তিতে লগিং এড়িয়ে যেতে পারেন।

- `SkipPaths` নির্দিষ্ট রাউটকে লগিং থেকে বাদ দেয় — হেলথ চেক বা মেট্রিক্সের মতো যেসব এন্ডপয়েন্ট অপ্রয়োজনীয় লগ তৈরি করে, সেগুলোর জন্য উপযোগী।
- `Skip` একটি ফাংশন, যা `*gin.Context` নেয় এবং লগিং এড়াতে `true` ফেরত দেয় — সফল রেসপন্স বাদ দেওয়ার মতো শর্তসাপেক্ষ লজিকের জন্য উপযোগী।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.New()

  // skip logging for desired paths by setting SkipPaths in LoggerConfig
  loggerConfig := gin.LoggerConfig{SkipPaths: []string{"/metrics"}}

  // skip logging based on your logic by setting Skip func in LoggerConfig
  loggerConfig.Skip = func(c *gin.Context) bool {
    // as an example skip non server side errors
    return c.Writer.Status() < http.StatusInternalServerError
  }

  router.Use(gin.LoggerWithConfig(loggerConfig))
  router.Use(gin.Recovery())

  // skipped -- path is in SkipPaths
  router.GET("/metrics", func(c *gin.Context) {
    c.Status(http.StatusNotImplemented)
  })

  // skipped -- status < 500
  router.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  // not skipped -- status is 501 (>= 500)
  router.GET("/data", func(c *gin.Context) {
    c.Status(http.StatusNotImplemented)
  })

  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# This request is logged (status 501 >= 500)
curl http://localhost:8080/data

# This request is NOT logged (path in SkipPaths)
curl http://localhost:8080/metrics

# This request is NOT logged (status 200 < 500)
curl http://localhost:8080/ping
# Output: pong
```

## আরও দেখুন

- [কাস্টম লগ ফরম্যাট](/bn/docs/logging/custom-log-format/)
- [লগ লেখা](/bn/docs/logging/write-log/)
