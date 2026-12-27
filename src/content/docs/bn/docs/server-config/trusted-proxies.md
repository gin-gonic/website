---
title: "বিশ্বস্ত প্রক্সি"
sidebar:
  order: 8
---

ক্লায়েন্টের আসল IP কোন কোন হেডারে থাকবে (যদি থাকে), তা Gin-এ আপনি নির্ধারণ করে দিতে পারেন।
পাশাপাশি কোন প্রক্সিগুলোকে (বা সরাসরি সংযুক্ত ক্লায়েন্টকে) এসব হেডার
নির্ধারণের জন্য বিশ্বাস করবেন, তাও ঠিক করে দিতে পারেন।

### বিশ্বস্ত প্রক্সি কনফিগারেশন কেন গুরুত্বপূর্ণ

আপনার অ্যাপ্লিকেশন কোনো রিভার্স প্রক্সির (Nginx, HAProxy, ক্লাউড লোড ব্যালান্সার ইত্যাদি) পেছনে থাকলে প্রক্সিটি মূল ক্লায়েন্টের IP ঠিকানা `X-Forwarded-For` বা `X-Real-Ip`-এর মতো হেডারে পাঠায়। সমস্যা হলো, **যেকোনো ক্লায়েন্ট এসব হেডার সেট করতে পারে**। বিশ্বস্ত প্রক্সি ঠিকমতো কনফিগার করা না থাকলে আক্রমণকারী `X-Forwarded-For` জাল করে যা করতে পারে:

- **IP-ভিত্তিক অ্যাক্সেস নিয়ন্ত্রণ এড়ানো** -- আপনার অ্যাপ্লিকেশন কিছু রাউট শুধু অভ্যন্তরীণ IP রেঞ্জের (যেমন `10.0.0.0/8`) জন্য সীমিত রাখলে আক্রমণকারী পাবলিক IP থেকে `X-Forwarded-For: 10.0.0.1` পাঠিয়ে সেই নিষেধাজ্ঞা পুরোপুরি এড়িয়ে যেতে পারে।
- **লগ ও অডিট ট্রেইল দূষিত করা** -- জাল IP-র কারণে কোনো ঘটনার তদন্ত আর নির্ভরযোগ্য থাকে না, কারণ রিকোয়েস্টের আসল উৎস খুঁজে বের করা যায় না।
- **রেট লিমিটিং ফাঁকি দেওয়া** -- রেট লিমিটিং `ClientIP()`-এর ভিত্তিতে হলে প্রতিটি রিকোয়েস্ট আলাদা IP ঠিকানা দাবি করে সীমা এড়িয়ে যেতে পারে।

কোন নেটওয়ার্ক ঠিকানাগুলো বৈধ প্রক্সি, তা Gin-কে জানিয়ে `SetTrustedProxies` এই সমস্যার সমাধান করে। `ClientIP()` যখন `X-Forwarded-For` চেইন পার্স করে, তখন শুধু সেই প্রক্সিগুলোর যোগ করা এন্ট্রি বিশ্বাস করে এবং ক্লায়েন্ট আগে থেকে কিছু বসিয়ে থাকলে তা বাদ দেয়। কোনো রিকোয়েস্ট সরাসরি এলে (বিশ্বস্ত প্রক্সি থেকে নয়) ফরওয়ার্ডিং হেডারগুলো পুরোপুরি উপেক্ষা করা হয় এবং প্রকৃত রিমোট ঠিকানা ব্যবহার করা হয়।

যেসব নেটওয়ার্ক ঠিকানা বা নেটওয়ার্ক CIDR থেকে আসা রিকোয়েস্টের ক্লায়েন্ট IP-সংক্রান্ত
হেডার বিশ্বাস করা যায়, সেগুলো নির্ধারণ করতে আপনার `gin.Engine`-এ `SetTrustedProxies()`
ফাংশন ব্যবহার করুন। এগুলো IPv4 ঠিকানা, IPv4 CIDR, IPv6 ঠিকানা বা
IPv6 CIDR হতে পারে।

**সতর্কতা:** ওপরের ফাংশন দিয়ে বিশ্বস্ত প্রক্সি নির্ধারণ না করলে Gin ডিফল্টভাবে সব প্রক্সিকে
বিশ্বাস করে, **এটি নিরাপদ নয়**। আবার আপনি কোনো প্রক্সি ব্যবহার না করলে
`Engine.SetTrustedProxies(nil)` দিয়ে এই ফিচার বন্ধ করতে পারেন।
তখন `Context.ClientIP()` সরাসরি রিমোট ঠিকানা রিটার্ন করবে এবং কিছু
অপ্রয়োজনীয় হিসাব এড়ানো যাবে।

