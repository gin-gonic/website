---
title: "تكوين HTTP مخصص"
sidebar:
  order: 1
---

بشكل افتراضي، `router.Run()` يبدأ خادم HTTP أساسي. للاستخدام في الإنتاج، قد تحتاج لتخصيص المهلات الزمنية أو حدود الترويسات أو إعدادات TLS. يمكنك القيام بذلك بإنشاء `http.Server` خاص بك وتمرير موجّه Gin كـ `Handler`.

## الاستخدام الأساسي

مرر موجّه Gin مباشرة إلى `http.ListenAndServe`:

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  http.ListenAndServe(":8080", router)
}
```

## مع إعدادات خادم مخصصة

أنشئ هيكل `http.Server` لتكوين مهلات القراءة/الكتابة وخيارات أخرى:

```go
package main

import (
  "net/http"
  "time"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  s := &http.Server{
    Addr:              ":8080",
    Handler:           router,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      10 * time.Second,
    MaxHeaderBytes:    1 << 20,
  }
  s.ListenAndServe()
}
```

## مهلة قراءة الترويسات (v1.13+)

إذا كنت تحتاج فقط إلى تحديد مدة انتظار الخادم لترويسات الطلب، فلا حاجة إلى إنشاء `http.Server` خاص بك. اضبط `Engine.ReadHeaderTimeout`، الذي ينطبق على الخوادم التي تبدأ عبر `Run` و`RunTLS` و`RunUnix` و`RunFd` و`RunListener`:

```go
router := gin.Default()
router.ReadHeaderTimeout = 5 * time.Second
router.Run(":8080")
```

القيمة الافتراضية هي 10 ثوانٍ، وهي تحمي من هجمات Slowloris. تستخدم القيمة صفر أو أي قيمة سالبة القيمة الافتراضية أيضاً، لذلك لا يمكنك تعطيل المهلة بهذه الطريقة. لا يطبّق Gin هذا الإعداد على `http.Server` الذي تنشئه بنفسك: اضبط حقل `ReadHeaderTimeout` الخاص به كما في المثال أعلاه.

## اختبره

```sh
curl http://localhost:8080/ping
# Output: pong
```

## انظر أيضاً

- [إعادة التشغيل أو الإيقاف بأمان](/ar/docs/server-config/graceful-restart-or-stop/)
- [تشغيل خدمات متعددة](/ar/docs/server-config/run-multiple-service/)
