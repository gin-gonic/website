---
title: "HTTP2 সার্ভার পুশ"
sidebar:
  order: 6
---

> **দ্রষ্টব্য:** প্রধান ব্রাউজারগুলোতে HTTP/2 Server Push এখন অপ্রচলিত (Chrome 2022 সালে এর সমর্থন সরিয়ে দিয়েছে)। এর বদলে `103 Early Hints` বা `<link rel="preload">` ব্যবহারের কথা বিবেচনা করুন। এই উদাহরণটি শুধু রেফারেন্স হিসেবে রাখা হয়েছে।

http.Pusher শুধু **go1.8+** সংস্করণে সমর্থিত। বিস্তারিত তথ্যের জন্য [golang ব্লগ](https://blog.golang.org/h2push) দেখুন।

```go
package main

import (
  "html/template"
  "log"

  "github.com/gin-gonic/gin"
)

var html = template.Must(template.New("https").Parse(`
<html>
<head>
  <title>Https Test</title>
  <script src="/assets/app.js"></script>
</head>
<body>
  <h1 style="color:red;">Welcome, Ginner!</h1>
</body>
</html>
`))

func main() {
  router := gin.Default()
  router.Static("/assets", "./assets")
  router.SetHTMLTemplate(html)

  router.GET("/", func(c *gin.Context) {
    if pusher := c.Writer.Pusher(); pusher != nil {
      // use pusher.Push() to do server push
      if err := pusher.Push("/assets/app.js", nil); err != nil {
        log.Printf("Failed to push: %v", err)
      }
    }
    c.HTML(200, "https", gin.H{
      "status": "success",
    })
  })

  // Listen and Serve in https://127.0.0.1:8080
  router.RunTLS(":8080", "./testdata/server.pem", "./testdata/server.key")
}
```
