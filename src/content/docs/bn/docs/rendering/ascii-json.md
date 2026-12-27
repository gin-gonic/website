---
title: "AsciiJSON"
sidebar:
  order: 4
---

`AsciiJSON` ডেটাকে JSON-এ সিরিয়ালাইজ করে, তবে ASCII নয় এমন সব ক্যারেক্টারকে `\uXXXX` ইউনিকোড এস্কেপ সিকোয়েন্সে রূপান্তর করে। `<` ও `>`-এর মতো HTML-এর বিশেষ ক্যারেক্টারও এস্কেপ করা হয়। ফলে রেসপন্স বডিতে শুধু 7-বিট ASCII ক্যারেক্টার থাকে।

**কখন AsciiJSON ব্যবহার করবেন:**

- আপনার API ব্যবহারকারীদের সম্পূর্ণ ASCII-নিরাপদ রেসপন্স দরকার (যেমন যেসব সিস্টেম UTF-8 এনকোড করা বাইট সামলাতে পারে না)।
- আপনাকে এমন জায়গায় JSON এমবেড করতে হবে যেখানে শুধু ASCII সমর্থিত, যেমন কিছু লগিং সিস্টেম বা পুরোনো ট্রান্সপোর্ট।
- HTML-এ JSON এমবেড করার সময় ইনজেকশনের সমস্যা এড়াতে আপনি `<`, `>` ও `&`-এর মতো ক্যারেক্টার এস্কেপ করা নিশ্চিত করতে চান।

বেশির ভাগ আধুনিক API-র জন্য সাধারণ `c.JSON()`-ই যথেষ্ট, কারণ এটি বৈধ UTF-8 আউটপুট দেয়। ASCII-নিরাপত্তা সুনির্দিষ্টভাবে প্রয়োজন হলেই কেবল `AsciiJSON` ব্যবহার করুন।

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/someJSON", func(c *gin.Context) {
    data := map[string]interface{}{
      "lang": "GO语言",
      "tag":  "<br>",
    }

    // will output : {"lang":"GO\u8bed\u8a00","tag":"\u003cbr\u003e"}
    c.AsciiJSON(http.StatusOK, data)
  })

  // Listen and serve on 0.0.0.0:8080
  router.Run(":8080")
}
```

curl দিয়ে এই এন্ডপয়েন্ট পরীক্ষা করতে পারেন:

```bash
curl http://localhost:8080/someJSON
# Output: {"lang":"GO\u8bed\u8a00","tag":"\u003cbr\u003e"}
```

লক্ষ্য করুন, চীনা অক্ষর `语言`-এর জায়গায় `\u8bed\u8a00` এসেছে এবং `<br>` ট্যাগটি `\u003cbr\u003e` হয়েছে। শুধু ASCII সমর্থন করে এমন যেকোনো পরিবেশে এই রেসপন্স বডি নিরাপদে ব্যবহার করা যায়।
