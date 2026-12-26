---
title: "QUERYメソッドの使用"
sidebar:
  order: 11
---

`QUERY`は、[RFC 10008](https://www.rfc-editor.org/info/rfc10008/)で定義された安全かつ冪等なHTTPメソッドです。`GET`とは異なり、クエリをリクエストボディに含めます。Ginは`router.QUERY`でこのメソッドをサポートします（v1.13+）。

クエリがURLに収まらないほど長い、または構造が複雑で、リクエストはデータを読み取るだけなので`POST`では誤解を招く、という場合に使用します。`ShouldBind`は`Content-Type`ヘッダーに基づいてバインディングを選択するため、同じハンドラでJSONとURLエンコードのボディを受け付けられます。

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

type SearchQuery struct {
  Term  string `json:"term" form:"term" binding:"required"`
  Limit int    `json:"limit" form:"limit"`
}

func main() {
  router := gin.Default()

  router.QUERY("/search", func(c *gin.Context) {
    var query SearchQuery
    // Content-Typeに応じてjsonタグまたはformタグを使用
    if err := c.ShouldBind(&query); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }

    c.JSON(http.StatusOK, gin.H{"term": query.Term, "limit": query.Limit})
  })

  router.Run(":8080")
}
```

## テスト

```sh
# JSONボディ
curl -X QUERY http://localhost:8080/search \
  -H "Content-Type: application/json" \
  -d '{"term":"gin","limit":10}'
# 出力: {"limit":10,"term":"gin"}

# URLエンコードされたボディ
curl -X QUERY http://localhost:8080/search \
  -d "term=gin&limit=10"
# 出力: {"limit":10,"term":"gin"}
```

## `gin.MethodQuery`定数

標準ライブラリにはこのメソッドの定数がまだないため、Ginが`gin.MethodQuery`を提供しています。テストでリクエストを作成する場合など、メソッド名が必要な場所で使用できます：

```go
body := strings.NewReader(`{"term":"gin"}`)
req := httptest.NewRequest(gin.MethodQuery, "/search", body)
req.Header.Set("Content-Type", "application/json")
```

## `Any`にはQUERYが含まれる

`router.Any`は、標準のHTTPメソッドに加えて`QUERY`も登録します。`QUERY`は安全かつ冪等なメソッドなので、`Any`で登録したハンドラは`QUERY`リクエストの処理時に状態を変更してはいけません。

:::caution
同じパスに`router.Any`と`router.QUERY`の両方を登録すると、`QUERY`ルートがすでに存在するため、起動時にpanicが発生します。`Any`を使用しているパスに`QUERY`を個別に追加する場合は、必要なメソッドを1つずつ登録してください。
:::

## インターフェース経由でQUERYを使用する

`*gin.Engine`と`*gin.RouterGroup`には`QUERY`メソッドがありますが、`gin.IRoutes`インターフェースには含まれていません。`gin.IRoutes`の値しかない場合は、先に`gin.IQueryRoutes`へ型アサーションしてください：

```go
func register(routes gin.IRoutes) {
  if q, ok := routes.(gin.IQueryRoutes); ok {
    q.QUERY("/search", searching)
  }
}
```

## 関連項目

- [HTTPメソッドの使用](/ja/docs/routing/http-method/)
- [クエリ文字列またはポストデータのバインド](/ja/docs/binding/bind-query-or-post/)
- [セキュリティのベストプラクティス](/ja/docs/middleware/security-guide/)
