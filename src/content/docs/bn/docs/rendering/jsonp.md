---
title: "JSONP"
sidebar:
  order: 3
---

JSONP (JSON with Padding) হলো CORS সমর্থন আসার আগের ব্রাউজারগুলো থেকে ক্রস-ডোমেইন রিকোয়েস্ট করার একটি কৌশল। এতে JSON রেসপন্সকে একটি JavaScript ফাংশন কলের ভেতরে মোড়ানো হয়। ব্রাউজার একটি `<script>` ট্যাগের মাধ্যমে রেসপন্সটি লোড করে, যার ওপর same-origin policy প্রযোজ্য নয়। এরপর ডেটাকে আর্গুমেন্ট হিসেবে নিয়ে মোড়ানো ফাংশনটি চলে।

আপনি `c.JSONP()` কল করলে Gin `callback` কোয়েরি প্যারামিটার আছে কি না দেখে। থাকলে রেসপন্স বডি `callbackName({"foo":"bar"});` আকারে মোড়ানো হয় এবং `Content-Type` হয় `application/javascript`। কোনো কলব্যাক না দিলে রেসপন্সটি সাধারণ `c.JSON()` কলের মতোই আচরণ করে।

:::note
JSONP একটি পুরোনো কৌশল। আধুনিক অ্যাপ্লিকেশনে এর বদলে [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) ব্যবহার করুন। CORS বেশি নিরাপদ, সব HTTP মেথড সমর্থন করে (শুধু GET নয়) এবং এতে রেসপন্সকে কলব্যাকে মোড়াতে হয় না। খুব পুরোনো ব্রাউজার সমর্থন করতে হলে বা JSONP প্রয়োজন এমন তৃতীয় পক্ষের সিস্টেমের সঙ্গে যুক্ত হতে হলেই কেবল এটি ব্যবহার করুন।
:::

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/JSONP", func(c *gin.Context) {
    data := map[string]interface{}{
      "foo": "bar",
    }

    // The callback name is read from the query string, e.g.:
    // GET /JSONP?callback=x
    // Will output  :   x({"foo":"bar"});
    c.JSONP(http.StatusOK, data)
  })

  // Listen and serve on 0.0.0.0:8080
  router.Run(":8080")
}
```

JSONP ও সাধারণ JSON রেসপন্সের পার্থক্য দেখতে curl দিয়ে পরীক্ষা করুন:

```sh
# With callback -- returns JavaScript
curl "http://localhost:8080/JSONP?callback=handleData"
# Output: handleData({"foo":"bar"});

# Without callback -- returns plain JSON
curl "http://localhost:8080/JSONP"
# Output: {"foo":"bar"}
```

:::caution[নিরাপত্তা বিবেচনা]
কলব্যাক প্যারামিটার ঠিকমতো স্যানিটাইজ করা না হলে JSONP এন্ডপয়েন্ট XSS আক্রমণের ঝুঁকিতে থাকতে পারে। `alert(document.cookie)//`-এর মতো ক্ষতিকর কলব্যাক মান যেকোনো JavaScript ইনজেক্ট করতে পারে। Gin কলব্যাকের নাম স্যানিটাইজ করে এই ঝুঁকি কমায়, অর্থাৎ ইনজেকশনে ব্যবহার হতে পারে এমন ক্যারেক্টার সরিয়ে দেয়। তবু JSONP এন্ডপয়েন্ট শুধু সংবেদনশীল নয় এমন, কেবল পড়ার উপযোগী ডেটার জন্য সীমিত রাখুন। কারণ ওয়েবের যেকোনো পেজ `<script>` ট্যাগের মাধ্যমে আপনার JSONP এন্ডপয়েন্ট লোড করতে পারে।
:::

## আরও দেখুন

- [XML/JSON/YAML/ProtoBuf রেন্ডারিং](/bn/docs/rendering/rendering/)
- [SecureJSON](/bn/docs/rendering/secure-json/)
- [AsciiJSON](/bn/docs/rendering/ascii-json/)
- [PureJSON](/bn/docs/rendering/pure-json/)
