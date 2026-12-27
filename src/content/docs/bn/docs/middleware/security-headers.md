---
title: "সিকিউরিটি হেডার"
sidebar:
  order: 9
---

সাধারণ নিরাপত্তা দুর্বলতা থেকে আপনার ওয়েব অ্যাপ্লিকেশনকে সুরক্ষিত রাখতে সিকিউরিটি হেডার ব্যবহার করা গুরুত্বপূর্ণ। এই উদাহরণে দেখানো হয়েছে কীভাবে আপনার Gin অ্যাপ্লিকেশনে সিকিউরিটি হেডার যোগ করবেন এবং কীভাবে Host Header Injection-সংক্রান্ত আক্রমণ (SSRF, Open Redirection) এড়াবেন।

### কোন হেডার কী থেকে সুরক্ষা দেয়

| হেডার | উদ্দেশ্য |
|--------|---------|
| `X-Content-Type-Options: nosniff` | MIME-type sniffing আক্রমণ প্রতিরোধ করে। এই হেডার না থাকলে ব্রাউজার কোনো ফাইলকে ঘোষিত কনটেন্ট টাইপের বদলে অন্য টাইপ হিসেবে ধরে নিতে পারে। ফলে আক্রমণকারী নিরীহ ফাইলের ছদ্মবেশে ক্ষতিকর স্ক্রিপ্ট চালাতে পারে (যেমন এমন একটি `.jpg` আপলোড করা, যা আসলে JavaScript)। |
| `X-Frame-Options: DENY` | পেজটিকে কোনো `<iframe>`-এর ভেতরে লোড হতে না দিয়ে clickjacking প্রতিরোধ করে। Clickjacking-এ আক্রমণকারী বৈধ পেজের ওপর অদৃশ্য ফ্রেম বসিয়ে ব্যবহারকারীকে লুকানো বাটনে (যেমন "Delete my account") ক্লিক করতে প্রলুব্ধ করে। |
| `Content-Security-Policy` | ব্রাউজার কোন কোন রিসোর্স (স্ক্রিপ্ট, স্টাইল, ছবি, ফন্ট ইত্যাদি) কোন অরিজিন থেকে লোড করতে পারবে তা নিয়ন্ত্রণ করে। এটি Cross-Site Scripting (XSS)-এর বিরুদ্ধে সবচেয়ে কার্যকর সুরক্ষাগুলোর একটি, কারণ এটি ইনলাইন স্ক্রিপ্ট ব্লক করতে এবং স্ক্রিপ্টের উৎস সীমিত করতে পারে। |
| `X-XSS-Protection: 1; mode=block` | ব্রাউজারের বিল্ট-ইন XSS ফিল্টার চালু করে। আধুনিক ব্রাউজারে এই হেডার মূলত অপ্রচলিত (Chrome 2019 সালে তাদের XSS Auditor সরিয়ে দিয়েছে), তবে পুরোনো ব্রাউজারের ব্যবহারকারীদের জন্য এটি এখনও বাড়তি একটি সুরক্ষা স্তর দেয়। |
| `Strict-Transport-Security` | নির্দিষ্ট `max-age` সময়কাল পর্যন্ত ওই ডোমেইনে ভবিষ্যতের সব রিকোয়েস্টে ব্রাউজারকে HTTPS ব্যবহার করতে বাধ্য করে। এটি প্রোটোকল ডাউনগ্রেড আক্রমণ এবং অনিরাপদ HTTP সংযোগে কুকি চুরি প্রতিরোধ করে। `includeSubDomains` নির্দেশনা এই সুরক্ষাকে সব সাবডোমেইনেও প্রসারিত করে। |
| `Referrer-Policy: strict-origin` | বাইরে পাঠানো রিকোয়েস্টের সঙ্গে কতটুকু রেফারার তথ্য যাবে তা নিয়ন্ত্রণ করে। এই হেডার না থাকলে সম্পূর্ণ URL (টোকেন বা সংবেদনশীল তথ্য থাকতে পারে এমন কোয়েরি প্যারামিটারসহ) তৃতীয় পক্ষের সাইটে ফাঁস হতে পারে। `strict-origin` শুধু অরিজিন (ডোমেইন) পাঠায় এবং তা কেবল HTTPS-এর মাধ্যমে। |
| `Permissions-Policy` | পেজটি ব্রাউজারের কোন ফিচারগুলো (জিওলোকেশন, ক্যামেরা, মাইক্রোফোন ইত্যাদি) ব্যবহার করতে পারবে তা সীমিত করে। আক্রমণকারী কোনোভাবে স্ক্রিপ্ট ইনজেক্ট করতে পারলেও এতে ক্ষতি সীমিত থাকে, কারণ সেই স্ক্রিপ্ট ডিভাইসের সংবেদনশীল API ব্যবহার করতে পারে না। |

### উদাহরণ

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  r := gin.Default()

  expectedHost := "localhost:8080"

  // Setup Security Headers
  r.Use(func(c *gin.Context) {
    if c.Request.Host != expectedHost {
      c.AbortWithStatusJSON(http.StatusBadRequest, gin.H{"error": "Invalid host header"})
      return
    }
    c.Header("X-Frame-Options", "DENY")
    c.Header("Content-Security-Policy", "default-src 'self'; connect-src *; font-src *; script-src-elem * 'unsafe-inline'; img-src * data:; style-src * 'unsafe-inline';")
    c.Header("X-XSS-Protection", "1; mode=block")
    c.Header("Strict-Transport-Security", "max-age=31536000; includeSubDomains")
    c.Header("Referrer-Policy", "strict-origin")
    c.Header("X-Content-Type-Options", "nosniff")
    c.Header("Permissions-Policy", "geolocation=(),midi=(),sync-xhr=(),microphone=(),camera=(),magnetometer=(),gyroscope=(),fullscreen=(self),payment=()")
    c.Next()
  })

  r.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{
      "message": "pong",
    })
  })

  r.Run() // listen and serve on 0.0.0.0:8080
}
```

`curl` দিয়ে এটি পরীক্ষা করতে পারেন:

```bash
// Check Headers

curl localhost:8080/ping -I

HTTP/1.1 404 Not Found
Content-Security-Policy: default-src 'self'; connect-src *; font-src *; script-src-elem * 'unsafe-inline'; img-src * data:; style-src * 'unsafe-inline';
Content-Type: text/plain
Permissions-Policy: geolocation=(),midi=(),sync-xhr=(),microphone=(),camera=(),magnetometer=(),gyroscope=(),fullscreen=(self),payment=()
Referrer-Policy: strict-origin
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-Xss-Protection: 1; mode=block
Date: Sat, 30 Mar 2024 08:20:44 GMT
Content-Length: 18

// Check Host Header Injection

curl localhost:8080/ping -I -H "Host:neti.ee"

HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8
Date: Sat, 30 Mar 2024 08:21:09 GMT
Content-Length: 31
```

চাইলে [gin helmet](https://github.com/danielkov/gin-helmet) ব্যবহার করতে পারেন: `go get github.com/danielkov/gin-helmet/ginhelmet`

```go
package main

import (
  "github.com/gin-gonic/gin"
  "github.com/danielkov/gin-helmet/ginhelmet"
)

func main() {
  r := gin.Default()

  // Use default security headers
  r.Use(ginhelmet.Default())

  r.GET("/", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "Hello, World!"})
  })

  r.Run()
}
```
