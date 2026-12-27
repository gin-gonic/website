---
title: "中间件中的 Goroutine"
sidebar:
  order: 8
---

在中间件或处理函数中启动新的 Goroutine 时，**不应该**在其中使用原始上下文，必须使用只读副本。

### 为什么 `c.Copy()` 至关重要

Gin 使用 **sync.Pool** 来复用 `gin.Context` 对象以提高性能。一旦处理函数返回，`gin.Context` 就会被返回到池中，可能会被分配给一个完全不同的请求。如果此时一个 goroutine 仍然持有对原始上下文的引用，它将读取或写入现在属于另一个请求的字段。这会导致**竞态条件**、**数据损坏**或 **panic**。

调用 `c.Copy()` 会创建一个上下文快照，可以在处理函数返回后安全使用。副本包含请求、URL、键和其他只读数据，但与池的生命周期分离。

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

### 在 goroutine 中从 panic 恢复

在 Go 中，`recover()` 只对发生 panic 的那个 goroutine 有效。因此 `gin.Recovery()` 无法捕获你从处理函数或中间件启动的 goroutine 中的 panic，而该 panic 会终止整个程序。请在每个可能发生 panic 的 goroutine 中，通过 defer 调用 `recover()`：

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