```go
import (
  "fmt"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()
  router.SetTrustedProxies([]string{"192.168.1.2"})

  router.GET("/", func(c *gin.Context) {
    // If the client is 192.168.1.2, use the X-Forwarded-For
    // header to deduce the original client IP from the trust-
    // worthy parts of that header.
    // Otherwise, simply return the direct client IP
    fmt.Printf("ClientIP: %s\n", c.ClientIP())
  })
  router.Run()
}
```

**লক্ষ্য করুন:** আপনি CDN সেবা ব্যবহার করলে TrustedProxies যাচাই এড়াতে `Engine.TrustedPlatform`
সেট করতে পারেন। এর অগ্রাধিকার TrustedProxies-এর চেয়ে বেশি।
নিচের উদাহরণটি দেখুন:

```go
import (
  "fmt"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()
  // Use predefined header gin.PlatformXXX
  // Google App Engine
  router.TrustedPlatform = gin.PlatformGoogleAppEngine
  // Cloudflare
  router.TrustedPlatform = gin.PlatformCloudflare
  // Fly.io
  router.TrustedPlatform = gin.PlatformFlyIO
  // Or, you can set your own trusted request header. But be sure your CDN
  // prevents users from passing this header! For example, if your CDN puts
  // the client IP in X-CDN-Client-IP:
  router.TrustedPlatform = "X-CDN-Client-IP"

  router.GET("/", func(c *gin.Context) {
    // If you set TrustedPlatform, ClientIP() will resolve the
    // corresponding header and return IP directly
    fmt.Printf("ClientIP: %s\n", c.ClientIP())
  })
  router.Run()
}
```

### রিকোয়েস্টের স্কিম শনাক্ত করা (v1.13+)

প্রক্সি TLS টার্মিনেট করলে ক্লায়েন্ট HTTPS ব্যবহার করলেও আপনার অ্যাপ্লিকেশন সাধারণ HTTP পায়। `c.Scheme()` মূল স্কিমটি রিটার্ন করে: `"http"` অথবা `"https"`। অ্যাবসোলিউট URL তৈরি করতে বা HTTPS-এ রিডাইরেক্ট করতে এটি ব্যবহার করুন।

`SetTrustedProxies` এই মেথডকেও নিয়ন্ত্রণ করে। Gin-এর সঙ্গে সংযোগটি TLS ব্যবহার করলে `c.Scheme()` `https` রিটার্ন করে। অন্যথায় রিকোয়েস্টটি বিশ্বস্ত প্রক্সি থেকে এলেই কেবল এটি `X-Forwarded-Proto`-এর মতো হেডার পড়ে। অবিশ্বস্ত উৎসের ক্ষেত্রে এটি এসব হেডার উপেক্ষা করে এবং `http` রিটার্ন করে।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()
  // No proxy is trusted. Behind a proxy, pass its address instead:
  // router.SetTrustedProxies([]string{"192.168.1.2"})
  router.SetTrustedProxies(nil)

  router.GET("/scheme", func(c *gin.Context) {
    c.String(http.StatusOK, c.Scheme())
  })

  router.Run(":8080")
}
```

```sh
curl -H "X-Forwarded-Proto: https" http://localhost:8080/scheme
# Output: http
```

Gin-এর ডিফল্ট সেটিংসে সব প্রক্সিকে বিশ্বাস করা হয়, তাই একই রিকোয়েস্টে `https` পাওয়া যায়। অর্থাৎ যেকোনো ক্লায়েন্ট স্কিম জাল করতে পারে।

:::caution
আপনার প্রক্সিকে অবশ্যই `X-Forwarded-Proto` ওভাররাইট করতে হবে এবং পুরোনো `X-Forwarded-Protocol`, `X-Forwarded-Ssl` ও `X-Url-Scheme` হেডারগুলো সরিয়ে দিতে হবে। প্রক্সি এগুলো অপরিবর্তিত পাঠালে ক্লায়েন্ট তখনও স্কিম জাল করতে পারবে।
:::

`TrustedPlatform` শুধু `ClientIP()`-কে প্রভাবিত করে। এটি `c.Scheme()`-এর ফলাফল বদলায় না, তাই CDN ব্যবহার করলেও `SetTrustedProxies` কনফিগার করুন।
