---
title: "কুকি"
sidebar:
  order: 7
---

রেসপন্সে HTTP কুকি সেট করা এবং রিকোয়েস্ট থেকে কুকি পড়ার জন্য Gin সহায়ক মেথড দেয়।

### `SetCookie`-এর প্যারামিটার

`c.SetCookie()` মেথডের সিগনেচার হলো:

```go
c.SetCookie(name, value string, maxAge int, path, domain string, secure, httpOnly bool)
```

| প্যারামিটার  | বিবরণ |
|------------|-------------|
| `name`     | কুকির নাম (কী)। |
| `value`    | কুকির মান। |
| `maxAge`   | মেয়াদকাল, **সেকেন্ডে**। কুকি মুছতে `-1` সেট করুন, অথবা সেশন কুকি করতে `0` সেট করুন (ব্রাউজার বন্ধ হলে মুছে যায়)। |
| `path`     | যে URL পাথের জন্য কুকিটি বৈধ। পুরো সাইটে ব্যবহারযোগ্য করতে `"/"` ব্যবহার করুন। |
| `domain`   | যে ডোমেইনের মধ্যে কুকিটি সীমাবদ্ধ (যেমন `"example.com"`)। ডেভেলপমেন্টের সময় `"localhost"` ব্যবহার করুন। |
| `secure`   | `true` হলে কুকি শুধু **HTTPS** সংযোগে পাঠানো হয়। **প্রোডাকশনে এটি `true` সেট করুন।** |
| `httpOnly` | `true` হলে ক্লায়েন্ট-সাইড JavaScript (`document.cookie`) কুকিটি অ্যাক্সেস করতে পারে না, যা XSS আক্রমণ ঠেকাতে সাহায্য করে। **প্রোডাকশনে এটি `true` সেট করুন।** |

:::tip[প্রোডাকশনের জন্য পরামর্শ]
প্রোডাকশন ডিপ্লয়মেন্টে `Secure: true`, `HttpOnly: true` এবং `SameSite: Strict` (বা `Lax`) সেট করুন। এতে ক্রস-সাইট রিকোয়েস্ট ফোরজারি (CSRF) ও ক্রস-সাইট স্ক্রিপ্টিং (XSS) আক্রমণের ঝুঁকি কমে।
:::

### কুকি সেট করা ও পড়া

```go
import (
  "fmt"

  "github.com/gin-gonic/gin"
)

func main() {

  router := gin.Default()

  router.GET("/cookie", func(c *gin.Context) {

    cookie, err := c.Cookie("gin_cookie")

    if err != nil {
      cookie = "NotSet"
      c.SetCookie("gin_cookie", "test", 3600, "/", "localhost", false, true)
    }

    fmt.Printf("Cookie value: %s \n", cookie)
  })

  router.Run()
}
```

### চেষ্টা করে দেখুন

```bash
# First request -- no cookie sent, server sets one
curl -v http://localhost:8080/cookie
# Look for "Set-Cookie: gin_cookie=test" in the response headers

# Second request -- send the cookie back
curl -v --cookie "gin_cookie=test" http://localhost:8080/cookie
# Server logs: Cookie value: test
```

### কুকি মুছে ফেলা

max age-এর মান `-1` সেট করে কুকি মুছে ফেলুন।

```go
c.SetCookie("gin_cookie", "test", -1, "/", "localhost", false, true)
```

### http.Cookie দিয়ে কুকি সেট করা (v1.11+)

Gin `*http.Cookie` ব্যবহার করেও কুকি সেট করতে দেয়। এতে `Expires`, `MaxAge`, `SameSite` ও `Partitioned`-এর মতো ফিল্ড ব্যবহার করা যায়।

```go
import (
  "net/http"
  "time"
  "github.com/gin-gonic/gin"
)

func main() {
  r := gin.Default()
  r.GET("/set-cookie", func(c *gin.Context) {
    c.SetCookieData(&http.Cookie{
      Name:   "session_id",
      Value:  "abc123",
      Path:   "/",
      Domain:   "localhost",
      Expires:  time.Now().Add(24 * time.Hour),
      MaxAge:   86400,
      Secure:   true,
      HttpOnly: true,
      SameSite: http.SameSiteLaxMode,
      // Partitioned: true, // Go 1.22+
    })
    c.String(http.StatusOK, "ok")
  })
  r.Run(":8080")
}
```

## আরও দেখুন

- [সিকিউরিটি হেডার](/bn/docs/middleware/security-headers/)
