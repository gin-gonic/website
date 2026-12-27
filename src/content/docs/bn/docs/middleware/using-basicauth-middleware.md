---
title: "BasicAuth মিডলওয়্যার ব্যবহার"
sidebar:
  order: 6
---

Gin-এর সঙ্গে বিল্ট-ইন `gin.BasicAuth()` মিডলওয়্যার থাকে, যা [HTTP Basic Authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication#basic_authentication_scheme) বাস্তবায়ন করে। এটি ইউজারনেম/পাসওয়ার্ড জোড়ার একটি `gin.Accounts` ম্যাপ (`map[string]string`-এর সংক্ষিপ্ত রূপ) নেয় এবং যে রাউট গ্রুপে প্রয়োগ করা হয় সেটিকে সুরক্ষিত রাখে।

:::caution[নিরাপত্তা সতর্কতা]
HTTP Basic Authentication ক্রেডেনশিয়াল পাঠায় **Base64-এনকোড করা** স্ট্রিং হিসেবে, যা **এনক্রিপ্ট করা নয়**। যে কেউ ট্রাফিক আটকাতে পারলে খুব সহজেই ক্রেডেনশিয়াল ডিকোড করতে পারবে। প্রোডাকশনে BasicAuth ব্যবহার করলে সব সময় **HTTPS** (TLS) ব্যবহার করুন।
:::

:::note[প্রোডাকশন ক্রেডেনশিয়াল]
সহজ রাখার জন্য নিচের উদাহরণে ইউজারনেম ও পাসওয়ার্ড সরাসরি কোডে লেখা হয়েছে। বাস্তব অ্যাপ্লিকেশনে ক্রেডেনশিয়াল কোনো নিরাপদ উৎস থেকে লোড করুন, যেমন এনভায়রনমেন্ট ভ্যারিয়েবল, সিক্রেট ম্যানেজার (যেমন HashiCorp Vault, AWS Secrets Manager), অথবা সঠিকভাবে হ্যাশ করা পাসওয়ার্ডসহ একটি ডেটাবেস। প্লেইনটেক্সট ক্রেডেনশিয়াল কখনোই ভার্সন কন্ট্রোলে কমিট করবেন না।
:::

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

// simulate some private data
var secrets = gin.H{
  "foo":    gin.H{"email": "foo@bar.com", "phone": "123433"},
  "austin": gin.H{"email": "austin@example.com", "phone": "666"},
  "lena":   gin.H{"email": "lena@guapa.com", "phone": "523443"},
}

func main() {
  router := gin.Default()

  // Group using gin.BasicAuth() middleware
  // gin.Accounts is a shortcut for map[string]string
  authorized := router.Group("/admin", gin.BasicAuth(gin.Accounts{
    "foo":    "bar",
    "austin": "1234",
    "lena":   "hello2",
    "manu":   "4321",
  }))

  // /admin/secrets endpoint
  // hit "localhost:8080/admin/secrets
  authorized.GET("/secrets", func(c *gin.Context) {
    // get user, it was set by the BasicAuth middleware
    user := c.MustGet(gin.AuthUserKey).(string)
    if secret, ok := secrets[user]; ok {
      c.JSON(http.StatusOK, gin.H{"user": user, "secret": secret})
    } else {
      c.JSON(http.StatusOK, gin.H{"user": user, "secret": "NO SECRET :("})
    }
  })

  // Listen and serve on 0.0.0.0:8080
  router.Run(":8080")
}
```

### চেষ্টা করে দেখুন

Basic Authentication ক্রেডেনশিয়াল দিতে curl-এর সঙ্গে `-u` ফ্ল্যাগ ব্যবহার করুন:

```bash
# Successful authentication
curl -u foo:bar http://localhost:8080/admin/secrets
# => {"secret":{"email":"foo@bar.com","phone":"123433"},"user":"foo"}

# Wrong password -- returns 401 Unauthorized
curl -u foo:wrongpassword http://localhost:8080/admin/secrets

# No credentials -- returns 401 Unauthorized
curl http://localhost:8080/admin/secrets
```
