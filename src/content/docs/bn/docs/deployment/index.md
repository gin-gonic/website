---
title: "ডিপ্লয়মেন্ট"
sidebar:
  order: 10
---

Gin প্রজেক্ট যেকোনো ক্লাউড প্রোভাইডারে সহজেই ডিপ্লয় করা যায়।

## [Railway](https://www.railway.com)

Railway হলো অ্যাপ্লিকেশন ও সার্ভিস ডিপ্লয়, পরিচালনা ও স্কেল করার একটি অত্যাধুনিক ক্লাউড ডেভেলপমেন্ট প্ল্যাটফর্ম। সার্ভার থেকে অবজারভেবিলিটি পর্যন্ত আপনার পুরো ইনফ্রাস্ট্রাকচার স্ট্যাককে এটি একটিমাত্র স্কেলযোগ্য ও সহজ প্ল্যাটফর্মে সরল করে আনে।

Railway-এর [Gin প্রজেক্ট ডিপ্লয় করার নির্দেশিকা](https://docs.railway.com/guides/gin) অনুসরণ করুন।

## [Seenode](https://seenode.com)

Seenode একটি আধুনিক ক্লাউড প্ল্যাটফর্ম, যা বিশেষভাবে সেইসব ডেভেলপারের জন্য তৈরি, যাঁরা দ্রুত ও দক্ষতার সঙ্গে অ্যাপ্লিকেশন ডিপ্লয় করতে চান। এতে রয়েছে git-ভিত্তিক ডিপ্লয়মেন্ট, স্বয়ংক্রিয় SSL সার্টিফিকেট, বিল্ট-ইন ডেটাবেস এবং একটি সরল ইন্টারফেস, যার সাহায্যে কয়েক মিনিটেই আপনার Gin অ্যাপ্লিকেশন চালু হয়ে যায়।

Seenode-এর [Gin প্রজেক্ট ডিপ্লয় করার নির্দেশিকা](https://seenode.com/docs/frameworks/go/gin) অনুসরণ করুন।

## [Koyeb](https://www.koyeb.com)

Koyeb হলো বিশ্বজুড়ে অ্যাপ ডিপ্লয় করার একটি ডেভেলপার-বান্ধব সার্ভারলেস প্ল্যাটফর্ম। এতে রয়েছে git-ভিত্তিক ডিপ্লয়মেন্ট, TLS এনক্রিপশন, নেটিভ অটোস্কেলিং, গ্লোবাল এজ নেটওয়ার্ক এবং বিল্ট-ইন সার্ভিস মেশ ও ডিসকভারি।

Koyeb-এর [Gin প্রজেক্ট ডিপ্লয় করার নির্দেশিকা](https://www.koyeb.com/tutorials/deploy-go-gin-on-koyeb) অনুসরণ করুন।

## [Qovery](https://www.qovery.com)

Qovery বিনা মূল্যে ক্লাউড হোস্টিং দেয়। এর সঙ্গে রয়েছে ডেটাবেস, SSL, গ্লোবাল CDN এবং Git-এর মাধ্যমে স্বয়ংক্রিয় ডিপ্লয়।

আরও তথ্যের জন্য [Qovery](https://hub.qovery.com/guides/getting-started/deploy-your-first-application/) দেখুন।

## [Render](https://render.com)

Render একটি আধুনিক ক্লাউড প্ল্যাটফর্ম। এতে রয়েছে Go-এর নেটিভ সাপোর্ট, সম্পূর্ণ পরিচালিত SSL, ডেটাবেস, ডাউনটাইম ছাড়া ডিপ্লয়, HTTP/2 এবং WebSocket সাপোর্ট।

Render-এর [Gin প্রজেক্ট ডিপ্লয় করার নির্দেশিকা](https://render.com/docs/deploy-go-gin) অনুসরণ করুন।

## [Google App Engine](https://cloud.google.com/appengine/)

GAE-তে Go অ্যাপ্লিকেশন ডিপ্লয় করার দুটি উপায় আছে। স্ট্যান্ডার্ড এনভায়রনমেন্ট ব্যবহার করা সহজ, তবে এতে কাস্টমাইজেশনের সুযোগ কম এবং নিরাপত্তার কারণে [syscall](https://github.com/gin-gonic/gin/issues/1639) ব্যবহার করতে দেয় না। ফ্লেক্সিবল এনভায়রনমেন্টে যেকোনো ফ্রেমওয়ার্ক বা লাইব্রেরি চালানো যায়।

আরও জানতে এবং আপনার পছন্দের এনভায়রনমেন্ট বেছে নিতে [Google App Engine-এ Go](https://cloud.google.com/appengine/docs/go/) দেখুন।

## সেলফ-হোস্টেড

Gin প্রজেক্ট নিজের সার্ভারেও ডিপ্লয় করা যায়। ডিপ্লয়মেন্টের আর্কিটেকচার ও নিরাপত্তার বিবেচ্য বিষয়গুলো টার্গেট এনভায়রনমেন্ট অনুযায়ী ভিন্ন হয়। ডিপ্লয়মেন্টের পরিকল্পনার সময় যেসব কনফিগারেশন অপশন বিবেচনা করা দরকার, পরের অংশে শুধু সেগুলোর একটি সাধারণ ধারণা দেওয়া হয়েছে।

## কনফিগারেশন অপশন

Gin প্রজেক্টের ডিপ্লয়মেন্ট এনভায়রনমেন্ট ভেরিয়েবল দিয়ে অথবা সরাসরি কোডে টিউন করা যায়।

Gin কনফিগার করার জন্য নিচের এনভায়রনমেন্ট ভেরিয়েবলগুলো রয়েছে:

| এনভায়রনমেন্ট ভেরিয়েবল | বিবরণ |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PORT                 | `router.Run()` দিয়ে (অর্থাৎ কোনো আর্গুমেন্ট ছাড়া) Gin সার্ভার চালু করলে যে TCP পোর্টে সার্ভার লিসেন করবে। |
| GIN_MODE             | `debug`, `release` বা `test`-এর যেকোনো একটি সেট করুন। এটি Gin-এর মোড নিয়ন্ত্রণ করে, যেমন কখন ডিবাগ আউটপুট দেখানো হবে। কোডে `gin.SetMode(gin.ReleaseMode)` বা `gin.SetMode(gin.TestMode)` দিয়েও এটি সেট করা যায় |

Gin কনফিগার করতে নিচের কোডটি ব্যবহার করা যায়।

```go
// Don't specify the bind address or port for Gin. Defaults to binding on all interfaces on port 8080.
// Can use the `PORT` environment variable to change the listen port when using `Run()` without any arguments.
router := gin.Default()
router.Run()

// Specify the bind address and port for Gin.
router := gin.Default()
router.Run("192.168.1.100:8080")

// Specify only the listen port. Will bind on all interfaces.
router := gin.Default()
router.Run(":8080")

// Set which IP addresses or CIDRs, are considered to be trusted for setting headers to document real client IP addresses.
// See the documentation for additional details.
router := gin.Default()
router.SetTrustedProxies([]string{"192.168.1.2"})
```

বিশ্বস্ত প্রক্সি কনফিগার করার তথ্যের জন্য [বিশ্বস্ত প্রক্সি](/bn/docs/server-config/trusted-proxies/) দেখুন।
