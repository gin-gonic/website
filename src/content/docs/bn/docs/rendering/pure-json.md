---
title: "PureJSON"
sidebar:
  order: 5
---

সাধারণত Go-এর `json.Marshal` নিরাপত্তার জন্য বিশেষ HTML ক্যারেক্টারগুলোকে ইউনিকোড এস্কেপ সিকোয়েন্স দিয়ে প্রতিস্থাপন করে — যেমন `<` হয়ে যায় `\u003c`। HTML-এর ভেতরে JSON বসানোর সময় এতে সমস্যা নেই, কিন্তু আপনি যদি শুধু API তৈরি করেন, তাহলে ক্লায়েন্ট মূল ক্যারেক্টারগুলোই আশা করতে পারে।

`c.PureJSON` মূলত `json.Encoder`-কে `SetEscapeHTML(false)`-সহ ব্যবহার করে, তাই `<`, `>` ও `&`-এর মতো HTML ক্যারেক্টার এস্কেপ না হয়ে হুবহু রেন্ডার হয়।

আপনার API-এর ব্যবহারকারীরা এস্কেপ না করা মূল JSON আশা করলে `PureJSON` ব্যবহার করুন। রেসপন্সটি কোনো HTML পেজের ভেতরে বসানোর সম্ভাবনা থাকলে সাধারণ `JSON` ব্যবহার করুন।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  // Standard JSON -- escapes HTML characters
  router.GET("/json", func(c *gin.Context) {
    c.JSON(http.StatusOK, gin.H{
      "html": "<b>Hello, world!</b>",
    })
  })

  // PureJSON -- serves literal characters
  router.GET("/purejson", func(c *gin.Context) {
    c.PureJSON(http.StatusOK, gin.H{
      "html": "<b>Hello, world!</b>",
    })
  })

  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# Standard JSON -- HTML characters are escaped
curl http://localhost:8080/json
# Output: {"html":"\u003cb\u003eHello, world!\u003c/b\u003e"}

# PureJSON -- HTML characters are literal
curl http://localhost:8080/purejson
# Output: {"html":"<b>Hello, world!</b>"}
```

:::tip
Gin-এ `c.AbortWithStatusPureJSON`-ও (v1.11+) আছে, যা মিডলওয়্যার চেইন থামিয়ে এস্কেপ না করা JSON ফেরত দেয় — অথেনটিকেশন বা ভ্যালিডেশন মিডলওয়্যারে এটি কাজে লাগে।
:::

## আরও দেখুন

- [AsciiJSON](/bn/docs/rendering/ascii-json/)
- [SecureJSON](/bn/docs/rendering/secure-json/)
- [রেন্ডারিং](/bn/docs/rendering/rendering/)
