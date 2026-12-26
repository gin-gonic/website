---
title: "validateFn 규칙 없이 빌드"
sidebar:
  order: 3
---

Gin은 [validator](https://github.com/go-playground/validator)로 요청을 검증합니다. `validateFn` 규칙은 런타임에만 알 수 있는 이름으로 메서드를 호출하므로, Go 링커는 아무도 사용하지 않는 것까지 포함해 내보낸 모든 메서드를 바이너리에 유지해야 합니다.

이 규칙을 사용하지 않는다면 `validator_novalidatefn` 빌드 태그(v1.13+)로 제외하여 더 작은 바이너리를 얻을 수 있습니다.

## validateFn 없이 빌드하기

`go build`에 `validator_novalidatefn` 태그를 전달하세요:

```sh
go build -tags=validator_novalidatefn .
```

`nomsgpack`과 함께 사용하면 크기를 더 줄일 수 있습니다:

```sh
go build -tags=validator_novalidatefn,nomsgpack .
```

Gin 문서에 따르면 첫 번째 명령은 `ShouldBindJSON`을 호출하는 작은 앱의 크기를 4분의 1 이상 줄이고, 두 태그를 함께 사용하면 원래 크기의 절반 미만이 됩니다. 실제 절감량은 애플리케이션의 다른 의존성에 따라 달라집니다.

## 변경 사항

다른 유효성 검사 규칙은 모두 이전과 같이 동작하며, `validateFn` 규칙만 영향을 받습니다. 다음 코드는 표준 빌드에서는 동작하지만, `validator_novalidatefn`으로 빌드하면 유효성 검사 시 패닉이 발생합니다:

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
  // Status.Validate를 호출합니다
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
코드에서 `validateFn`을 사용하더라도 빌드는 성공합니다. 패닉은 규칙이 실행될 때만 발생하며, Gin의 Recovery 미들웨어가 이를 `500` 응답으로 바꿉니다. 이 태그를 사용하기 전에 코드와 의존성에서 `validateFn`을 검색하세요.
:::

## 결과 확인

```sh
# 표준 빌드
go build -o gin-app .
ls -lh gin-app

# validateFn 없이 빌드
go build -tags=validator_novalidatefn -o gin-app-novalidatefn .
ls -lh gin-app-novalidatefn
```

자세한 배경은 [validator 풀 리퀘스트](https://github.com/go-playground/validator/pull/1542)를 참조하세요.

## 참고

- [MsgPack 없이 빌드](/ko-kr/docs/build-tags/nomsgpack/)
- [모델 바인딩 및 유효성 검사](/ko-kr/docs/binding/binding-and-validation/)
