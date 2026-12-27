---
title: "ملفات تعريف الارتباط"
sidebar:
  order: 7
---

يوفر Gin دوال مساعدة لتعيين ملفات تعريف الارتباط (cookies) الخاصة بـ HTTP في الاستجابة وقراءتها من الطلب.

### معاملات `SetCookie`

توقيع الدالة `c.SetCookie()` هو:

```go
c.SetCookie(name, value string, maxAge int, path, domain string, secure, httpOnly bool)
```

| المعامل | الوصف |
|------------|-------------|
| `name`     | اسم ملف تعريف الارتباط (المفتاح). |
| `value`    | قيمة ملف تعريف الارتباط. |
| `maxAge`   | مدة الصلاحية **بالثواني**. عيّنها إلى `-1` لحذف ملف تعريف الارتباط، أو إلى `0` لجعله ملف تعريف ارتباط للجلسة (يُحذف عند إغلاق المتصفح). |
| `path`     | مسار URL الذي يكون ملف تعريف الارتباط صالحاً له. استخدم `"/"` لإتاحته في الموقع بأكمله. |
| `domain`   | النطاق الذي يقتصر عليه ملف تعريف الارتباط (مثل `"example.com"`). استخدم `"localhost"` أثناء التطوير. |
| `secure`   | عندما تكون القيمة `true`، يُرسَل ملف تعريف الارتباط عبر اتصالات **HTTPS** فقط. **عيّنها إلى `true` في الإنتاج.** |
| `httpOnly` | عندما تكون القيمة `true`، لا يمكن لـ JavaScript من جانب العميل (`document.cookie`) الوصول إلى ملف تعريف الارتباط، مما يساعد على منع هجمات XSS. **عيّنها إلى `true` في الإنتاج.** |

:::tip[توصية للإنتاج]
في بيئات الإنتاج، عيّن `Secure: true` و`HttpOnly: true` و`SameSite: Strict` (أو `Lax`) لتقليل التعرض لهجمات تزوير الطلبات عبر المواقع (CSRF) والبرمجة النصية عبر المواقع (XSS).
:::

### تعيين ملف تعريف الارتباط وقراءته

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

### جرّبها

```bash
# First request -- no cookie sent, server sets one
curl -v http://localhost:8080/cookie
# Look for "Set-Cookie: gin_cookie=test" in the response headers

# Second request -- send the cookie back
curl -v --cookie "gin_cookie=test" http://localhost:8080/cookie
# Server logs: Cookie value: test
```

### حذف ملف تعريف الارتباط

احذف ملف تعريف الارتباط بتعيين مدة الصلاحية إلى `-1`.

```go
c.SetCookie("gin_cookie", "test", -1, "/", "localhost", false, true)
```

### تعيين ملف تعريف الارتباط عبر http.Cookie (v1.11+)

يدعم Gin أيضاً تعيين ملفات تعريف الارتباط باستخدام `*http.Cookie`، مما يتيح الوصول إلى حقول مثل `Expires` و`MaxAge` و`SameSite` و`Partitioned`.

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

## انظر أيضاً

- [ترويسات الأمان](/ar/docs/middleware/security-headers/)
