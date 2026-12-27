---
title: "ফর্ম ফিল্ডে ডিফল্ট মান বাইন্ড করা"
sidebar:
  order: 5
---

কখনও কখনও ক্লায়েন্ট কোনো মান না পাঠালে ফিল্ডে একটি ডিফল্ট মান বসানোর দরকার হয়। Gin-এর ফর্ম বাইন্ডিং `form` স্ট্রাক্ট ট্যাগের `default` অপশনের মাধ্যমে ডিফল্ট মান সাপোর্ট করে। এটি স্কেলার মানের জন্য কাজ করে। Gin v1.11 থেকে কালেকশন ফরম্যাট স্পষ্টভাবে উল্লেখ করলে কালেকশনের (স্লাইস/অ্যারে) জন্যও কাজ করে।

মূল বিষয়:

- ফর্ম কী-এর ঠিক পরেই ডিফল্ট মান লিখুন: `form:"name,default=William"`।
- কালেকশনের ক্ষেত্রে মানগুলো কীভাবে ভাগ হবে তা `collection_format:"multi|csv|ssv|tsv|pipes"` দিয়ে উল্লেখ করুন।
- `multi` ও `csv`-এর ক্ষেত্রে ডিফল্টের মানগুলো আলাদা করতে সেমিকোলন ব্যবহার করুন (যেমন, `default=1;2;3`)। Gin অভ্যন্তরীণভাবে এগুলোকে কমায় রূপান্তর করে, যাতে ট্যাগ পার্সারে কোনো অস্পষ্টতা না থাকে।
- `ssv` (স্পেস), `tsv` (ট্যাব) এবং `pipes` (|)-এর ক্ষেত্রে ডিফল্টে সেই ফরম্যাটের স্বাভাবিক বিভাজক ব্যবহার করুন।

উদাহরণ:

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

type Person struct {
  Name      string    `form:"name,default=William"`
  Age       int       `form:"age,default=10"`
  Friends   []string  `form:"friends,default=Will;Bill"`                     // multi/csv: use ; in defaults
  Addresses [2]string `form:"addresses,default=foo bar" collection_format:"ssv"`
  LapTimes  []int     `form:"lap_times,default=1;2;3" collection_format:"csv"`
}

func main() {
  r := gin.Default()
  r.POST("/person", func(c *gin.Context) {
    var req Person
    if err := c.ShouldBind(&req); err != nil { // infers binder by Content-Type
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    c.JSON(http.StatusOK, req)
  })
  _ = r.Run(":8080")
}
```

কোনো বডি ছাড়া POST করলে Gin ডিফল্ট মানগুলো দিয়ে রেসপন্স দেয়:

```sh
curl -X POST http://localhost:8080/person
```

রেসপন্স (উদাহরণ):

```json
{
  "Name": "William",
  "Age": 10,
  "Friends": ["Will", "Bill"],
  "Addresses": ["foo", "bar"],
  "LapTimes": [1, 2, 3]
}
```

টীকা ও সতর্কতা:

- Go-এর স্ট্রাক্ট ট্যাগ সিনট্যাক্সে অপশন আলাদা করতে কমা ব্যবহৃত হয়; তাই ডিফল্ট মানের ভেতরে কমা ব্যবহার করবেন না।
- `multi` ও `csv`-এর ক্ষেত্রে সেমিকোলন ডিফল্ট মানগুলোকে আলাদা করে; তাই এই ফরম্যাটগুলোতে কোনো একক ডিফল্ট মানের ভেতরে সেমিকোলন রাখবেন না।
- `collection_format`-এর মান অবৈধ হলে বাইন্ডিং ত্রুটি ঘটবে।

সংশ্লিষ্ট পরিবর্তন:

- ফর্ম বাইন্ডিংয়ের কালেকশন ফরম্যাটগুলো (`multi`, `csv`, `ssv`, `tsv`, `pipes`) v1.11-এর কাছাকাছি সময়ে উন্নত করা হয়েছে।
- কালেকশনের জন্য ডিফল্ট মান v1.11-এ যোগ করা হয়েছে (PR #4048)।
