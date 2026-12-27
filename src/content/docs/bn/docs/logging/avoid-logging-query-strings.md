---
title: "কোয়েরি স্ট্রিং লগ করা এড়ানো"
sidebar:
  order: 5
---

কোয়েরি স্ট্রিংয়ে প্রায়ই API টোকেন, পাসওয়ার্ড, সেশন ID বা ব্যক্তিগতভাবে শনাক্তযোগ্য তথ্যের (PII) মতো সংবেদনশীল তথ্য থাকে। এসব মান লগ করলে নিরাপত্তা ঝুঁকি তৈরি হতে পারে এবং GDPR বা HIPAA-এর মতো গোপনীয়তা বিধি লঙ্ঘিত হতে পারে। লগ থেকে কোয়েরি স্ট্রিং বাদ দিলে লগ ফাইল, মনিটরিং সিস্টেম বা এরর রিপোর্টিং টুলের মাধ্যমে সংবেদনশীল ডেটা ফাঁস হওয়ার আশঙ্কা কমে।

লগে কোয়েরি স্ট্রিং আসা ঠেকাতে `LoggerConfig`-এর `SkipQueryString` অপশনটি ব্যবহার করুন। এটি চালু থাকলে `/path?token=secret&user=alice`-এ আসা রিকোয়েস্ট লগে শুধু `/path` হিসেবে লেখা হবে।

```go
func main() {
  router := gin.New()

  // SkipQueryString indicates that the logger should not log the query string.
  // For example, /path?q=1 will be logged as /path
  loggerConfig := gin.LoggerConfig{SkipQueryString: true}

  router.Use(gin.LoggerWithConfig(loggerConfig))
  router.Use(gin.Recovery())

  router.GET("/search", func(c *gin.Context) {
    q := c.Query("q")
    c.String(200, "searching for: "+q)
  })

  router.Run(":8080")
}
```

`curl` দিয়ে পার্থক্যটি পরীক্ষা করতে পারেন:

```bash
curl "http://localhost:8080/search?q=gin&token=secret123"
```

`SkipQueryString` ছাড়া লগ এন্ট্রিতে পুরো কোয়েরি স্ট্রিং থাকে:

```
[GIN] 2025/06/01 - 15:04:05 | 200 |     102.4µs |       127.0.0.1 | GET      "/search?q=gin&token=secret123"
```

`SkipQueryString: true` দিলে কোয়েরি স্ট্রিং বাদ পড়ে:

```
[GIN] 2025/06/01 - 15:04:05 | 200 |     102.4µs |       127.0.0.1 | GET      "/search"
```

যেসব পরিবেশে নিয়ম মেনে চলার বাধ্যবাধকতা আছে এবং লগ আউটপুট তৃতীয় পক্ষের সেবায় পাঠানো হয় বা দীর্ঘদিন সংরক্ষণ করা হয়, সেখানে এটি বিশেষভাবে কাজে লাগে। আপনার অ্যাপ্লিকেশন `c.Query()`-এর মাধ্যমে আগের মতোই সব কোয়েরি প্যারামিটার পায় -- প্রভাব পড়ে শুধু লগ আউটপুটে।
