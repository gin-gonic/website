---
title: "XML/JSON/YAML/ProtoBuf রেন্ডারিং"
sidebar:
  order: 1
---

Gin-এ JSON, XML, YAML ও Protocol Buffers-সহ একাধিক ফরম্যাটে রেসপন্স রেন্ডার করার বিল্ট-ইন সুবিধা আছে। ফলে কনটেন্ট নেগোসিয়েশন সমর্থন করে এমন API তৈরি করা সহজ হয় — অর্থাৎ ক্লায়েন্ট যে ফরম্যাট চায়, সেই ফরম্যাটেই ডেটা পাঠানো যায়।

**কোন ফরম্যাট কখন ব্যবহার করবেন:**

- **JSON** — REST API এবং ব্রাউজার-ভিত্তিক ক্লায়েন্টের জন্য সবচেয়ে প্রচলিত পছন্দ। সাধারণ আউটপুটের জন্য `c.JSON()` এবং ডেভেলপমেন্টের সময় সহজে পড়ার মতো বিন্যাসের জন্য `c.IndentedJSON()` ব্যবহার করুন।
- **XML** — পুরোনো সিস্টেম, SOAP সার্ভিস বা XML প্রত্যাশা করে এমন ক্লায়েন্টের (যেমন কিছু এন্টারপ্রাইজ অ্যাপ্লিকেশন) সঙ্গে সংযুক্ত হতে কাজে লাগে।
- **YAML** — কনফিগারেশন-সংক্রান্ত এন্ডপয়েন্ট অথবা সরাসরি YAML ব্যবহার করে এমন টুলের (যেমন Kubernetes বা CI/CD পাইপলাইন) জন্য উপযোগী।
- **ProtoBuf** — সার্ভিসগুলোর মধ্যে উচ্চ পারফরম্যান্স ও কম লেটেন্সির যোগাযোগের জন্য আদর্শ। টেক্সট-ভিত্তিক ফরম্যাটের তুলনায় Protocol Buffers-এর পেলোড ছোট এবং সিরিয়ালাইজেশন দ্রুত, তবে এর জন্য একটি অভিন্ন স্কিমা সংজ্ঞা (`.proto` ফাইল) দরকার।

সব রেন্ডারিং মেথড একটি HTTP স্ট্যাটাস কোড ও একটি ডেটা মান নেয়। Gin ডেটা সিরিয়ালাইজ করে এবং উপযুক্ত `Content-Type` হেডার স্বয়ংক্রিয়ভাবে সেট করে।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
  "github.com/gin-gonic/gin/testdata/protoexample"
)

func main() {
  router := gin.Default()

  // gin.H is a shortcut for map[string]interface{}
  router.GET("/someJSON", func(c *gin.Context) {
    c.JSON(http.StatusOK, gin.H{"message": "hey", "status": http.StatusOK})
  })

  router.GET("/moreJSON", func(c *gin.Context) {
    // You also can use a struct
    var msg struct {
      Name    string `json:"user"`
      Message string
      Number  int
    }
    msg.Name = "Lena"
    msg.Message = "hey"
    msg.Number = 123
    // Note that msg.Name becomes "user" in the JSON
    // Will output  :   {"user": "Lena", "Message": "hey", "Number": 123}
    c.JSON(http.StatusOK, msg)
  })

  router.GET("/someXML", func(c *gin.Context) {
    c.XML(http.StatusOK, gin.H{"message": "hey", "status": http.StatusOK})
  })

  router.GET("/someYAML", func(c *gin.Context) {
    c.YAML(http.StatusOK, gin.H{"message": "hey", "status": http.StatusOK})
  })

  router.GET("/someProtoBuf", func(c *gin.Context) {
    reps := []int64{int64(1), int64(2)}
    label := "test"
    // The specific definition of protobuf is written in the testdata/protoexample file.
    data := &protoexample.Test{
      Label: &label,
      Reps:  reps,
    }
    // Note that data becomes binary data in the response
    // Will output protoexample.Test protobuf serialized data
    c.ProtoBuf(http.StatusOK, data)
  })

  // Listen and serve on 0.0.0.0:8080
  router.Run(":8080")
}
```

## আরও দেখুন

- [PureJSON](/bn/docs/rendering/pure-json/)
- [SecureJSON](/bn/docs/rendering/secure-json/)
- [AsciiJSON](/bn/docs/rendering/ascii-json/)
- [JSONP](/bn/docs/rendering/jsonp/)
