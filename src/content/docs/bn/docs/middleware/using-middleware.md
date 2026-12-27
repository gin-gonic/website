---
title: "মিডলওয়্যার ব্যবহার"
sidebar:
  order: 2
---

Gin-এ মিডলওয়্যার হলো এমন ফাংশন, যা আপনার রাউট হ্যান্ডলারের আগে (এবং প্রয়োজনে পরে) চলে। লগিং, অথেনটিকেশন, এরর রিকভারি এবং রিকোয়েস্ট পরিবর্তনের মতো অ্যাপ্লিকেশনজুড়ে প্রয়োজনীয় কাজে এগুলো ব্যবহৃত হয়।

Gin-এ তিনটি স্তরে মিডলওয়্যার যুক্ত করা যায়:

- **গ্লোবাল মিডলওয়্যার** — রাউটারের প্রতিটি রাউটে প্রযোজ্য। `router.Use()` দিয়ে রেজিস্টার করা হয়। লগিং ও প্যানিক রিকভারির মতো সর্বত্র প্রযোজ্য কাজের জন্য ভালো।
- **গ্রুপ মিডলওয়্যার** — একটি রাউট গ্রুপের সব রাউটে প্রযোজ্য। `group.Use()` দিয়ে রেজিস্টার করা হয়। নির্দিষ্ট কিছু রাউটে (যেমন সব `/admin/*` রাউটে) অথেনটিকেশন বা অথরাইজেশন প্রয়োগ করতে উপযোগী।
- **রাউটভিত্তিক মিডলওয়্যার** — শুধু একটি রাউটে প্রযোজ্য। `router.GET()`, `router.POST()` ইত্যাদিতে অতিরিক্ত আর্গুমেন্ট হিসেবে দেওয়া হয়। কাস্টম রেট লিমিটিং বা ইনপুট ভ্যালিডেশনের মতো রাউট-নির্দিষ্ট লজিকের জন্য উপযোগী।

**এক্সিকিউশনের ক্রম:** মিডলওয়্যার ফাংশনগুলো যে ক্রমে রেজিস্টার করা হয়, সেই ক্রমেই চলে। `c.Next()` কল করলে বাকি হ্যান্ডলারগুলো চলে, তারপর `c.Next()` রিটার্ন করলে বর্তমান মিডলওয়্যার আবার চলতে শুরু করে। ফলে পরবর্তী হ্যান্ডলারগুলোর আগে ও পরে দুই সময়েই আপনি কোড চালাতে পারেন। মিডলওয়্যারগুলো এভাবে পরবর্তী হ্যান্ডলারগুলোকে ঘিরে রাখলে তাদের পরের অংশের কোড উল্টো ক্রমে (LIFO) চলে।

কোনো মিডলওয়্যার `c.Next()` কল না করেই রিটার্ন করলেও পরবর্তী মিডলওয়্যার ও হ্যান্ডলার চলে, যদি না কনটেক্সট অ্যাবর্ট করা হয়ে থাকে। বাকি হ্যান্ডলারগুলো বাদ দিতে `c.Abort()` বা কোনো `AbortWithStatus*` মেথড কল করুন। অ্যাবর্ট করলে বর্তমান মিডলওয়্যার ফাংশনটি থামে না, তাই এর বাকি কোডও চালাতে না চাইলে `return` ব্যবহার করুন।

```go
package main

import (
  "github.com/gin-gonic/gin"
)

func main() {
  // Creates a router without any middleware by default
  router := gin.New()

  // Global middleware
  // Logger middleware will write the logs to gin.DefaultWriter even if you set with GIN_MODE=release.
  // By default gin.DefaultWriter = os.Stdout
  router.Use(gin.Logger())

  // Recovery middleware recovers from panics in the request's goroutine and writes a 500 if there was one.
  router.Use(gin.Recovery())

  // Per route middleware, you can add as many as you desire.
  router.GET("/benchmark", MyBenchLogger(), benchEndpoint)

  // Authorization group
  // authorized := router.Group("/", AuthRequired())
  // exactly the same as:
  authorized := router.Group("/")
  // per group middleware! in this case we use the custom created
  // AuthRequired() middleware just in the "authorized" group.
  authorized.Use(AuthRequired())
  {
    authorized.POST("/login", loginEndpoint)
    authorized.POST("/submit", submitEndpoint)
    authorized.POST("/read", readEndpoint)

    // nested group
    testing := authorized.Group("testing")
    testing.GET("/analytics", analyticsEndpoint)
  }

  // Listen and serve on 0.0.0.0:8080
  router.Run(":8080")
}
```

:::note
`gin.Default()` একটি সুবিধাজনক ফাংশন, যা `Logger` ও `Recovery` মিডলওয়্যার আগে থেকেই যুক্ত করা একটি রাউটার তৈরি করে। কোনো মিডলওয়্যার ছাড়া খালি রাউটার চাইলে ওপরে দেখানো উপায়ে `gin.New()` ব্যবহার করুন এবং শুধু প্রয়োজনীয় মিডলওয়্যার যোগ করুন।

Recovery শুধু সেই গোরুটিনকে সুরক্ষা দেয়, যেটি রিকোয়েস্টটি হ্যান্ডল করে। আপনার নিজের চালু করা গোরুটিনে প্যানিক ঘটলে পুরো প্রোগ্রাম ক্র্যাশ করবে, তাই [সেই গোরুটিনের ভেতরেই রিকভার করুন](/bn/docs/middleware/goroutines-inside-a-middleware/)।
:::
