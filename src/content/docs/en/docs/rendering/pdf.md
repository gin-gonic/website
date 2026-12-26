---
title: "PDF rendering"
sidebar:
  order: 12
---

`c.PDF()` (v1.13+) writes PDF data to the response and sets the `Content-Type` to `application/pdf`. It takes the complete document as a `[]byte`, for example from a PDF library or a file. Gin does not generate the PDF itself.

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

Browsers usually display a PDF response directly. To make them download it, set the `Content-Disposition` header to `attachment` before you call `c.PDF()`.

## Test it

Put a PDF file named `report.pdf` in the directory where you run the program, then check the response headers:

```sh
curl -s -o /dev/null -D - http://localhost:8080/report
# Output includes: Content-Type: application/pdf

curl -s -o /dev/null -D - http://localhost:8080/report/download
# Output includes: Content-Disposition: attachment; filename="report.pdf"
# Output includes: Content-Type: application/pdf
```

:::note
`c.PDF()` needs the whole document in memory. For large files, use `c.File()`, `c.FileAttachment()`, or `c.DataFromReader()` instead.
:::

## See also

- [Serving data from file](/en/docs/rendering/serving-data-from-file/)
- [Serving data from reader](/en/docs/rendering/serving-data-from-reader/)
