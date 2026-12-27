---
title: "বাইন্ডিং"
sidebar:
  order: 0
---

Gin-এ একটি শক্তিশালী বাইন্ডিং ব্যবস্থা রয়েছে, যা রিকোয়েস্টের ডেটা পার্স করে Go স্ট্রাক্টে বসায় এবং স্বয়ংক্রিয়ভাবে ভ্যালিডেট করে। নিজে `c.PostForm()` কল করা বা `c.Request.Body` পড়ার বদলে আপনি ট্যাগসহ একটি স্ট্রাক্ট নির্ধারণ করবেন, বাকি কাজ Gin করবে।

## Bind বনাম ShouldBind

Gin-এ বাইন্ডিং মেথডের দুটি পরিবার রয়েছে:

| মেথড | এরর হলে | কখন ব্যবহার করবেন |
|--------|----------|----------|
| `c.Bind`, `c.BindJSON` ইত্যাদি | স্বয়ংক্রিয়ভাবে `c.AbortWithError(400, err)` কল করে | এরর রেসপন্সের দায়িত্ব Gin-কে দিতে চাইলে |
| `c.ShouldBind`, `c.ShouldBindJSON` ইত্যাদি | এররটি ফেরত দেয়, যাতে আপনি তা সামলাতে পারেন | কাস্টম এরর রেসপন্স দিতে চাইলে |

বেশির ভাগ ক্ষেত্রে এরর হ্যান্ডলিংয়ে বেশি নিয়ন্ত্রণ পেতে **`ShouldBind` ব্যবহার করাই ভালো**।

## সংক্ষিপ্ত উদাহরণ

```go
type LoginForm struct {
  User     string `form:"user" binding:"required"`
  Password string `form:"password" binding:"required"`
}

func main() {
  router := gin.Default()

  router.POST("/login", func(c *gin.Context) {
    var form LoginForm
    // ShouldBind checks Content-Type to select a binding engine automatically
    if err := c.ShouldBind(&form); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    c.JSON(http.StatusOK, gin.H{"status": "logged in"})
  })

  router.Run(":8080")
}
```

## সমর্থিত ফরম্যাট

Gin অনেক উৎস থেকে ডেটা বাইন্ড করতে পারে: **JSON**, **XML**, **YAML**, **TOML**, **ফর্ম ডেটা** (URL-encoded ও multipart), **কোয়েরি স্ট্রিং**, **URI প্যারামিটার** এবং **হেডার**। ফিল্ড ম্যাপ করতে উপযুক্ত স্ট্রাক্ট ট্যাগ (`json`, `xml`, `yaml`, `form`, `uri`, `header`) ব্যবহার করুন। ভ্যালিডেশনের নিয়ম `binding` ট্যাগে লেখা হয় এবং এতে [go-playground/validator](https://github.com/go-playground/validator)-এর সিনট্যাক্স ব্যবহৃত হয়।

## এই বিভাগে

- [**মডেল বাইন্ডিং ও ভ্যালিডেশন**](./binding-and-validation/) -- বাইন্ডিংয়ের মূল ধারণা ও ভ্যালিডেশনের নিয়ম
- [**কাস্টম ভ্যালিডেটর**](./custom-validators/) -- নিজের ভ্যালিডেশন ফাংশন রেজিস্টার করুন
- [**কোয়েরি স্ট্রিং বা POST ডেটা বাইন্ড করা**](./bind-query-or-post/) -- কোয়েরি স্ট্রিং ও ফর্ম বডি থেকে বাইন্ড করুন
- [**URI বাইন্ড করা**](./bind-uri/) -- পাথ প্যারামিটার স্ট্রাক্টে বাইন্ড করুন
- [**হেডার বাইন্ড করা**](./bind-header/) -- HTTP হেডার স্ট্রাক্টে বাইন্ড করুন
- [**ডিফল্ট মান**](./bind-default-values/) -- অনুপস্থিত ফিল্ডের জন্য বিকল্প মান নির্ধারণ করুন
- [**কালেকশন ফরম্যাট**](./collection-format-for-arrays/) -- অ্যারে কোয়েরি প্যারামিটার সামলান
- [**কাস্টম আনমার্শালার**](./bind-custom-unmarshaler/) -- কাস্টম ডিসিরিয়ালাইজেশন লজিক লিখুন
- [**HTML চেকবক্স বাইন্ড করা**](./bind-html-checkbox/) -- ফর্মের চেকবক্স ইনপুট সামলান
- [**Multipart/urlencoded বাইন্ডিং**](./multipart-urlencoded-binding/) -- multipart ফর্ম ডেটা বাইন্ড করুন
- [**কাস্টম স্ট্রাক্ট ট্যাগ**](./bind-form-data-custom-struct-tag/) -- ফিল্ড ম্যাপিংয়ে কাস্টম স্ট্রাক্ট ট্যাগ ব্যবহার করুন
- [**রিকোয়েস্ট বডি বিভিন্ন স্ট্রাক্টে বাইন্ড করার চেষ্টা**](./bind-body-into-different-structs/) -- রিকোয়েস্ট বডি একাধিকবার পার্স করুন
