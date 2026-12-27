---
title: "সেশন ব্যবস্থাপনা"
sidebar:
  order: 11
---

সেশনের মাধ্যমে আপনি একাধিক HTTP রিকোয়েস্ট জুড়ে ব্যবহারকারী-নির্দিষ্ট ডেটা সংরক্ষণ করতে পারেন। HTTP স্টেটলেস, তাই ফিরে আসা ব্যবহারকারীকে শনাক্ত করতে এবং তার সংরক্ষিত ডেটা আনতে সেশন কুকি বা অন্য কোনো পদ্ধতি ব্যবহার করে।

## gin-contrib/sessions ব্যবহার

[gin-contrib/sessions](https://github.com/gin-contrib/sessions) মিডলওয়্যার একাধিক ব্যাকএন্ড স্টোরসহ সেশন ব্যবস্থাপনার সুবিধা দেয়:

```sh
go get github.com/gin-contrib/sessions
```

### কুকি-ভিত্তিক সেশন

সবচেয়ে সহজ পদ্ধতিতে সেশন ডেটা স্বাক্ষরিত কুকিতে রাখা হয়:

```go
package main

import (
  "net/http"

  "github.com/gin-contrib/sessions"
  "github.com/gin-contrib/sessions/cookie"
  "github.com/gin-gonic/gin"
)

func main() {
  r := gin.Default()

  // Create cookie-based session store with a secret key
  store := cookie.NewStore([]byte("your-secret-key"))
  r.Use(sessions.Sessions("mysession", store))

  r.GET("/login", func(c *gin.Context) {
    session := sessions.Default(c)
    session.Set("user", "john")
    session.Save()
    c.JSON(http.StatusOK, gin.H{"message": "logged in"})
  })

  r.GET("/profile", func(c *gin.Context) {
    session := sessions.Default(c)
    user := session.Get("user")
    if user == nil {
      c.JSON(http.StatusUnauthorized, gin.H{"error": "not logged in"})
      return
    }
    c.JSON(http.StatusOK, gin.H{"user": user})
  })

  r.GET("/logout", func(c *gin.Context) {
    session := sessions.Default(c)
    session.Clear()
    session.Save()
    c.JSON(http.StatusOK, gin.H{"message": "logged out"})
  })

  r.Run(":8080")
}
```

:::caution
একটি মাত্র কী দিলে কুকি স্বাক্ষরিত হয়, কিন্তু এনক্রিপ্ট হয় না: ব্যবহারকারী সেশন ডেটা বদলাতে পারেন না, তবে পড়তে পারেন। এভাবে সংবেদনশীল ডেটা রাখবেন না। ডেটা এনক্রিপ্টও করতে চাইলে 16, 24 বা 32 বাইটের দ্বিতীয় একটি কী দিন: `cookie.NewStore(authKey, encryptionKey)`।
:::

### Redis-ভিত্তিক সেশন

প্রোডাকশন অ্যাপ্লিকেশনে একাধিক ইনস্ট্যান্স জুড়ে স্কেল করার সুবিধার জন্য সেশন Redis-এ রাখুন:

```go
package main

import (
  "net/http"

  "github.com/gin-contrib/sessions"
  "github.com/gin-contrib/sessions/redis"
  "github.com/gin-gonic/gin"
)

func main() {
  r := gin.Default()

  // Connect to Redis for session storage
  store, err := redis.NewStore(10, "tcp", "localhost:6379", "", "", []byte("secret"))
  if err != nil {
    panic(err)
  }
  r.Use(sessions.Sessions("mysession", store))

  r.GET("/set", func(c *gin.Context) {
    session := sessions.Default(c)
    session.Set("count", 1)
    session.Save()
    c.JSON(http.StatusOK, gin.H{"count": 1})
  })

  r.GET("/get", func(c *gin.Context) {
    session := sessions.Default(c)
    count := session.Get("count")
    c.JSON(http.StatusOK, gin.H{"count": count})
  })

  r.Run(":8080")
}
```

## সেশন অপশন

`sessions.Options` দিয়ে সেশনের আচরণ কনফিগার করুন:

```go
session := sessions.Default(c)
session.Options(sessions.Options{
  Path:     "/",
  MaxAge:   3600,        // Session expires in 1 hour (seconds)
  HttpOnly: true,        // Prevent JavaScript access
  Secure:   true,        // Only send over HTTPS
  SameSite: http.SameSiteLaxMode,
})
```

| অপশন | বিবরণ |
|--------|-------------|
| `Path` | কুকির পাথের পরিসর (ডিফল্ট: `/`) |
| `MaxAge` | সেকেন্ডে মেয়াদ। মুছতে `-1`, ব্রাউজার সেশনের জন্য `0` ব্যবহার করুন |
| `HttpOnly` | JavaScript থেকে কুকিতে অ্যাক্সেস ঠেকায় |
| `Secure` | শুধু HTTPS-এর মাধ্যমে কুকি পাঠায় |
| `SameSite` | ক্রস-সাইট কুকির আচরণ নিয়ন্ত্রণ করে (`Lax`, `Strict`, `None`) |

:::note
XSS ও ম্যান-ইন-দ্য-মিডল আক্রমণ থেকে সেশন কুকি সুরক্ষিত রাখতে প্রোডাকশনে সব সময় `HttpOnly: true` এবং `Secure: true` সেট করুন।
:::

## উপলভ্য ব্যাকএন্ড

| ব্যাকএন্ড | প্যাকেজ | ব্যবহারের ক্ষেত্র |
|---------|---------|----------|
| কুকি | `sessions/cookie` | সাধারণ অ্যাপ, অল্প সেশন ডেটা |
| Redis | `sessions/redis` | প্রোডাকশন, একাধিক ইনস্ট্যান্সের ডিপ্লয়মেন্ট |
| Memcached | `sessions/memcached` | উচ্চ পারফরম্যান্সের ক্যাশিং স্তর |
| MongoDB | `sessions/mongo` | MongoDB যখন আপনার প্রধান ডেটা স্টোর |
| PostgreSQL | `sessions/postgres` | PostgreSQL যখন আপনার প্রধান ডেটা স্টোর |

## সেশন বনাম JWT

| দিক | সেশন | JWT |
|--------|----------|-----|
| সংরক্ষণ | সার্ভার-সাইড (Redis, DB) | ক্লায়েন্ট-সাইড (টোকেন) |
| প্রত্যাহার | সহজ (স্টোর থেকে মুছে দিন) | কঠিন (ব্লকলিস্ট লাগে) |
| স্কেল করার সুবিধা | শেয়ার করা স্টোর দরকার | স্টেটলেস |
| ডেটার আকার | সার্ভার-সাইডে সীমাহীন | টোকেনের আকার দিয়ে সীমিত |

সহজে প্রত্যাহার করা দরকার হলে (যেমন, লগআউট, ব্যবহারকারীকে নিষিদ্ধ করা) সেশন ব্যবহার করুন। একাধিক মাইক্রোসার্ভিস জুড়ে স্টেটলেস অথেনটিকেশন দরকার হলে JWT ব্যবহার করুন।

## আরও দেখুন

- [কুকি ব্যবস্থাপনা](/bn/docs/server-config/cookie/)
- [নিরাপত্তার সর্বোত্তম চর্চা](/bn/docs/middleware/security-guide/)
- [মিডলওয়্যার ব্যবহার](/bn/docs/middleware/using-middleware/)
