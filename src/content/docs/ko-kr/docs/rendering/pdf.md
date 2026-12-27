---
title: "PDF 렌더링"
sidebar:
  order: 12
---

`c.PDF()`(v1.13+)는 PDF 데이터를 응답에 쓰고 `Content-Type`을 `application/pdf`로 설정합니다. PDF 라이브러리나 파일 등에서 얻은 전체 문서를 `[]byte`로 받습니다. Gin이 PDF를 직접 생성하지는 않습니다.

```go
package main

import (
  "net/http"
  "os"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  // 브라우저에서 PDF를 표시합니다
  router.GET("/report", func(c *gin.Context) {
    data, err := os.ReadFile("report.pdf")
    if err != nil {
      c.JSON(http.StatusInternalServerError, gin.H{"error": "cannot read report"})
      return
    }

    c.PDF(http.StatusOK, data)
  })

  // PDF를 파일로 다운로드합니다
  router.GET("/report/download", func(c *gin.Context) {
    data, err := os.ReadFile("report.pdf")
    if err != nil {
      c.JSON(http.StatusInternalServerError, gin.H{"error": "cannot read report"})
      return
    }

    c.Header("Content-Disposition", `attachment; filename="report.pdf"`)
    c.PDF(http.StatusOK, data)
  })

  router.Run(":8080")
}
```

브라우저는 보통 PDF 응답을 바로 표시합니다. 다운로드하게 하려면 `c.PDF()`를 호출하기 전에 `Content-Disposition` 헤더를 `attachment`로 설정하세요.

## 테스트

프로그램을 실행하는 디렉터리에 `report.pdf`라는 PDF 파일을 두고 응답 헤더를 확인하세요:

```sh
curl -s -o /dev/null -D - http://localhost:8080/report
# 출력에 포함되는 내용: Content-Type: application/pdf

curl -s -o /dev/null -D - http://localhost:8080/report/download
# 출력에 포함되는 내용: Content-Disposition: attachment; filename="report.pdf"
# 출력에 포함되는 내용: Content-Type: application/pdf
```

:::note
`c.PDF()`는 전체 문서를 메모리에 올려야 합니다. 큰 파일에는 `c.File()`, `c.FileAttachment()` 또는 `c.DataFromReader()`를 사용하세요.
:::

## 참고

- [파일에서 데이터 서빙](/ko-kr/docs/rendering/serving-data-from-file/)
- [리더에서 데이터 서빙](/ko-kr/docs/rendering/serving-data-from-reader/)
