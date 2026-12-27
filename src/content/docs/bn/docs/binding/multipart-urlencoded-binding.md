---
title: "Multipart/Urlencoded বাইন্ডিং"
sidebar:
  order: 11
---

`ShouldBind` স্বয়ংক্রিয়ভাবে `Content-Type` শনাক্ত করে এবং `multipart/form-data` বা `application/x-www-form-urlencoded` রিকোয়েস্ট বডি স্ট্রাক্টে বাইন্ড করে। ফর্ম ফিল্ডের নাম স্ট্রাক্ট ফিল্ডের সঙ্গে মেলাতে `form` স্ট্রাক্ট ট্যাগ এবং ফিল্ড আবশ্যক করতে `binding:"required"` ব্যবহার করুন।

লগইন ফর্ম, নিবন্ধন পেজ বা যেকোনো HTML ফর্ম জমা নেওয়ার কাজে এটি সচরাচর ব্যবহৃত হয়।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

type LoginForm struct {
  User     string `form:"user" binding:"required"`
  Password string `form:"password" binding:"required"`
}

func main() {
  router := gin.Default()

  router.POST("/login", func(c *gin.Context) {
    var form LoginForm
    // ShouldBind automatically selects the right binding based on Content-Type
    if err := c.ShouldBind(&form); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }

    if form.User == "user" && form.Password == "password" {
      c.JSON(http.StatusOK, gin.H{"status": "you are logged in"})
    } else {
      c.JSON(http.StatusUnauthorized, gin.H{"status": "unauthorized"})
    }
  })

  router.Run(":8080")
}
```

## পরীক্ষা করুন

```sh
# Multipart form
curl -X POST http://localhost:8080/login \
  -F "user=user" -F "password=password"
# Output: {"status":"you are logged in"}

# URL-encoded form
curl -X POST http://localhost:8080/login \
  -d "user=user&password=password"
# Output: {"status":"you are logged in"}

# Wrong credentials
curl -X POST http://localhost:8080/login \
  -d "user=wrong&password=wrong"
# Output: {"status":"unauthorized"}

# Missing required field
curl -X POST http://localhost:8080/login \
  -d "user=user"
# Output: {"error":"Key: 'LoginForm.Password' Error:Field validation for 'Password' failed on the 'required' tag"}
```

## আপলোড করা ফাইল বাইন্ড করা

`multipart/form-data`-এর ক্ষেত্রে আপলোড করা ফাইল অন্য ফিল্ডের সঙ্গে একসঙ্গে বাইন্ড করা যায়। একটি ফাইলের জন্য `*multipart.FileHeader` (`mime/multipart` প্যাকেজের) এবং একই ফিল্ড নামে একাধিক ফাইলের জন্য `[]*multipart.FileHeader` ব্যবহার করুন:

```go
type ProfileForm struct {
  Name   string                  `form:"name" binding:"required"`
  Avatar *multipart.FileHeader   `form:"avatar" binding:"required"`
  Photos []*multipart.FileHeader `form:"photos"`
}

router.POST("/profile", func(c *gin.Context) {
  var form ProfileForm
  if err := c.ShouldBind(&form); err != nil {
    c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
    return
  }

  c.JSON(http.StatusOK, gin.H{
    "name":   form.Name,
    "avatar": form.Avatar.Filename,
    "photos": len(form.Photos),
  })
})
```

```sh
curl -X POST http://localhost:8080/profile \
  -F "name=gopher" \
  -F "avatar=@avatar.png" \
  -F "photos=@photo1.png" -F "photos=@photo2.png"
# Output: {"avatar":"avatar.png","name":"gopher","photos":2}
```

ফাইলগুলো সংরক্ষণ করতে [ফাইল আপলোড](/bn/docs/routing/upload-file/) দেখুন।

## আরও দেখুন

- [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/)
- [HTML চেকবক্স বাইন্ড করা](/bn/docs/binding/bind-html-checkbox/)
