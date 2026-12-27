---
title: "URI বাইন্ড করা"
sidebar:
  order: 7
---

`ShouldBindUri` `uri` স্ট্রাক্ট ট্যাগ ব্যবহার করে URI-এর পাথ প্যারামিটার সরাসরি একটি স্ট্রাক্টে বাইন্ড করে। এর সঙ্গে `binding` ভ্যালিডেশন ট্যাগ ব্যবহার করলে একটিমাত্র কলেই পাথ প্যারামিটার ভ্যালিডেট করা যায় (যেমন, একটি বৈধ UUID বাধ্যতামূলক করা)।

আপনার রাউটে রিসোর্স ID বা স্লাগের মতো কাঠামোবদ্ধ ডেটা থাকলে এবং ব্যবহারের আগে তা ভ্যালিডেট ও টাইপ যাচাই করতে চাইলে এটি কাজে লাগে।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

type Person struct {
  ID   string `uri:"id" binding:"required,uuid"`
  Name string `uri:"name" binding:"required"`
}

func main() {
  route := gin.Default()

  route.GET("/:name/:id", func(c *gin.Context) {
    var person Person
    if err := c.ShouldBindUri(&person); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    c.JSON(http.StatusOK, gin.H{"name": person.Name, "uuid": person.ID})
  })

  route.Run(":8088")
}
```

## পরীক্ষা করুন

```sh
# Valid UUID -- binding succeeds
curl http://localhost:8088/thinkerou/987fbc97-4bed-5078-9f07-9141ba07c9f3
# Output: {"name":"thinkerou","uuid":"987fbc97-4bed-5078-9f07-9141ba07c9f3"}

# Invalid UUID -- binding fails with validation error
curl http://localhost:8088/thinkerou/not-uuid
# Output: {"error":"Key: 'Person.ID' Error:Field validation for 'ID' failed on the 'uuid' tag"}
```

:::note
`uri` স্ট্রাক্ট ট্যাগের নামটি রাউটের সংজ্ঞায় থাকা প্যারামিটারের নামের সঙ্গে মিলতে হবে। যেমন, রাউটের `:id`-এর জন্য স্ট্রাক্টে `uri:"id"` থাকতে হবে।
:::

## আরও দেখুন

- [পাথের প্যারামিটার](/bn/docs/routing/param-in-path/)
- [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/)
