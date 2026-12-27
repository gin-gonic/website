---
title: "QUERY 메서드 사용"
sidebar:
  order: 11
---

`QUERY`는 [RFC 10008](https://www.rfc-editor.org/info/rfc10008/)에 정의된 안전하고 멱등적인 HTTP 메서드입니다. `GET`과 달리 쿼리를 요청 바디에 담습니다. Gin은 `router.QUERY`로 이 메서드를 지원합니다 (v1.13+).

쿼리가 URL에 담기에는 너무 길거나 구조가 복잡하지만, 요청이 데이터를 읽기만 하므로 `POST`를 쓰면 오해를 줄 수 있을 때 사용하세요. `ShouldBind`는 `Content-Type` 헤더에 따라 바인딩을 선택하므로, 같은 핸들러가 JSON과 URL 인코딩 바디를 모두 받을 수 있습니다.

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
    // Content-Type에 따라 json 또는 form 태그를 사용합니다
    if err := c.ShouldBind(&query); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }

    c.JSON(http.StatusOK, gin.H{"term": query.Term, "limit": query.Limit})
  })

  router.Run(":8080")
}
```

## 테스트

```sh
# JSON 바디
curl -X QUERY http://localhost:8080/search \
  -H "Content-Type: application/json" \
  -d '{"term":"gin","limit":10}'
# 출력: {"limit":10,"term":"gin"}

# URL 인코딩 바디
curl -X QUERY http://localhost:8080/search \
  -d "term=gin&limit=10"
# 출력: {"limit":10,"term":"gin"}
```

## `gin.MethodQuery` 상수

표준 라이브러리에는 아직 이 메서드의 상수가 없으므로 Gin이 `gin.MethodQuery`를 제공합니다. 테스트에서 요청을 만들 때처럼 메서드 이름이 필요한 곳에 사용하세요:

```go
body := strings.NewReader(`{"term":"gin"}`)
req := httptest.NewRequest(gin.MethodQuery, "/search", body)
req.Header.Set("Content-Type", "application/json")
```

## `Any`는 QUERY를 포함합니다

`router.Any`는 표준 HTTP 메서드와 함께 `QUERY`도 등록합니다. `QUERY`는 안전하고 멱등적인 메서드이므로, `Any`로 등록한 핸들러는 `QUERY` 요청을 처리할 때 상태를 변경하지 않아야 합니다.

:::caution
같은 경로에 `router.Any`와 `router.QUERY`를 모두 등록하면 `QUERY` 라우트가 이미 존재하므로 시작할 때 패닉이 발생합니다. `Any`를 사용하는 경로에 `QUERY`를 따로 추가하려면 필요한 메서드를 하나씩 등록하세요.
:::

## 인터페이스를 통해 QUERY 사용하기

`*gin.Engine`과 `*gin.RouterGroup`에는 `QUERY` 메서드가 있지만, `gin.IRoutes` 인터페이스에는 포함되어 있지 않습니다. `gin.IRoutes` 값만 있다면 먼저 `gin.IQueryRoutes`로 타입 단언하세요:

```go
func register(routes gin.IRoutes) {
  if q, ok := routes.(gin.IQueryRoutes); ok {
    q.QUERY("/search", searching)
  }
}
```

## 참고

- [HTTP 메서드 사용](/ko-kr/docs/routing/http-method/)
- [쿼리 문자열 또는 POST 데이터 바인딩](/ko-kr/docs/binding/bind-query-or-post/)
- [보안 모범 사례](/ko-kr/docs/middleware/security-guide/)
