---
title: "কাস্টম ভ্যালিডেটর"
sidebar:
  order: 2
---

ফিল্ড পর্যায়ের ভ্যালিডেশনের জন্য Gin [go-playground/validator](https://github.com/go-playground/validator) ব্যবহার করে। বিল্ট-ইন ভ্যালিডেটরগুলোর (যেমন `required`, `email`, `min`, `max`) পাশাপাশি আপনি নিজের কাস্টম ভ্যালিডেশন ফাংশনও রেজিস্টার করতে পারেন।

নিচের উদাহরণে `bookabledate` নামে একটি ভ্যালিডেটর রেজিস্টার করা হয়েছে, যা অতীতের তারিখ প্রত্যাখ্যান করে। ফলে বুকিংয়ের চেক-ইন ও চেক-আউটের তারিখ সব সময় ভবিষ্যতের হয়।

```go
package main

import (
  "net/http"
  "time"

  "github.com/gin-gonic/gin"
  "github.com/gin-gonic/gin/binding"
  "github.com/go-playground/validator/v10"
)

// Booking contains binded and validated data.
type Booking struct {
  CheckIn  time.Time `form:"check_in" binding:"required,bookabledate" time_format:"2006-01-02"`
  CheckOut time.Time `form:"check_out" binding:"required,gtfield=CheckIn,bookabledate" time_format:"2006-01-02"`
}

var bookableDate validator.Func = func(fl validator.FieldLevel) bool {
  date, ok := fl.Field().Interface().(time.Time)
  if ok {
    today := time.Now()
    if today.After(date) {
      return false
    }
  }
  return true
}

func main() {
  route := gin.Default()

  if v, ok := binding.Validator.Engine().(*validator.Validate); ok {
    v.RegisterValidation("bookabledate", bookableDate)
  }

  route.GET("/bookable", getBookable)
  route.Run(":8085")
}

func getBookable(c *gin.Context) {
  var b Booking
  if err := c.ShouldBindWith(&b, binding.Query); err == nil {
    c.JSON(http.StatusOK, gin.H{"message": "Booking dates are valid!"})
  } else {
    c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
  }
}
```

## পরীক্ষা করুন

```sh
# Both dates are in the future and check_out > check_in
curl "http://localhost:8085/bookable?check_in=2118-04-16&check_out=2118-04-17"
# Output: {"message":"Booking dates are valid!"}

# check_out is before check_in -- fails gtfield validation
curl "http://localhost:8085/bookable?check_in=2118-03-10&check_out=2118-03-09"
# Output: {"error":"Key: 'Booking.CheckOut' Error:Field validation for 'CheckOut' failed on the 'gtfield' tag"}
```

:::tip
একক ফিল্ডের যাচাইয়ের বাইরে একাধিক ফিল্ডের মধ্যকার নিয়মের জন্য আপনি [স্ট্রাক্ট পর্যায়ের ভ্যালিডেশন](https://github.com/go-playground/validator/releases/tag/v8.7)ও রেজিস্টার করতে পারেন। আরও জানতে [struct-lvl-validation উদাহরণটি](https://github.com/gin-gonic/examples/tree/master/struct-lvl-validations) দেখুন।
:::

## আরও দেখুন

- [বাইন্ডিং ও ভ্যালিডেশন](/bn/docs/binding/binding-and-validation/)
- [ডিফল্ট মান বাইন্ড করা](/bn/docs/binding/bind-default-values/)
