---
title: "البناء بدون قاعدة validateFn"
sidebar:
  order: 3
---

يتحقق Gin من الطلبات باستخدام [validator](https://github.com/go-playground/validator). تستدعي قاعدة `validateFn` دالة باسم لا يُعرف إلا أثناء التشغيل، لذلك يضطر رابط Go إلى إبقاء كل الدوال المُصدَّرة في الملف الثنائي، حتى التي لا يستخدمها أحد.

إذا كنت لا تستخدم هذه القاعدة، يمكنك استبعادها بوسم البناء `validator_novalidatefn` (v1.13+) والحصول على ملف ثنائي أصغر.

## كيفية البناء بدون validateFn

مرّر الوسم `validator_novalidatefn` إلى `go build`:

```sh
go build -tags=validator_novalidatefn .
```

يمكنك دمجه مع `nomsgpack` لتقليل الحجم أكثر:

```sh
go build -tags=validator_novalidatefn,nomsgpack .
```

وفقاً لوثائق Gin، يقلل الأمر الأول حجم تطبيق صغير يستدعي `ShouldBindJSON` بأكثر من الربع، ويجعله الجمع بين الوسمين أقل من نصف الحجم الأصلي. يعتمد التوفير في تطبيقك على تبعياته الأخرى.

## ما الذي يتغير

تعمل جميع قواعد التحقق الأخرى كما في السابق. تتأثر قاعدة `validateFn` فقط. يعمل الكود التالي في البناء القياسي، لكنه يسبب panic أثناء التحقق عند بنائه باستخدام `validator_novalidatefn`:

```go
package main

import (
  "errors"
  "net/http"

  "github.com/gin-gonic/gin"
)

type Status string

func (s Status) Validate() error {
  if s != "open" && s != "closed" {
    return errors.New("unknown status")
  }
  return nil
}

type Ticket struct {
  // Calls Status.Validate
  Status Status `json:"status" binding:"validateFn"`
}

func main() {
  router := gin.Default()

  router.POST("/tickets", func(c *gin.Context) {
    var ticket Ticket
    if err := c.ShouldBindJSON(&ticket); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    c.JSON(http.StatusOK, gin.H{"status": ticket.Status})
  })

  router.Run(":8080")
}
```

:::caution
ينجح البناء حتى لو كان الكود يستخدم `validateFn`. يحدث panic فقط عند تنفيذ القاعدة، وتحوّله وسيطة Recovery في Gin إلى استجابة `500`. ابحث عن `validateFn` في الكود والتبعيات قبل استخدام هذا الوسم.
:::

## التحقق من النتيجة

```sh
# Standard build
go build -o gin-app .
ls -lh gin-app

# Build without validateFn
go build -tags=validator_novalidatefn -o gin-app-novalidatefn .
ls -lh gin-app-novalidatefn
```

لمزيد من المعلومات، راجع [طلب السحب في validator](https://github.com/go-playground/validator/pull/1542).

## انظر أيضاً

- [البناء بدون MsgPack](/ar/docs/build-tags/nomsgpack/)
- [ربط النموذج والتحقق](/ar/docs/binding/binding-and-validation/)
