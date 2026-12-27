---
title: "HTML চেকবক্স বাইন্ড করা"
sidebar:
  order: 10
---

একই `name` অ্যাট্রিবিউটের একাধিক HTML চেকবক্সে টিক দিলে একাধিক মান জমা পড়ে। Gin এই মানগুলো সরাসরি আপনার স্ট্রাক্টের `[]string` স্লাইসে বাইন্ড করতে পারে। এজন্য `form` স্ট্রাক্ট ট্যাগে HTML-এর নামের সঙ্গে মিলিয়ে `[]` সাফিক্স দিন।

যেসব ফর্মে ব্যবহারকারী এক বা একাধিক অপশন বেছে নেন, সেখানে এটি কাজে লাগে। যেমন রং বাছাই, অনুমতি নির্বাচন বা একাধিক অপশনের ফিল্টার।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

type myForm struct {
  Colors []string `form:"colors[]"`
}

func main() {
  router := gin.Default()

  router.LoadHTMLGlob("templates/*")

  router.GET("/", func(c *gin.Context) {
    c.HTML(http.StatusOK, "form.html", nil)
  })

  router.POST("/", func(c *gin.Context) {
    var fakeForm myForm
    if err := c.ShouldBind(&fakeForm); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    c.JSON(http.StatusOK, gin.H{"color": fakeForm.Colors})
  })

  router.Run(":8080")
}
```

সংশ্লিষ্ট HTML ফর্ম (`templates/form.html`):

```html
<form action="/" method="POST">
    <p>Check some colors</p>
    <label for="red">Red</label>
    <input type="checkbox" name="colors[]" value="red" id="red">
    <label for="green">Green</label>
    <input type="checkbox" name="colors[]" value="green" id="green">
    <label for="blue">Blue</label>
    <input type="checkbox" name="colors[]" value="blue" id="blue">
    <input type="submit">
</form>
```

## পরীক্ষা করুন

```sh
# Select all three colors
curl -X POST http://localhost:8080/ \
  -d "colors[]=red&colors[]=green&colors[]=blue"
# Output: {"color":["red","green","blue"]}

# Select only one color
curl -X POST http://localhost:8080/ \
  -d "colors[]=green"
# Output: {"color":["green"]}

# No checkboxes selected -- slice is empty
curl -X POST http://localhost:8080/
# Output: {"color":[]}
```

:::tip
`colors[]`-এর `[]` সাফিক্স HTML-এর একটি প্রচলিত রীতি, Go-এর কোনো বাধ্যবাধকতা নয়। স্ট্রাক্ট ট্যাগ অবশ্যই HTML-এর `name` অ্যাট্রিবিউটের সঙ্গে হুবহু মিলতে হবে। আপনার HTML-এ `name="colors"` (ব্র্যাকেট ছাড়া) থাকলে স্ট্রাক্ট ট্যাগ হবে `form:"colors"`।
:::

## আরও দেখুন

- [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/)
- [Multipart/Urlencoded বাইন্ডিং](/bn/docs/binding/multipart-urlencoded-binding/)
