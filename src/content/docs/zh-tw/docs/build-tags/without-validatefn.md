---
title: "不含 validateFn 規則建構"
sidebar:
  order: 3
---

Gin 使用 [validator](https://github.com/go-playground/validator) 驗證請求。其中的 `validateFn` 規則會以執行時才知道的名稱呼叫方法，因此 Go 連結器必須在執行檔中保留所有匯出的方法，即使沒有任何程式碼用到它們。

如果你不使用這個規則，可以用 `validator_novalidatefn` 建構標籤（v1.13+）將它排除，得到更小的執行檔。

## 不含 validateFn 的建構方式

將 `validator_novalidatefn` 標籤傳給 `go build`：

```sh
go build -tags=validator_novalidatefn .
```

可以與 `nomsgpack` 併用，進一步縮小檔案：

```sh
go build -tags=validator_novalidatefn,nomsgpack .
```

根據 Gin 文件，第一個指令能讓呼叫 `ShouldBindJSON` 的小型應用程式縮小超過四分之一；併用兩個標籤後，大小不到原本的一半。實際節省的空間取決於應用程式的其他相依套件。

## 有什麼改變

其他驗證規則都照常運作，只有 `validateFn` 規則受到影響。下列程式碼在標準建構中可正常運作，但以 `validator_novalidatefn` 建構時，會在驗證時 panic：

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
即使程式碼使用了 `validateFn`，建構仍會成功。只有在執行該規則時才會 panic，而 Gin 的 Recovery 中介軟體會將它轉為 `500` 回應。使用此標籤前，請先在程式碼和相依套件中搜尋 `validateFn`。
:::

## 驗證結果

```sh
# Standard build
go build -o gin-app .
ls -lh gin-app

# Build without validateFn
go build -tags=validator_novalidatefn -o gin-app-novalidatefn .
ls -lh gin-app-novalidatefn
```

更多背景資訊請參閱 [validator 的 pull request](https://github.com/go-playground/validator/pull/1542)。

## 另請參閱

- [不含 MsgPack 建構](/zh-tw/docs/build-tags/nomsgpack/)
- [模型綁定與驗證](/zh-tw/docs/binding/binding-and-validation/)
