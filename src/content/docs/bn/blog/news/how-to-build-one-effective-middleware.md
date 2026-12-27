---
title: "কীভাবে একটি কার্যকর মিডলওয়্যার তৈরি করবেন"
linkTitle: "কীভাবে একটি কার্যকর মিডলওয়্যার তৈরি করবেন"
lastUpdated: 2019-02-26
---

## গঠনগত অংশ

মিডলওয়্যার সাধারণত দুটি অংশ নিয়ে গঠিত:

- প্রথম অংশটি একবারই চলে, যখন আপনি মিডলওয়্যারটি ইনিশিয়ালাইজ করেন। এখানেই গ্লোবাল অবজেক্ট, কনফিগারেশনের লজিক ইত্যাদি সেট আপ করা হয়—অর্থাৎ অ্যাপ্লিকেশনের পুরো জীবনকালে যা কেবল একবার করা দরকার।

- দ্বিতীয় অংশটি প্রতিটি রিকোয়েস্টে চলে। যেমন, একটি ডেটাবেস মিডলওয়্যারে আপনি গ্লোবাল ডেটাবেস অবজেক্টটি রিকোয়েস্টের কনটেক্সটে ইনজেক্ট করবেন। একবার কনটেক্সটে থাকলে অন্যান্য মিডলওয়্যার ও আপনার হ্যান্ডলার ফাংশন সেটি নিয়ে ব্যবহার করতে পারে।

```go
func funcName(params string) gin.HandlerFunc {
  // <---
  // This is part one
  // --->
  // Example initialization: validate input params
  if err := check(params); err != nil {
      panic(err)
  }

  return func(c *gin.Context) {
    // <---
    // This is part two
    // --->
    // Example execution per request: inject into context
    c.Set("TestVar", params)
    c.Next()
  }
}
```

## যেভাবে চলে

নিচের উদাহরণ কোডটি দেখা যাক:

```go
func main() {
  router := gin.Default()

  router.Use(globalMiddleware())

  router.GET("/rest/n/api/*some", mid1(), mid2(), handler)

  router.Run()
}

func globalMiddleware() gin.HandlerFunc {
  fmt.Println("globalMiddleware...1")

  return func(c *gin.Context) {
    fmt.Println("globalMiddleware...2")
    c.Next()
    fmt.Println("globalMiddleware...3")
  }
}

func handler(c *gin.Context) {
  fmt.Println("exec handler.")
}

func mid1() gin.HandlerFunc {
  fmt.Println("mid1...1")

  return func(c *gin.Context) {

    fmt.Println("mid1...2")
    c.Next()
    fmt.Println("mid1...3")
  }
}

func mid2() gin.HandlerFunc {
  fmt.Println("mid2...1")

  return func(c *gin.Context) {
    fmt.Println("mid2...2")
    c.Next()
    fmt.Println("mid2...3")
  }
}
```

ওপরের [গঠনগত অংশ](#গঠনগত-অংশ) বিভাগ অনুযায়ী, Gin প্রসেস চালু করলে প্রতিটি মিডলওয়্যারের **প্রথম অংশ** আগে চলে এবং নিচের তথ্য প্রিন্ট করে:

```go
globalMiddleware...1
mid1...1
mid2...1
```

ইনিশিয়ালাইজেশনের ক্রম হলো:

```go
globalMiddleware...1
    |
    v
mid1...1
    |
    v
mid2...1
```

আপনি রিকোয়েস্ট পাঠালে—যেমন `curl -v localhost:8080/rest/n/api/some`—প্রতিটি মিডলওয়্যারের **দ্বিতীয় অংশ** ক্রমানুসারে চলে এবং নিচের আউটপুট দেয়:

```go
globalMiddleware...2
mid1...2
mid2...2
exec handler.
mid2...3
mid1...3
globalMiddleware...3
```

অন্যভাবে বললে, চলার ক্রম হলো:

```go
globalMiddleware...2
    |
    v
mid1...2
    |
    v
mid2...2
    |
    v
exec handler.
    |
    v
mid2...3
    |
    v
mid1...3
    |
    v
globalMiddleware...3
```
