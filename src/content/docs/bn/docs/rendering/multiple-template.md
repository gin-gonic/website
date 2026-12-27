---
title: "একাধিক টেমপ্লেট"
sidebar:
  order: 10
---

Gin ডিফল্টভাবে কেবল একটি `html.Template` ব্যবহারের সুযোগ দেয়। `block template`-এর মতো ফিচার ব্যবহার করতে [multitemplate](https://github.com/gin-contrib/multitemplate) দেখুন।

```go
package main

import (
  "github.com/gin-contrib/multitemplate"
  "github.com/gin-gonic/gin"
)

func createMyRender() multitemplate.Renderer {
  r := multitemplate.NewRenderer()
  r.AddFromFiles("index", "templates/base.html", "templates/index.html")
  r.AddFromFiles("article", "templates/base.html", "templates/article.html")
  return r
}

func main() {
  router := gin.Default()
  router.HTMLRender = createMyRender()

  router.GET("/", func(c *gin.Context) {
    c.HTML(200, "index", gin.H{"title": "Home"})
  })
  router.GET("/article", func(c *gin.Context) {
    c.HTML(200, "article", gin.H{"title": "Article"})
  })

  router.Run(":8080")
}
```
