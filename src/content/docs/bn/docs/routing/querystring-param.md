---
title: "কোয়েরি স্ট্রিং প্যারামিটার"
sidebar:
  order: 3
---

কোয়েরি স্ট্রিং প্যারামিটার হলো URL-এ `?`-এর পরে থাকা কী-ভ্যালু জোড়া (যেমন `/search?q=gin&page=2`)। এগুলো পড়ার জন্য Gin-এ দুটি মেথড আছে:

- `c.Query("key")` কোয়েরি প্যারামিটারের মান ফেরত দেয়, আর কী না থাকলে **খালি স্ট্রিং** ফেরত দেয়।
- `c.DefaultQuery("key", "default")` মানটি ফেরত দেয়, আর কী না থাকলে নির্ধারিত **ডিফল্ট মান** ফেরত দেয়।

দুটি মেথডই কম বয়লারপ্লেট কোডে `c.Request.URL.Query()` ব্যবহার করার সংক্ষিপ্ত উপায়।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  // Query string parameters are parsed using the existing underlying request object.
  // The request responds to a url matching:  /welcome?firstname=Jane&lastname=Doe
  router.GET("/welcome", func(c *gin.Context) {
    firstname := c.DefaultQuery("firstname", "Guest")
    lastname := c.Query("lastname") // shortcut for c.Request.URL.Query().Get("lastname")

    c.String(http.StatusOK, "Hello %s %s", firstname, lastname)
  })
  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# Both parameters provided
curl "http://localhost:8080/welcome?firstname=Jane&lastname=Doe"
# Output: Hello Jane Doe

# Missing firstname -- uses default value "Guest"
curl "http://localhost:8080/welcome?lastname=Doe"
# Output: Hello Guest Doe

# No parameters at all
curl "http://localhost:8080/welcome"
# Output: Hello Guest
```

## আরও দেখুন

- [পাথের প্যারামিটার](/bn/docs/routing/param-in-path/)
