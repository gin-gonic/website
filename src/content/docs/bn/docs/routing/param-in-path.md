---
title: "পাথের প্যারামিটার"
sidebar:
  order: 2
---

Gin দুই ধরনের পাথ প্যারামিটার সমর্থন করে, যা দিয়ে সরাসরি URL থেকে মান নেওয়া যায়:

- **`:name`** — পাথের একটি মাত্র অংশের সঙ্গে মেলে। যেমন, `/user/:name` মেলে `/user/john`-এর সঙ্গে, কিন্তু `/user/` বা `/user`-এর সঙ্গে মেলে **না**।
- **`*action`** — প্রিফিক্সের পরের সবকিছুর সঙ্গে মেলে, স্ল্যাশসহ। যেমন, `/user/:name/*action` মেলে `/user/john/send` ও `/user/john/`-এর সঙ্গে। পাওয়া মানে শুরুর `/`-ও থাকে।

হ্যান্ডলারের ভেতরে পাথ প্যারামিটারের মান পেতে `c.Param("name")` ব্যবহার করুন।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  // This handler will match /user/john but will not match /user/ or /user
  router.GET("/user/:name", func(c *gin.Context) {
    name := c.Param("name")
    c.String(http.StatusOK, "Hello %s", name)
  })

  // However, this one will match /user/john/ and also /user/john/send
  // If no other routers match /user/john, it will redirect to /user/john/
  router.GET("/user/:name/*action", func(c *gin.Context) {
    name := c.Param("name")
    action := c.Param("action")
    message := name + " is " + action
    c.String(http.StatusOK, message)
  })

  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# Single parameter -- matches :name
curl http://localhost:8080/user/john
# Output: Hello john

# Wildcard parameter -- matches :name and *action
curl http://localhost:8080/user/john/send
# Output: john is /send

# Trailing slash is captured by the wildcard
curl http://localhost:8080/user/john/
# Output: john is /
```

:::note
ওয়াইল্ডকার্ড `*action`-এর মানে সবসময় শুরুর `/` থাকে। উপরের উদাহরণে `c.Param("action")` ফেরত দেয় `/send`, `send` নয়।
:::

:::caution
পাথের একই অবস্থানে থাকা ওয়াইল্ডকার্ডের নাম একই হতে হবে। যেমন, `/user/:name` ও `/user/:id/profile` দুটোই রেজিস্টার করলে Gin চালু হওয়ার সময় প্যানিক করে। একই নাম ব্যবহার করা রাউট, যেমন `/user/:name` ও `/user/:name/*action`, একসঙ্গে কাজ করে।
:::

## আরও দেখুন

- [কোয়েরি স্ট্রিং প্যারামিটার](/bn/docs/routing/querystring-param/)
- [কোয়েরি ও পোস্ট ফর্ম](/bn/docs/routing/query-and-post-form/)
