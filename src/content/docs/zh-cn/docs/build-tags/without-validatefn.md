---
title: "不使用 validateFn 规则构建"
sidebar:
  order: 3
---

Gin 使用 [validator](https://github.com/go-playground/validator) 验证请求。其中的 `validateFn` 规则会以运行时才知道的名称调用方法，因此 Go 链接器必须在二进制文件中保留所有导出的方法，即使没有任何代码用到它们。

如果你不使用这个规则，可以用 `validator_novalidatefn` 构建标签（v1.13+）将其排除，得到更小的二进制文件。

## 不使用 validateFn 的构建方式

将 `validator_novalidatefn` 标签传递给 `go build`：

```sh
go build -tags=validator_novalidatefn .
```

可以与 `nomsgpack` 组合使用，进一步减小体积：

```sh
go build -tags=validator_novalidatefn,nomsgpack .
```

根据 Gin 文档，第一个命令能让调用 `ShouldBindJSON` 的小型应用缩小超过四分之一；组合两个标签后，大小不到原来的一半。实际节省的空间取决于应用的其他依赖。

## 有什么变化

其他验证规则照常工作，只有 `validateFn` 规则受到影响。以下代码在标准构建中可以正常工作，但使用 `validator_novalidatefn` 构建时，会在验证时 panic：

```go
package main

import (
  "errors"
  "net/http"

  "github.com/gin-gonic/gin"
)

type Status string

func (s Status) Validate() error {
  if s != "open" && s != "closed" {
    return errors.New("unknown status")
  }
  return nil
}

type Ticket struct {
  // Calls Status.Validate
  Status Status `json:"status" binding:"validateFn"`
}

func main() {
  router := gin.Default()

  router.POST("/tickets", func(c *gin.Context) {
    var ticket Ticket
    if err := c.ShouldBindJSON(&ticket); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    c.JSON(http.StatusOK, gin.H{"status": ticket.Status})
  })

  router.Run(":8080")
}
```

:::caution
即使代码使用了 `validateFn`，构建仍会成功。只有在执行该规则时才会 panic，而 Gin 的 Recovery 中间件会将其转换为 `500` 响应。使用此标签前，请先在代码和依赖中搜索 `validateFn`。
:::

## 验证结果

```sh
# Standard build
go build -o gin-app .
ls -lh gin-app

# Build without validateFn
go build -tags=validator_novalidatefn -o gin-app-novalidatefn .
ls -lh gin-app-novalidatefn
```

更多背景信息请参阅 [validator 的 pull request](https://github.com/go-playground/validator/pull/1542)。

## 另请参阅

- [不使用 MsgPack 构建](/zh-cn/docs/build-tags/nomsgpack/)
- [模型绑定和验证](/zh-cn/docs/binding/binding-and-validation/)
