---
title: "SecureJSON"
sidebar:
  order: 2
---

`SecureJSON` **JSON hijacking** নামে পরিচিত এক ধরনের দুর্বলতা থেকে সুরক্ষা দেয়। পুরোনো ব্রাউজারে (মূলত Internet Explorer 9 ও তার আগের সংস্করণে) কোনো ক্ষতিকর পেজ ভুক্তভোগীর JSON API এন্ডপয়েন্টের দিকে নির্দেশ করা একটি `<script>` ট্যাগ রাখতে পারত। সেই এন্ডপয়েন্ট টপ-লেভেল JSON অ্যারে (যেমন `["secret","data"]`) ফেরত দিলে ব্রাউজার সেটিকে JavaScript হিসেবে চালাত। `Array` কনস্ট্রাক্টর ওভাররাইড করে আক্রমণকারী পার্স করা মানগুলো হাতিয়ে নিতে এবং সংবেদনশীল ডেটা তৃতীয় পক্ষের সার্ভারে পাচার করতে পারত।

**SecureJSON কীভাবে এটি প্রতিরোধ করে:**

রেসপন্সের ডেটা JSON অ্যারে হলে `SecureJSON` রেসপন্স বডির শুরুতে এমন একটি প্রিফিক্স যোগ করে, যা পার্স করা যায় না। ডিফল্টভাবে এটি `while(1);`। ফলে `<script>` ট্যাগের মাধ্যমে রেসপন্সটি লোড করলে ব্রাউজারের JavaScript ইঞ্জিন অসীম লুপে পড়ে যায় এবং ডেটা আর পাওয়া যায় না। বৈধ API ব্যবহারকারীরা (`fetch`, `XMLHttpRequest` বা যেকোনো HTTP ক্লায়েন্ট দিয়ে) মূল রেসপন্স বডি পড়ে এবং পার্স করার আগে সহজেই প্রিফিক্সটি বাদ দিতে পারে।

Google-এর API-গুলো `)]}'\n` দিয়ে একই ধরনের কৌশল ব্যবহার করে, আর Facebook ব্যবহার করে `for(;;);`। আপনি `router.SecureJsonPrefix()` দিয়ে প্রিফিক্সটি কাস্টমাইজ করতে পারেন।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  // You can also use your own secure json prefix
  // router.SecureJsonPrefix(")]}',\n")

  router.GET("/someJSON", func(c *gin.Context) {
    names := []string{"lena", "austin", "foo"}

    // Will output  :   while(1);["lena","austin","foo"]
    c.SecureJSON(http.StatusOK, names)
  })

  // Listen and serve on 0.0.0.0:8080
  router.Run(":8080")
}
```

:::note
আধুনিক ব্রাউজারে এই দুর্বলতা দূর করা হয়েছে। তাই পুরোনো ব্রাউজার সমর্থন করতে হলে বা আপনার নিরাপত্তা নীতিতে বহুস্তরীয় সুরক্ষা বাধ্যতামূলক হলেই মূলত `SecureJSON` প্রাসঙ্গিক। বেশির ভাগ নতুন API-র জন্য সাধারণ `c.JSON()`-ই যথেষ্ট।
:::
