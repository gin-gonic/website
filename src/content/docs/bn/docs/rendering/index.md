---
title: "রেন্ডারিং"
sidebar:
  order: 0
---

Gin JSON, XML, YAML, ProtoBuf, HTML-সহ নানা ফরম্যাটে রেসপন্স রেন্ডার করতে পারে। সব রেন্ডারিং মেথডের ব্যবহার একই রকম: `*gin.Context`-এর একটি মেথডে HTTP স্ট্যাটাস কোড ও সিরিয়ালাইজ করার ডেটা দিয়ে কল করুন। Content-Type হেডার, সিরিয়ালাইজেশন ও রেসপন্স লেখার কাজ Gin স্বয়ংক্রিয়ভাবে করে।

```go
// All rendering methods share this pattern:
c.JSON(http.StatusOK, data)   // application/json
c.XML(http.StatusOK, data)    // application/xml
c.YAML(http.StatusOK, data)   // application/x-yaml
c.TOML(http.StatusOK, data)   // application/toml
c.ProtoBuf(http.StatusOK, data) // application/x-protobuf
```

`Accept` হেডার বা একটি কোয়েরি প্যারামিটার ব্যবহার করে একটি হ্যান্ডলার থেকেই একই ডেটা একাধিক ফরম্যাটে দিতে পারেন:

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/user", func(c *gin.Context) {
    user := gin.H{"name": "Lena", "role": "admin"}

    switch c.Query("format") {
    case "xml":
      c.XML(http.StatusOK, user)
    case "yaml":
      c.YAML(http.StatusOK, user)
    default:
      c.JSON(http.StatusOK, user)
    }
  })

  router.Run(":8080")
}
```

## এই বিভাগে

- [**XML/JSON/YAML/ProtoBuf রেন্ডারিং**](./rendering/) -- একাধিক ফরম্যাটে রেসপন্স রেন্ডার করুন, Content-Type স্বয়ংক্রিয়ভাবে সেট হয়
- [**SecureJSON**](./secure-json/) -- পুরোনো ব্রাউজারে JSON hijacking আক্রমণ ঠেকান
- [**JSONP**](./jsonp/) -- CORS ছাড়াই পুরোনো ক্লায়েন্টের ক্রস-ডোমেইন রিকোয়েস্ট সমর্থন করুন
- [**AsciiJSON**](./ascii-json/) -- নিরাপদে পাঠানোর জন্য ASCII-বহির্ভূত অক্ষর এস্কেপ করুন
- [**PureJSON**](./pure-json/) -- HTML অক্ষর এস্কেপ না করে JSON রেন্ডার করুন
- [**স্ট্যাটিক ফাইল পরিবেশন**](./serving-static-files/) -- স্ট্যাটিক ফাইলের ডিরেক্টরি সার্ভ করুন
- [**ফাইল থেকে ডেটা পরিবেশন**](./serving-data-from-file/) -- একক ফাইল, অ্যাটাচমেন্ট ও ডাউনলোড সার্ভ করুন
- [**রিডার থেকে ডেটা পরিবেশন**](./serving-data-from-reader/) -- যেকোনো `io.Reader` থেকে রেসপন্সে ডেটা স্ট্রিম করুন
- [**HTML রেন্ডারিং**](./html-rendering/) -- ডাইনামিক ডেটা দিয়ে HTML টেমপ্লেট রেন্ডার করুন
- [**একাধিক টেমপ্লেট**](./multiple-template/) -- একটি অ্যাপ্লিকেশনে একাধিক টেমপ্লেট সেট ব্যবহার করুন
- [**টেমপ্লেটসহ একক বাইনারি তৈরি**](./bind-single-binary-with-template/) -- কম্পাইল করা বাইনারির ভেতরে টেমপ্লেট এম্বেড করুন
- [**PDF রেন্ডারিং**](./pdf/) -- সঠিক Content-Type-সহ PDF ডেটা পাঠান (v1.13+)
