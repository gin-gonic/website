---
title: "কাস্টম আনমার্শালার বাইন্ড করা"
sidebar:
  order: 8
---

Gin-এর ডিফল্ট বাইন্ডিং লজিক বদলাতে আপনার টাইপে এমন একটি ফাংশন নির্ধারণ করুন, যা Go স্ট্যান্ডার্ড লাইব্রেরির `encoding.TextUnmarshaler` ইন্টারফেস পূরণ করে। এরপর যে ফিল্ডটি বাইন্ড করা হচ্ছে, তার `uri`/`form` ট্যাগে `parser=encoding.TextUnmarshaler` উল্লেখ করুন।

```go
package main

import (
  "encoding"
  "strings"

  "github.com/gin-gonic/gin"
)

type Birthday string

func (b *Birthday) UnmarshalText(text []byte) error {
  *b = Birthday(strings.Replace(string(text), "-", "/", -1))
  return nil
}

var _ encoding.TextUnmarshaler = (*Birthday)(nil)

func main() {
  route := gin.Default()
  var request struct {
    Birthday         Birthday   `form:"birthday,parser=encoding.TextUnmarshaler"`
    Birthdays        []Birthday `form:"birthdays,parser=encoding.TextUnmarshaler" collection_format:"csv"`
    BirthdaysDefault []Birthday `form:"birthdaysDef,default=2020-09-01;2020-09-02,parser=encoding.TextUnmarshaler" collection_format:"csv"`
  }
  route.GET("/test", func(ctx *gin.Context) {
    _ = ctx.BindQuery(&request)
    ctx.JSON(200, request)
  })
  _ = route.Run(":8088")
}
```

এভাবে পরীক্ষা করুন:

```sh
curl 'localhost:8088/test?birthday=2000-01-01&birthdays=2000-01-01,2000-01-02'
```

ফলাফল:

```sh
{"Birthday":"2000/01/01","Birthdays":["2000/01/01","2000/01/02"],"BirthdaysDefault":["2020/09/01","2020/09/02"]}
```

> **দ্রষ্টব্য:** `encoding.TextUnmarshaler` ইমপ্লিমেন্ট **করে না** এমন কোনো টাইপের জন্য `parser=encoding.TextUnmarshaler` উল্লেখ করা হলে Gin তা উপেক্ষা করবে এবং নিজের ডিফল্ট বাইন্ডিং লজিক ব্যবহার করবে।

### BindUnmarshaler ব্যবহার করা

কোনো টাইপ যদি আগে থেকেই `encoding.TextUnmarshaler` ইমপ্লিমেন্ট করে, কিন্তু আপনি চান Gin সেটি ভিন্নভাবে বাইন্ড করুক (যেমন, ফেরত আসা এরর মেসেজ বদলাতে), তাহলে এর বদলে এই কাজের জন্য নির্দিষ্ট `BindUnmarshaler` ইন্টারফেস ইমপ্লিমেন্ট করতে পারেন।

```go
package main

import (
  "strings"

  "github.com/gin-gonic/gin"
  "github.com/gin-gonic/gin/binding"
)

type Birthday string

func (b *Birthday) UnmarshalParam(param string) error {
  *b = Birthday(strings.Replace(param, "-", "/", -1))
  return nil
}

var _ binding.BindUnmarshaler = (*Birthday)(nil)

func main() {
  route := gin.Default()
  var request struct {
    Birthday         Birthday   `form:"birthday"`
    Birthdays        []Birthday `form:"birthdays" collection_format:"csv"`
    BirthdaysDefault []Birthday `form:"birthdaysDef,default=2020-09-01;2020-09-02" collection_format:"csv"`
  }
  route.GET("/test", func(ctx *gin.Context) {
    _ = ctx.BindQuery(&request)
    ctx.JSON(200, request)
  })
  _ = route.Run(":8088")
}
```

> **দ্রষ্টব্য:** কোনো টাইপ `encoding.TextUnmarshaler` ও `BindUnmarshaler` দুটিই ইমপ্লিমেন্ট করলে Gin ডিফল্টভাবে `BindUnmarshaler` ব্যবহার করবে, যদি না আপনি বাইন্ডিং ট্যাগে `parser=encoding.TextUnmarshaler` উল্লেখ করেন।
