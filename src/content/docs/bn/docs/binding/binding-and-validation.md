---
title: "মডেল বাইন্ডিং ও ভ্যালিডেশন"
sidebar:
  order: 1
---

রিকোয়েস্ট বডিকে কোনো টাইপে বাইন্ড করতে মডেল বাইন্ডিং ব্যবহার করুন। বর্তমানে JSON, XML, YAML এবং সাধারণ ফর্মের মান (foo=bar&boo=baz) বাইন্ড করা যায়।

ভ্যালিডেশনের জন্য Gin [**go-playground/validator/v10**](https://github.com/go-playground/validator) ব্যবহার করে। ট্যাগ ব্যবহারের সম্পূর্ণ ডকুমেন্টেশন [এখানে](https://pkg.go.dev/github.com/go-playground/validator/v10#hdr-Baked_In_Validators_and_Tags) দেখুন।

মনে রাখবেন, যেসব ফিল্ড বাইন্ড করতে চান, সেগুলোর প্রতিটিতে সংশ্লিষ্ট বাইন্ডিং ট্যাগ দিতে হবে। যেমন JSON থেকে বাইন্ড করার সময় `json:"fieldname"` দিন।

এছাড়া বাইন্ডিংয়ের জন্য Gin দুই ধরনের মেথড দেয়:
- **ধরন** - Must bind
  - **মেথড** - `Bind`, `BindJSON`, `BindXML`, `BindQuery`, `BindYAML`
  - **আচরণ** - এই মেথডগুলো ভেতরে `MustBindWith` ব্যবহার করে। বাইন্ডিংয়ে এরর হলে `c.AbortWithError(400, err).SetType(ErrorTypeBind)` দিয়ে রিকোয়েস্টটি বাতিল করা হয়। এতে রেসপন্সের স্ট্যাটাস কোড 400 এবং `Content-Type` হেডার `text/plain; charset=utf-8` হয়ে যায়। মনে রাখবেন, এরপর রেসপন্স কোড সেট করতে গেলে এই সতর্কবার্তা আসবে: `[GIN-debug] [WARNING] Headers were already written. Wanted to override status code 400 with 422`। আচরণের ওপর আরও নিয়ন্ত্রণ চাইলে এর বদলে সমতুল্য `ShouldBind` মেথড ব্যবহার করুন।
- **ধরন** - Should bind
  - **মেথড** - `ShouldBind`, `ShouldBindJSON`, `ShouldBindXML`, `ShouldBindQuery`, `ShouldBindYAML`
  - **আচরণ** - এই মেথডগুলো ভেতরে `ShouldBindWith` ব্যবহার করে। বাইন্ডিংয়ে এরর হলে তা ফেরত দেওয়া হয়। এরপর রিকোয়েস্ট ও এরর যথাযথভাবে হ্যান্ডল করার দায়িত্ব ডেভেলপারের।

Bind মেথড ব্যবহার করলে Gin Content-Type হেডার দেখে কোন বাইন্ডার লাগবে তা অনুমান করার চেষ্টা করে। কী বাইন্ড করছেন তা নিশ্চিত জানলে `MustBindWith` বা `ShouldBindWith` ব্যবহার করতে পারেন।

নির্দিষ্ট কিছু ফিল্ড আবশ্যক বলেও উল্লেখ করতে পারেন। কোনো ফিল্ডে `binding:"required"` থাকলে এবং বাইন্ড করার সময় তার মান খালি হলে এরর ফেরত আসবে।

স্ট্রাক্টের কোনো ফিল্ড নিজেই একটি স্ট্রাক্ট (নেস্টেড স্ট্রাক্ট) হলে, সঠিক ভ্যালিডেশনের জন্য সেই স্ট্রাক্টের ফিল্ডগুলোতেও `binding:"required"` দিতে হবে।

```go
// Binding from JSON
type Login struct {
  User     string `form:"user" json:"user" xml:"user"  binding:"required"`
  Password string `form:"password" json:"password" xml:"password" binding:"required"`
}

func main() {
  router := gin.Default()

  // Example for binding JSON ({"user": "manu", "password": "123"})
  router.POST("/loginJSON", func(c *gin.Context) {
    var json Login
    if err := c.ShouldBindJSON(&json); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    
    if json.User != "manu" || json.Password != "123" {
      c.JSON(http.StatusUnauthorized, gin.H{"status": "unauthorized"})
      return
    } 
    
    c.JSON(http.StatusOK, gin.H{"status": "you are logged in"})
  })

  // Example for binding XML (
  //  <?xml version="1.0" encoding="UTF-8"?>
  //  <root>
  //    <user>manu</user>
  //    <password>123</password>
  //  </root>)
  router.POST("/loginXML", func(c *gin.Context) {
    var xml Login
    if err := c.ShouldBindXML(&xml); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    
    if xml.User != "manu" || xml.Password != "123" {
      c.JSON(http.StatusUnauthorized, gin.H{"status": "unauthorized"})
      return
    } 
    
    c.JSON(http.StatusOK, gin.H{"status": "you are logged in"})
  })

  // Example for binding a HTML form (user=manu&password=123)
  router.POST("/loginForm", func(c *gin.Context) {
    var form Login
    // This will infer what binder to use depending on the content-type header.
    if err := c.ShouldBind(&form); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    
    if form.User != "manu" || form.Password != "123" {
      c.JSON(http.StatusUnauthorized, gin.H{"status": "unauthorized"})
      return
    } 
    
    c.JSON(http.StatusOK, gin.H{"status": "you are logged in"})
  })

  // Listen and serve on 0.0.0.0:8080
  router.Run(":8080")
}
```

### নমুনা রিকোয়েস্ট

```sh
$ curl -v -X POST \
  http://localhost:8080/loginJSON \
  -H 'content-type: application/json' \
  -d '{ "user": "manu" }'
> POST /loginJSON HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.51.0
> Accept: */*
> content-type: application/json
> Content-Length: 18
>
* upload completely sent off: 18 out of 18 bytes
< HTTP/1.1 400 Bad Request
< Content-Type: application/json; charset=utf-8
< Date: Fri, 04 Aug 2017 03:51:31 GMT
< Content-Length: 100
<
{"error":"Key: 'Login.Password' Error:Field validation for 'Password' failed on the 'required' tag"}
```

### ভ্যালিডেশন এড়ানো

উপরের `curl` কমান্ড দিয়ে উদাহরণটি চালালে এরর ফেরত আসে। কারণ উদাহরণে `Password`-এর জন্য `binding:"required"` ব্যবহার করা হয়েছে। `Password`-এর জন্য `binding:"-"` ব্যবহার করলে উদাহরণটি আবার চালানোর সময় আর এরর আসবে না।

## আরও দেখুন

- [কাস্টম ভ্যালিডেটর](/bn/docs/binding/custom-validators/)
- [কোয়েরি স্ট্রিং বা POST ডেটা বাইন্ড করা](/bn/docs/binding/bind-query-or-post/)
