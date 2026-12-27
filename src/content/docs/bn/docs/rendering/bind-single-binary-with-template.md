---
title: "টেমপ্লেটসহ একক বাইনারি বিল্ড করা"
sidebar:
  order: 11
---
## `//go:embed` ব্যবহার (প্রস্তাবিত)

Go 1.16 থেকে স্ট্যান্ডার্ড লাইব্রেরিতে `//go:embed` নির্দেশনা দিয়ে সরাসরি বাইনারিতে ফাইল এমবেড করা যায়। তৃতীয় পক্ষের কোনো ডিপেন্ডেন্সি লাগে না।

```go
package main

import (
  "embed"
  "html/template"
  "net/http"

  "github.com/gin-gonic/gin"
)

//go:embed templates/*
var templateFS embed.FS

func main() {
  router := gin.Default()

  t := template.Must(template.ParseFS(templateFS, "templates/*.tmpl"))
  router.SetHTMLTemplate(t)

  router.GET("/", func(c *gin.Context) {
    c.HTML(http.StatusOK, "index.tmpl", nil)
  })

  router.Run(":8080")
}
```

## তৃতীয় পক্ষের প্যাকেজ ব্যবহার

বাইনারিতে টেমপ্লেট এমবেড করতে আপনি [go-assets](https://github.com/jessevdk/go-assets)-এর মতো তৃতীয় পক্ষের প্যাকেজও ব্যবহার করতে পারেন।

```go
func main() {
  router := gin.New()

  t, err := loadTemplate()
  if err != nil {
    panic(err)
  }
  router.SetHTMLTemplate(t)

  router.GET("/", func(c *gin.Context) {
    c.HTML(http.StatusOK, "/html/index.tmpl", nil)
  })
  router.Run(":8080")
}

// loadTemplate loads templates embedded by go-assets-builder
func loadTemplate() (*template.Template, error) {
  t := template.New("")
  for name, file := range Assets.Files {
    if file.IsDir() || !strings.HasSuffix(name, ".tmpl") {
      continue
    }
    h, err := io.ReadAll(file)
    if err != nil {
      return nil, err
    }
    t, err = t.New(name).Parse(string(h))
    if err != nil {
      return nil, err
    }
  }
  return t, nil
}
```

সম্পূর্ণ উদাহরণ দেখুন [assets-in-binary](https://github.com/gin-gonic/examples/tree/master/assets-in-binary) ডিরেক্টরিতে।
