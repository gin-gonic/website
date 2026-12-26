---
title: "validateFnルールなしでのビルド"
sidebar:
  order: 3
---

Ginは[validator](https://github.com/go-playground/validator)でリクエストを検証します。その`validateFn`ルールは、実行時までわからない名前でメソッドを呼び出します。そのため、Goのリンカーは、どこからも使われていないものも含め、エクスポートされたすべてのメソッドをバイナリに残す必要があります。

このルールを使用しない場合は、`validator_novalidatefn`ビルドタグ（v1.13+）で除外し、バイナリを小さくできます。

## validateFnなしでビルドする

`go build`に`validator_novalidatefn`タグを渡します：

```sh
go build -tags=validator_novalidatefn .
```

`nomsgpack`と組み合わせると、さらにサイズを削減できます：

```sh
go build -tags=validator_novalidatefn,nomsgpack .
```

Ginのドキュメントによると、最初のコマンドは`ShouldBindJSON`を呼び出す小さなアプリを4分の1以上小さくし、両方のタグを組み合わせると元のサイズの半分未満になります。実際の削減量は、アプリケーションの他の依存関係によって異なります。

## 変更点

他のバリデーションルールはこれまでどおり動作します。影響を受けるのは`validateFn`ルールだけです。次のコードは標準ビルドでは動作しますが、`validator_novalidatefn`を付けてビルドすると検証時にpanicが発生します：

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
  // Status.Validateを呼び出す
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
コードで`validateFn`を使用していても、ビルドは成功します。panicが発生するのはルールの実行時だけで、GinのRecoveryミドルウェアがそれを`500`レスポンスに変換します。このタグを使用する前に、コードと依存関係で`validateFn`を検索してください。
:::

## 結果の確認

```sh
# 標準ビルド
go build -o gin-app .
ls -lh gin-app

# validateFnなしのビルド
go build -tags=validator_novalidatefn -o gin-app-novalidatefn .
ls -lh gin-app-novalidatefn
```

詳しい背景は、[validatorのプルリクエスト](https://github.com/go-playground/validator/pull/1542)を参照してください。

## 関連項目

- [MsgPackなしでのビルド](/ja/docs/build-tags/nomsgpack/)
- [モデルバインディングとバリデーション](/ja/docs/binding/binding-and-validation/)
