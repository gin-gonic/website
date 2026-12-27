---
title: "커스텀 HTTP 설정"
sidebar:
  order: 1
---

기본적으로 `router.Run()`은 기본 HTTP 서버를 시작합니다. 프로덕션 환경에서는 타임아웃, 헤더 제한 또는 TLS 설정을 커스터마이즈해야 할 수 있습니다. 자체 `http.Server`를 생성하고 Gin 라우터를 `Handler`로 전달하여 이를 수행할 수 있습니다.

## 기본 사용법

Gin 라우터를 `http.ListenAndServe`에 직접 전달합니다:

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

## 커스텀 서버 설정

`http.Server` 구조체를 생성하여 읽기/쓰기 타임아웃 및 기타 옵션을 설정합니다:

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

## 헤더 읽기 타임아웃 (v1.13+)

서버가 요청 헤더를 기다리는 시간만 제한하면 된다면 `http.Server`를 직접 만들 필요가 없습니다. `Engine.ReadHeaderTimeout`을 설정하세요. 이 설정은 `Run`, `RunTLS`, `RunUnix`, `RunFd`, `RunListener`로 시작한 서버에 적용됩니다:

```go
router := gin.Default()
router.ReadHeaderTimeout = 5 * time.Second
router.Run(":8080")
```

기본값은 10초이며 Slowloris 공격을 방어합니다. 0 또는 음수 값도 기본값을 사용하므로 이 방법으로 타임아웃을 비활성화할 수 없습니다. Gin은 직접 만든 `http.Server`에는 이 설정을 적용하지 않습니다. 위 예제처럼 해당 서버의 `ReadHeaderTimeout` 필드를 설정하세요.

## 테스트

```sh
curl http://localhost:8080/ping
# Output: pong
```

## 참고

- [우아한 재시작 또는 중지](/ko-kr/docs/server-config/graceful-restart-or-stop/)
- [다중 서비스 실행](/ko-kr/docs/server-config/run-multiple-service/)
