---
title: "রাউটের লগের ফরম্যাট নির্ধারণ"
sidebar:
  order: 6
---

Gin চালু হওয়ার সময় ডিবাগ মোডে রেজিস্টার করা সব রাউট প্রিন্ট করে। ডিফল্ট ফরম্যাটটি দেখতে এমন:

```
[GIN-debug] POST   /foo                      --> main.main.func1 (3 handlers)
[GIN-debug] GET    /bar                      --> main.main.func2 (3 handlers)
[GIN-debug] GET    /status                   --> main.main.func3 (3 handlers)
```

`gin.DebugPrintRouteFunc`-এ একটি ফাংশন অ্যাসাইন করে আপনি এই ফরম্যাট কাস্টমাইজ করতে পারেন। রাউটগুলো JSON, কী-ভ্যালু জোড়া বা আপনার লগিং পাইপলাইনের প্রত্যাশিত অন্য কোনো ফরম্যাটে লগ করতে চাইলে এটি কাজে লাগে।

```go
package main

import (
  "log"
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  gin.DebugPrintRouteFunc = func(httpMethod, absolutePath, handlerName string, nuHandlers int) {
    log.Printf("endpoint %v %v %v %v\n", httpMethod, absolutePath, handlerName, nuHandlers)
  }

  router.POST("/foo", func(c *gin.Context) {
    c.JSON(http.StatusOK, "foo")
  })

  router.GET("/bar", func(c *gin.Context) {
    c.JSON(http.StatusOK, "bar")
  })

  router.GET("/status", func(c *gin.Context) {
    c.JSON(http.StatusOK, "ok")
  })

  router.Run(":8080")
}
```

সার্ভার চালু হলে ডিফল্ট `[GIN-debug]` লাইনের বদলে আপনি দেখবেন:

```
endpoint POST /foo main.main.func2 3
endpoint GET /bar main.main.func3 3
endpoint GET /status main.main.func4 3
```

## রাউটের লগ `gin.DefaultWriter`-এ লেখা

ওপরের উদাহরণে `log.Printf` ব্যবহার করা হয়েছে, যা `gin.DefaultWriter`-এ নয়, Go-এর স্ট্যান্ডার্ড লগারে লেখে। আপনি যদি [Gin-এর লগ ফাইলে লেখেন](/bn/docs/logging/write-log/), তাহলে রাউটের লগ সেখানে দেখা যাবে না। লগগুলো একই জায়গায় পাঠাতে `gin.DefaultWriter`-এ লিখুন:

```go
// import "fmt"
gin.DebugPrintRouteFunc = func(httpMethod, absolutePath, handlerName string, nuHandlers int) {
  fmt.Fprintf(gin.DefaultWriter, "endpoint %v %v %v %v\n", httpMethod, absolutePath, handlerName, nuHandlers)
}
```

কোনো রাউট রেজিস্টার করার আগেই `gin.DefaultWriter` ও `gin.DebugPrintRouteFunc` দুটিই সেট করুন।

## আরও দেখুন

- [কাস্টম লগ ফরম্যাট](/bn/docs/logging/custom-log-format/)
- [লগিং এড়িয়ে যাওয়া](/bn/docs/logging/skip-logging/)
