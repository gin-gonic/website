---
title: "استخدام طريقة QUERY"
sidebar:
  order: 11
---

`QUERY` هي طريقة HTTP آمنة ومتساوية القوى (idempotent) يعرّفها [RFC 10008](https://www.rfc-editor.org/info/rfc10008/). على عكس `GET`، تحمل الاستعلام في جسم الطلب. يدعمها Gin عبر `router.QUERY` (v1.13+).

استخدمها عندما يكون الاستعلام أطول أو أكثر تعقيداً من أن يوضع في عنوان URL، لكن الطلب يقرأ البيانات فقط ويكون استخدام `POST` مضللاً. يختار `ShouldBind` طريقة الربط بناءً على ترويسة `Content-Type`، لذلك يقبل المعالج نفسه أجسام JSON والأجسام المُرمّزة بصيغة URL.

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

type SearchQuery struct {
  Term  string `json:"term" form:"term" binding:"required"`
  Limit int    `json:"limit" form:"limit"`
}

func main() {
  router := gin.Default()

  router.QUERY("/search", func(c *gin.Context) {
    var query SearchQuery
    // Uses the json or form tags, depending on Content-Type
    if err := c.ShouldBind(&query); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }

    c.JSON(http.StatusOK, gin.H{"term": query.Term, "limit": query.Limit})
  })

  router.Run(":8080")
}
```

## اختبره

```sh
# JSON body
curl -X QUERY http://localhost:8080/search \
  -H "Content-Type: application/json" \
  -d '{"term":"gin","limit":10}'
# Output: {"limit":10,"term":"gin"}

# URL-encoded body
curl -X QUERY http://localhost:8080/search \
  -d "term=gin&limit=10"
# Output: {"limit":10,"term":"gin"}
```

## الثابت `gin.MethodQuery`

لا تعرّف المكتبة القياسية ثابتاً لهذه الطريقة بعد، لذلك يوفر Gin الثابت `gin.MethodQuery`. استخدمه حيثما يُتوقع اسم طريقة، مثلاً عند إنشاء طلب في اختبار:

```go
body := strings.NewReader(`{"term":"gin"}`)
req := httptest.NewRequest(gin.MethodQuery, "/search", body)
req.Header.Set("Content-Type", "application/json")
```

## `Any` تشمل QUERY

تسجّل `router.Any` أيضاً `QUERY` إلى جانب طرق HTTP القياسية. ولأن `QUERY` آمنة ومتساوية القوى، يجب ألا يغيّر المعالج المسجّل باستخدام `Any` أي حالة عند معالجة طلب `QUERY`.

:::caution
يؤدي تسجيل `router.Any` و`router.QUERY` على المسار نفسه إلى حدوث panic عند بدء التشغيل، لأن مسار `QUERY` موجود بالفعل. إذا أضفت `QUERY` إلى مسار يستخدم `Any`، فسجّل الطرق التي تحتاجها واحدة تلو الأخرى.
:::

## استخدام QUERY عبر واجهة

يملك `*gin.Engine` و`*gin.RouterGroup` الطريقة `QUERY`، لكن الواجهة `gin.IRoutes` لا تتضمنها. إذا كانت لديك قيمة `gin.IRoutes` فقط، فحوّلها أولاً إلى `gin.IQueryRoutes`:

```go
func register(routes gin.IRoutes) {
  if q, ok := routes.(gin.IQueryRoutes); ok {
    q.QUERY("/search", searching)
  }
}
```

## انظر أيضاً

- [استخدام طرق HTTP](/ar/docs/routing/http-method/)
- [ربط سلسلة الاستعلام أو بيانات الإرسال](/ar/docs/binding/bind-query-or-post/)
- [أفضل ممارسات الأمان](/ar/docs/middleware/security-guide/)
