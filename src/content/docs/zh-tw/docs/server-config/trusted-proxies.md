---
title: "受信任代理"
sidebar:
  order: 8
---

Gin 讓你可以指定哪些標頭用來取得真實的客戶端 IP（如果有的話），以及指定哪些代理（或直接客戶端）可以信任地提供這些標頭。

### 為什麼受信任代理配置很重要

當你的應用程式位於反向代理（Nginx、HAProxy、雲端負載均衡器等）後面時，代理會在 `X-Forwarded-For` 或 `X-Real-Ip` 等標頭中轉發原始客戶端的 IP 位址。問題是**任何客戶端都可以設定這些標頭**。如果沒有正確的受信任代理配置，攻擊者可以偽造 `X-Forwarded-For` 來：

- **繞過基於 IP 的存取控制** -- 如果你的應用程式限制某些路由只能由內部 IP 範圍（例如 `10.0.0.0/8`）存取，攻擊者可以從公共 IP 傳送 `X-Forwarded-For: 10.0.0.1` 來完全繞過限制。
- **污染日誌和稽核記錄** -- 偽造的 IP 使事件調查變得不可靠，因為你無法再將請求追溯到真實來源。
- **規避速率限制** -- 如果速率限制是基於 `ClientIP()` 的，每個請求都可以聲稱不同的 IP 位址來避免被限流。

`SetTrustedProxies` 透過告訴 Gin 哪些網路位址是合法的代理來解決這個問題。當 `ClientIP()` 解析 `X-Forwarded-For` 鏈時，它只信任那些代理新增的條目，並丟棄客戶端可能預先加入的任何內容。如果請求直接到達（不是來自受信任的代理），轉發標頭會被完全忽略，使用原始的遠端位址。

在你的 `gin.Engine` 上使用 `SetTrustedProxies()` 函式來指定網路位址或網路 CIDR，從這些位址來的客戶端的請求標頭（與客戶端 IP 相關的）可以被信任。它們可以是 IPv4 位址、IPv4 CIDR、IPv6 位址或 IPv6 CIDR。

**注意：** 如果你不使用上述函式指定受信任代理，Gin 預設會信任所有代理，**這是不安全的**。同時，如果你不使用任何代理，你可以透過使用 `Engine.SetTrustedProxies(nil)` 停用此功能，那麼 `Context.ClientIP()` 將直接回傳遠端位址以避免一些不必要的運算。

```go
import (
  "fmt"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()
  router.SetTrustedProxies([]string{"192.168.1.2"})

  router.GET("/", func(c *gin.Context) {
    // If the client is 192.168.1.2, use the X-Forwarded-For
    // header to deduce the original client IP from the trust-
    // worthy parts of that header.
    // Otherwise, simply return the direct client IP
    fmt.Printf("ClientIP: %s\n", c.ClientIP())
  })
  router.Run()
}
```

**注意：** 如果你使用 CDN 服務，你可以設定 `Engine.TrustedPlatform` 來跳過 TrustedProxies 檢查，它的優先級高於 TrustedProxies。請看以下範例：

```go
import (
  "fmt"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()
  // Use predefined header gin.PlatformXXX
  // Google App Engine
  router.TrustedPlatform = gin.PlatformGoogleAppEngine
  // Cloudflare
  router.TrustedPlatform = gin.PlatformCloudflare
  // Fly.io
  router.TrustedPlatform = gin.PlatformFlyIO
  // Or, you can set your own trusted request header. But be sure your CDN
  // prevents users from passing this header! For example, if your CDN puts
  // the client IP in X-CDN-Client-IP:
  router.TrustedPlatform = "X-CDN-Client-IP"

  router.GET("/", func(c *gin.Context) {
    // If you set TrustedPlatform, ClientIP() will resolve the
    // corresponding header and return IP directly
    fmt.Printf("ClientIP: %s\n", c.ClientIP())
  })
  router.Run()
}
```

### 偵測請求的 scheme（v1.13+）

當代理負責終止 TLS 時，即使客戶端使用 HTTPS，你的應用程式收到的仍是一般 HTTP。`c.Scheme()` 會回傳原始的 scheme，也就是 `"http"` 或 `"https"`。你可以用它建立絕對 URL，或重新導向到 HTTPS。

`SetTrustedProxies` 也會影響此方法。如果與 Gin 的連線使用 TLS，`c.Scheme()` 會回傳 `https`。否則，只有當請求來自受信任的代理時，它才會讀取 `X-Forwarded-Proto` 等標頭。對於不受信任的來源，它會忽略這些標頭並回傳 `http`。

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()
  // No proxy is trusted. Behind a proxy, pass its address instead:
  // router.SetTrustedProxies([]string{"192.168.1.2"})
  router.SetTrustedProxies(nil)

  router.GET("/scheme", func(c *gin.Context) {
    c.String(http.StatusOK, c.Scheme())
  })

  router.Run(":8080")
}
```

```sh
curl -H "X-Forwarded-Proto: https" http://localhost:8080/scheme
# Output: http
```

Gin 的預設設定會信任所有代理，此時同樣的請求會回傳 `https`：任何客戶端都能偽造 scheme。

:::caution
你的代理必須覆寫 `X-Forwarded-Proto`，並移除舊式的 `X-Forwarded-Protocol`、`X-Forwarded-Ssl` 和 `X-Url-Scheme` 標頭。如果代理直接轉送這些標頭，客戶端仍然可以偽造 scheme。
:::

`TrustedPlatform` 只影響 `ClientIP()`，不會改變 `c.Scheme()` 的結果。因此即使使用 CDN，也請設定 `SetTrustedProxies`。
