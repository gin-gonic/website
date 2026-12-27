---
title: "সার্ভার কনফিগারেশন"
sidebar:
  order: 0
---

Gin-এ সার্ভার নমনীয়ভাবে কনফিগার করা যায়। `gin.Engine` `http.Handler` ইন্টারফেস ইমপ্লিমেন্ট করে, তাই Go-এর স্ট্যান্ডার্ড `net/http.Server`-এর সঙ্গে এটি ব্যবহার করে টাইমআউট, TLS ও অন্যান্য সেটিং সরাসরি নিয়ন্ত্রণ করতে পারেন।

## কাস্টম http.Server ব্যবহার

ডিফল্টভাবে `router.Run()` একটি সাধারণ HTTP সার্ভার চালু করে। প্রোডাকশনে টাইমআউট ও অন্যান্য অপশন সেট করতে নিজের `http.Server` তৈরি করুন:

```go
func main() {
  router := gin.Default()
  router.GET("/", func(c *gin.Context) {
    c.String(200, "ok")
  })

  s := &http.Server{
    Addr:              ":8080",
    Handler:           router,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      10 * time.Second,
    MaxHeaderBytes:    1 << 20,
  }
  s.ListenAndServe()
}
```

এতে Gin-এর রাউটিং ও মিডলওয়্যারের সব সুবিধা বজায় রেখেই Go-এর সার্ভার কনফিগারেশন পুরোপুরি ব্যবহার করতে পারবেন।

## এই বিভাগে

- [**কাস্টম HTTP কনফিগারেশন**](./custom-http-config/) -- ভেতরের HTTP সার্ভার সূক্ষ্মভাবে কনফিগার করুন
- [**কাস্টম JSON কোডেক**](./custom-json-codec/) -- বিকল্প JSON সিরিয়ালাইজেশন লাইব্রেরি ব্যবহার করুন
- [**Let's Encrypt**](./support-lets-encrypt/) -- Let's Encrypt দিয়ে স্বয়ংক্রিয় TLS সার্টিফিকেট
- [**একাধিক সার্ভিস চালানো**](./run-multiple-service/) -- ভিন্ন ভিন্ন পোর্টে একাধিক Gin ইঞ্জিন চালান
- [**গ্রেসফুল রিস্টার্ট বা স্টপ**](./graceful-restart-or-stop/) -- সক্রিয় কানেকশন বিচ্ছিন্ন না করে সার্ভার বন্ধ করুন
- [**HTTP/2 সার্ভার পুশ**](./http2-server-push/) -- ক্লায়েন্ট চাওয়ার আগেই তার কাছে রিসোর্স পাঠান
- [**কুকি ব্যবহার**](./cookie/) -- HTTP কুকি পড়ুন ও লিখুন
- [**বিশ্বস্ত প্রক্সি**](./trusted-proxies/) -- ক্লায়েন্টের IP নির্ণয়ে Gin কোন প্রক্সিগুলোকে বিশ্বাস করবে তা কনফিগার করুন
