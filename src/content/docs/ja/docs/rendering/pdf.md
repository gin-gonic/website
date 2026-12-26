---
title: "PDFレンダリング"
sidebar:
  order: 12
---

`c.PDF()`（v1.13+）は、PDFデータをレスポンスに書き込み、`Content-Type`を`application/pdf`に設定します。PDFライブラリやファイルなどから取得した完全なドキュメントを`[]byte`で受け取ります。Gin自体はPDFを生成しません。

```go
package main

import (
  "net/http"
  "os"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  // ブラウザでPDFを表示する
  router.GET("/report", func(c *gin.Context) {
    data, err := os.ReadFile("report.pdf")
    if err != nil {
      c.JSON(http.StatusInternalServerError, gin.H{"error": "cannot read report"})
      return
    }

    c.PDF(http.StatusOK, data)
  })

  // PDFをファイルとしてダウンロードする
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

ブラウザは通常、PDFレスポンスをそのまま表示します。ダウンロードさせるには、`c.PDF()`を呼び出す前に`Content-Disposition`ヘッダーを`attachment`に設定します。

## テスト

プログラムを実行するディレクトリに`report.pdf`という名前のPDFファイルを置き、レスポンスヘッダーを確認します：

```sh
curl -s -o /dev/null -D - http://localhost:8080/report
# 出力に含まれる内容: Content-Type: application/pdf

curl -s -o /dev/null -D - http://localhost:8080/report/download
# 出力に含まれる内容: Content-Disposition: attachment; filename="report.pdf"
# 出力に含まれる内容: Content-Type: application/pdf
```

:::note
`c.PDF()`では、ドキュメント全体をメモリに読み込む必要があります。大きなファイルには、代わりに`c.File()`、`c.FileAttachment()`、または`c.DataFromReader()`を使用してください。
:::

## 関連項目

- [ファイルからのデータ配信](/ja/docs/rendering/serving-data-from-file/)
- [リーダーからのデータ配信](/ja/docs/rendering/serving-data-from-reader/)
