---
title: "PDF 渲染"
sidebar:
  order: 12
---

`c.PDF()`（v1.13+）會將 PDF 資料寫入回應，並將 `Content-Type` 設為 `application/pdf`。它接收以 `[]byte` 表示的完整文件，例如來自 PDF 函式庫或檔案的內容。Gin 本身不會產生 PDF。

```go
package main

import (
  "net/http"
  "os"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  // Display the PDF in the browser
  router.GET("/report", func(c *gin.Context) {
    data, err := os.ReadFile("report.pdf")
    if err != nil {
      c.JSON(http.StatusInternalServerError, gin.H{"error": "cannot read report"})
      return
    }

    c.PDF(http.StatusOK, data)
  })

  // Download the PDF as a file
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

瀏覽器通常會直接顯示 PDF 回應。若要讓瀏覽器下載檔案，請在呼叫 `c.PDF()` 之前，將 `Content-Disposition` 標頭設為 `attachment`。

## 測試

在執行程式的目錄中放一個名為 `report.pdf` 的 PDF 檔案，然後檢查回應標頭：

```sh
curl -s -o /dev/null -D - http://localhost:8080/report
# Output includes: Content-Type: application/pdf

curl -s -o /dev/null -D - http://localhost:8080/report/download
# Output includes: Content-Disposition: attachment; filename="report.pdf"
# Output includes: Content-Type: application/pdf
```

:::note
`c.PDF()` 需要將整份文件載入記憶體。對於大型檔案，請改用 `c.File()`、`c.FileAttachment()` 或 `c.DataFromReader()`。
:::

## 另請參閱

- [從檔案提供資料](/zh-tw/docs/rendering/serving-data-from-file/)
- [從 reader 提供資料](/zh-tw/docs/rendering/serving-data-from-reader/)
