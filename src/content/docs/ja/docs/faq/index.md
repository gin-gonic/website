---
title: "よくある質問"
sidebar:
  order: 15
---

## 一般的な質問

### 開発中にライブリロードを有効にするには？

開発中の自動ライブリロードには[Air](https://github.com/air-verse/air)を使用します。Airはファイルを監視し、変更が検出されるとアプリケーションを自動的にリビルド/リスタートします。

**インストール：**

```sh
go install github.com/air-verse/air@latest
```

**セットアップ：**

プロジェクトのルートに`.air.toml`設定ファイルを作成します：

```sh
air init
```

次に、プロジェクトディレクトリで`go run`の代わりに`air`を実行します：

```sh
air
```

Airは`.go`ファイルを監視し、変更があるとGinアプリケーションを自動的にリビルドして再起動します。設定オプションについては、[Airのドキュメント](https://github.com/air-verse/air)を参照してください。

### GinでCORSを処理するには？

公式の[gin-contrib/cors](https://github.com/gin-contrib/cors)ミドルウェアを使用します：

```go
package main

import (
  "time"

  "github.com/gin-contrib/cors"
  "github.com/gin-gonic/gin"
)

func main() {
  r := gin.Default()

  // Default CORS configuration
  r.Use(cors.Default())

  // Or customize CORS settings
  r.Use(cors.New(cors.Config{
    AllowOrigins:     []string{"https://example.com"},
    AllowMethods:     []string{"GET", "POST", "PUT", "DELETE"},
    AllowHeaders:     []string{"Origin", "Content-Type", "Authorization"},
    ExposeHeaders:    []string{"Content-Length"},
    AllowCredentials: true,
    MaxAge:           12 * time.Hour,
  }))

  r.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "pong"})
  })

  r.Run()
}
```

セキュリティの全体像については、[セキュリティのベストプラクティス](/ja/docs/middleware/security-guide/)を参照してください。

### 静的ファイルを配信するには？

静的ファイルを配信するには、`Static()`または`StaticFS()`を使用します：

```go
func main() {
  r := gin.Default()

  // Serve files from ./assets directory at /assets/*
  r.Static("/assets", "./assets")

  // Serve a single file
  r.StaticFile("/favicon.ico", "./resources/favicon.ico")

  // Serve from embedded filesystem (Go 1.16+)
  r.StaticFS("/public", http.FS(embedFS))

  r.Run()
}
```

詳細は[ファイルからのデータ配信](/ja/docs/rendering/serving-data-from-file/)を参照してください。

### ファイルアップロードを処理するには？

単一のファイルには`FormFile()`を、複数のファイルには`MultipartForm()`を使用します：

```go
// Single file upload
r.POST("/upload", func(c *gin.Context) {
  file, _ := c.FormFile("file")
  c.SaveUploadedFile(file, "./uploads/"+file.Filename)
  c.String(200, "File %s uploaded successfully", file.Filename)
})

// Multiple files upload
r.POST("/upload-multiple", func(c *gin.Context) {
  form, _ := c.MultipartForm()
  files := form.File["files"]

  for _, file := range files {
    c.SaveUploadedFile(file, "./uploads/"+file.Filename)
  }
  c.String(200, "%d files uploaded", len(files))
})
```

詳細は[ファイルアップロード](/ja/docs/routing/upload-file/)のドキュメントを参照してください。

### JWTで認証を実装するには？

[appleboy/gin-jwt](https://github.com/appleboy/gin-jwt)を使用するか、カスタムミドルウェアを実装します。最小限の例を次に示します：

```go
package main

import (
  "net/http"
  "time"

  "github.com/gin-gonic/gin"
  "github.com/golang-jwt/jwt/v5"
)

var jwtSecret = []byte("your-secret-key")

type Claims struct {
  Username string `json:"username"`
  jwt.RegisteredClaims
}

func AuthMiddleware() gin.HandlerFunc {
  return func(c *gin.Context) {
    tokenString := c.GetHeader("Authorization")
    if tokenString == "" {
      c.JSON(http.StatusUnauthorized, gin.H{"error": "Missing authorization token"})
      c.Abort()
      return
    }

    // Remove "Bearer " prefix if present
    if len(tokenString) > 7 && tokenString[:7] == "Bearer " {
      tokenString = tokenString[7:]
    }

    token, err := jwt.ParseWithClaims(tokenString, &Claims{}, func(token *jwt.Token) (interface{}, error) {
      return jwtSecret, nil
    })

    if err != nil || !token.Valid {
      c.JSON(http.StatusUnauthorized, gin.H{"error": "Invalid token"})
      c.Abort()
      return
    }

    if claims, ok := token.Claims.(*Claims); ok {
      c.Set("username", claims.Username)
      c.Next()
    }
  }
}
```

セッションベースの認証については、[セッション管理](/ja/docs/middleware/session-management/)を参照してください。

### リクエストロギングを設定するには？

Ginには、`gin.Default()`で有効になるデフォルトのロガーミドルウェアが含まれています。本番環境での構造化JSONロギングについては、[構造化ロギング](/ja/docs/logging/structured-logging/)を参照してください。

基本的なログのカスタマイズ：

```go
r := gin.New()
r.Use(gin.LoggerWithConfig(gin.LoggerConfig{
  SkipPaths: []string{"/healthz"},
}))
r.Use(gin.Recovery())
```

カスタムフォーマット、ファイル出力、クエリ文字列のスキップなど、すべてのオプションについては[ロギング](/ja/docs/logging/)セクションを参照してください。

### グレースフルシャットダウンを処理するには？

コード例を含む完全なガイドについては、[グレースフルリスタートまたは停止](/ja/docs/server-config/graceful-restart-or-stop/)を参照してください。

### "405 Method Not Allowed"の代わりに"404 Not Found"が返されるのはなぜ？

デフォルトでは、リクエストされたHTTPメソッドをルートがサポートしていない場合、Ginは404を返します。代わりに405を返すには、`HandleMethodNotAllowed = true`を設定します：

```go
r := gin.Default()
r.HandleMethodNotAllowed = true

r.GET("/ping", func(c *gin.Context) {
  c.JSON(200, gin.H{"message": "pong"})
})

r.Run()
```

```sh
$ curl -X POST localhost:8080/ping

HTTP/1.1 405 Method Not Allowed
Allow: GET
```

### クエリパラメータとPOSTデータを一緒にバインドするには？

コンテンツタイプに基づいてバインディングを自動的に選択する`ShouldBind()`を使用します：

```go
type User struct {
  Name  string `form:"name" json:"name"`
  Email string `form:"email" json:"email"`
  Page  int    `form:"page"`
}

r.POST("/user", func(c *gin.Context) {
  var user User
  if err := c.ShouldBind(&user); err != nil {
    c.JSON(400, gin.H{"error": err.Error()})
    return
  }
  c.JSON(200, user)
})
```

すべてのバインディングオプションについては、[バインディング](/ja/docs/binding/)セクションを参照してください。

### リクエストデータをバリデーションするには？

Ginはバリデーションに[go-playground/validator](https://github.com/go-playground/validator)を使用します。構造体にバリデーションタグを追加してください：

```go
type User struct {
  Name  string `json:"name" binding:"required,min=3,max=50"`
  Email string `json:"email" binding:"required,email"`
  Age   int    `json:"age" binding:"gte=0,lte=130"`
}

r.POST("/user", func(c *gin.Context) {
  var user User
  if err := c.ShouldBindJSON(&user); err != nil {
    c.JSON(400, gin.H{"error": err.Error()})
    return
  }
  c.JSON(200, gin.H{"message": "User is valid"})
})
```

カスタムバリデーターと高度な使い方については、[モデルバインディングとバリデーション](/ja/docs/binding/binding-and-validation/)を参照してください。

### Ginを本番モードで実行するには？

`GIN_MODE`環境変数を`release`に設定します：

```sh
export GIN_MODE=release
# or
GIN_MODE=release ./your-app
```

または、プログラムから設定します：

```go
gin.SetMode(gin.ReleaseMode)
```

リリースモードではデバッグログが無効になり、パフォーマンスが向上します。

### Ginでデータベース接続を処理するには？

`database/sql`、GORM、コネクションプーリング、依存性注入パターンを扱う完全なガイドについては、[データベース統合](/ja/docs/server-config/database/)を参照してください。

### Ginハンドラをテストするには？

ルートをテストするには、`net/http/httptest`を使用します：

```go
func TestPingRoute(t *testing.T) {
  router := gin.Default()
  router.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "pong"})
  })

  w := httptest.NewRecorder()
  req, _ := http.NewRequest("GET", "/ping", nil)
  router.ServeHTTP(w, req)

  assert.Equal(t, 200, w.Code)
  assert.Contains(t, w.Body.String(), "pong")
}
```

その他の例については、[テスト](/ja/docs/testing/)のドキュメントを参照してください。

## パフォーマンスに関する質問

### 高トラフィック向けにGinを最適化するには？

1. **リリースモードを使用する**：`GIN_MODE=release`を設定します
2. **不要なミドルウェアを無効にする**：必要なものだけを使用します
3. ミドルウェアを手動で制御するには、**`gin.Default()`の代わりに`gin.New()`を使用します**
4. **コネクションプーリング**：データベースのコネクションプールを設定します（[データベース統合](/ja/docs/server-config/database/)を参照）
5. **キャッシュ**：頻繁にアクセスされるデータにキャッシュを実装します
6. **ロードバランシング**：リバースプロキシ（nginx、HAProxy）を使用します
7. **プロファイリング**：Goのpprofを使用してボトルネックを特定します
8. **モニタリング**：[メトリクスとモニタリング](/ja/docs/server-config/metrics/)を設定してパフォーマンスを追跡します

### Ginは本番環境で使えますか？

はい。Ginは多くの企業で本番環境で使用されており、大規模な環境で実戦テスト済みです。本番環境でGinを使用しているプロジェクトの例については[ユーザー](/ja/docs/users/)をご覧ください。

## トラブルシューティング

### ルートパラメータが動作しないのはなぜ？

ルートパラメータに`:`構文を使用し、正しく取得していることを確認してください：

```go
// Correct
r.GET("/user/:id", func(c *gin.Context) {
  id := c.Param("id")
  c.String(200, "User ID: %s", id)
})

// Not: /user/{id} or /user/<id>
```

詳細は[パス内のパラメータ](/ja/docs/routing/param-in-path/)を参照してください。

### ミドルウェアが実行されないのはなぜ？

ミドルウェアは、ルートまたはルートグループより前に登録する必要があります：

```go
// Correct order
r := gin.New()
r.Use(MyMiddleware()) // Register middleware first
r.GET("/ping", handler) // Then routes

// For route groups
auth := r.Group("/admin")
auth.Use(AuthMiddleware()) // Middleware for this group
{
  auth.GET("/dashboard", handler)
}
```

詳細は[ミドルウェアの使用](/ja/docs/middleware/using-middleware/)を参照してください。

### リクエストバインディングが失敗するのはなぜ？

よくある原因：

1. **バインディングタグがない**：`json:"field"`または`form:"field"`タグを追加します
2. **Content-Typeの不一致**：クライアントが正しいContent-Typeヘッダーを送信していることを確認します
3. **バリデーションエラー**：バリデーションタグと要件を確認します
4. **エクスポートされていないフィールド**：エクスポートされた（大文字で始まる）構造体フィールドだけがバインドされます

```go
type User struct {
  Name  string `json:"name" binding:"required"` // ✓ Correct
  Email string `json:"email"`                    // ✓ Correct
  age   int    `json:"age"`                      // ✗ Won't bind (unexported)
}
```

詳細は[モデルバインディングとバリデーション](/ja/docs/binding/binding-and-validation/)を参照してください。
