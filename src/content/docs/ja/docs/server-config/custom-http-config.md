---
title: "カスタムHTTP設定"
sidebar:
  order: 1
---

デフォルトでは、`router.Run()` は基本的なHTTPサーバーを起動します。本番環境では、タイムアウト、ヘッダー制限、TLS設定をカスタマイズする必要がある場合があります。独自の `http.Server` を作成し、Ginルーターを `Handler` として渡すことでこれを行えます。

## 基本的な使い方

Ginルーターを直接 `http.ListenAndServe` に渡します：

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  http.ListenAndServe(":8080", router)
}
```

## カスタムサーバー設定

`http.Server` 構造体を作成して、読み取り/書き込みタイムアウトやその他のオプションを設定します：

```go
package main

import (
  "net/http"
  "time"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  s := &http.Server{
    Addr:              ":8080",
    Handler:           router,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      10 * time.Second,
    MaxHeaderBytes:    1 << 20,
  }
  s.ListenAndServe()
}
```

## ヘッダー読み取りタイムアウト（v1.13+）

サーバーがリクエストヘッダーを待つ時間を制限するだけなら、独自の`http.Server`は必要ありません。`Engine.ReadHeaderTimeout`を設定してください。この設定は、`Run`、`RunTLS`、`RunUnix`、`RunFd`、`RunListener`で起動したサーバーに適用されます：

```go
router := gin.Default()
router.ReadHeaderTimeout = 5 * time.Second
router.Run(":8080")
```

デフォルトは10秒で、Slowloris攻撃を防ぎます。ゼロまたは負の値でもデフォルトが使用されるため、この方法でタイムアウトを無効にすることはできません。Ginは、自分で作成した`http.Server`にはこの設定を適用しません。上の例のように、その`ReadHeaderTimeout`フィールドを設定してください。

## テスト

```sh
curl http://localhost:8080/ping
# Output: pong
```

## 関連項目

- [グレースフルリスタートまたは停止](/ja/docs/server-config/graceful-restart-or-stop/)
- [複数サービスの実行](/ja/docs/server-config/run-multiple-service/)
