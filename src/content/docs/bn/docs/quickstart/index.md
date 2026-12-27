---
title: "দ্রুত শুরু"
sidebar:
  order: 2
---

Gin-এর দ্রুত শুরু গাইডে স্বাগতম! এই গাইডে Gin ইনস্টল করা, প্রজেক্ট সেট আপ করা এবং আপনার প্রথম API চালানো ধাপে ধাপে দেখানো হয়েছে—যাতে আপনি আত্মবিশ্বাসের সঙ্গে ওয়েব সার্ভিস তৈরি শুরু করতে পারেন।

## পূর্বশর্ত

- **Go সংস্করণ**: Gin-এর জন্য [Go](https://go.dev/) সংস্করণ [1.26](https://go.dev/doc/devel/release#go1.26.0) বা তার পরের সংস্করণ প্রয়োজন
- নিশ্চিত করুন যে Go আপনার `PATH`-এ আছে এবং টার্মিনাল থেকে ব্যবহার করা যায়। Go ইনস্টল করতে সাহায্য লাগলে [অফিসিয়াল ডকুমেন্টেশন দেখুন](https://go.dev/doc/install)।

---

## ধাপ 1: Gin ইনস্টল করুন ও প্রজেক্ট ইনিশিয়ালাইজ করুন

প্রথমে একটি নতুন প্রজেক্ট ফোল্ডার তৈরি করে একটি Go মডিউল ইনিশিয়ালাইজ করুন:

```sh
mkdir gin-quickstart && cd gin-quickstart
go mod init gin-quickstart
```

Gin-কে ডিপেন্ডেন্সি হিসেবে যোগ করুন:

```sh
go get -u github.com/gin-gonic/gin
```

---

## ধাপ 2: আপনার প্রথম Gin অ্যাপ তৈরি করুন

`main.go` নামে একটি ফাইল তৈরি করুন:

```sh
touch main.go
```

`main.go` খুলে নিচের কোড যোগ করুন:

```go
package main

import "github.com/gin-gonic/gin"

func main() {
  router := gin.Default()
  router.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{
      "message": "pong",
    })
  })
  router.Run() // listens on 0.0.0.0:8080 by default
}
```

---

## ধাপ 3: আপনার API সার্ভার চালান

এই কমান্ড দিয়ে সার্ভার চালু করুন:

```sh
go run main.go
```

ব্রাউজারে [http://localhost:8080/ping](http://localhost:8080/ping) খুলুন। আপনি এটি দেখতে পাবেন:

```json
{"message":"pong"}
```

---

## আরও একটি উদাহরণ: Gin-এর সঙ্গে net/http ব্যবহার

রেসপন্স কোডের জন্য `net/http`-এর কনস্ট্যান্ট ব্যবহার করতে চাইলে সেটিও ইমপোর্ট করুন:

```go
package main

import (
  "github.com/gin-gonic/gin"
  "net/http"
)

func main() {
  router := gin.Default()
  router.GET("/ping", func(c *gin.Context) {
    c.JSON(http.StatusOK, gin.H{
      "message": "pong",
    })
  })
  router.Run()
}
```

---

## পরামর্শ ও উপকরণ

- Go-তে নতুন? Go কোড কীভাবে লিখতে ও চালাতে হয় তা [Go-এর অফিসিয়াল ডকুমেন্টেশন](https://go.dev/doc/code) থেকে শিখুন।
- Gin-এর ধারণাগুলো হাতে-কলমে অনুশীলন করতে চান? ইন্টারঅ্যাকটিভ চ্যালেঞ্জ ও টিউটোরিয়ালের জন্য আমাদের [শেখার উপকরণ](../learning-resources) দেখুন।
- পূর্ণাঙ্গ একটি উদাহরণ দরকার? এই কমান্ড দিয়ে প্রজেক্টের কাঠামো তৈরি করে দেখুন:
  
  ```sh
  curl https://raw.githubusercontent.com/gin-gonic/examples/master/basic/main.go > main.go
  ```

- আরও বিস্তারিত ডকুমেন্টেশনের জন্য [Gin-এর সোর্স কোড ডকুমেন্টেশন](https://github.com/gin-gonic/gin/blob/master/docs/doc.md) দেখুন।
