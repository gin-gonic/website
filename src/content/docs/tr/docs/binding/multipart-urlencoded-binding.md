---
title: "Multipart/Urlencoded bağlama"
sidebar:
  order: 11
---

`ShouldBind`, `Content-Type`'ı otomatik olarak algılar ve `multipart/form-data` veya `application/x-www-form-urlencoded` istek gövdelerini bir struct'a bağlar. Form alan adlarını struct alanlarıyla eşleştirmek için `form` struct etiketini, zorunlu alanları uygulamak için `binding:"required"` etiketini kullanın.

Bu genellikle giriş formları, kayıt sayfaları veya herhangi bir HTML form gönderimi için kullanılır.

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

type LoginForm struct {
  User     string `form:"user" binding:"required"`
  Password string `form:"password" binding:"required"`
}

func main() {
  router := gin.Default()

  router.POST("/login", func(c *gin.Context) {
    var form LoginForm
    // ShouldBind automatically selects the right binding based on Content-Type
    if err := c.ShouldBind(&form); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }

    if form.User == "user" && form.Password == "password" {
      c.JSON(http.StatusOK, gin.H{"status": "you are logged in"})
    } else {
      c.JSON(http.StatusUnauthorized, gin.H{"status": "unauthorized"})
    }
  })

  router.Run(":8080")
}
```

## Test et

```sh
# Multipart form
curl -X POST http://localhost:8080/login \
  -F "user=user" -F "password=password"
# Output: {"status":"you are logged in"}

# URL-encoded form
curl -X POST http://localhost:8080/login \
  -d "user=user&password=password"
# Output: {"status":"you are logged in"}

# Wrong credentials
curl -X POST http://localhost:8080/login \
  -d "user=wrong&password=wrong"
# Output: {"status":"unauthorized"}

# Missing required field
curl -X POST http://localhost:8080/login \
  -d "user=user"
# Output: {"error":"Key: 'LoginForm.Password' Error:Field validation for 'Password' failed on the 'required' tag"}
```

## Yüklenen dosyaları bağlama

`multipart/form-data` ile yüklenen dosyaları diğer alanlarla birlikte bağlayabilirsiniz. Tek dosya için `*multipart.FileHeader` (`mime/multipart` paketinden), aynı alan adındaki birden fazla dosya için `[]*multipart.FileHeader` kullanın:

```go
type ProfileForm struct {
  Name   string                  `form:"name" binding:"required"`
  Avatar *multipart.FileHeader   `form:"avatar" binding:"required"`
  Photos []*multipart.FileHeader `form:"photos"`
}

router.POST("/profile", func(c *gin.Context) {
  var form ProfileForm
  if err := c.ShouldBind(&form); err != nil {
    c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
    return
  }

  c.JSON(http.StatusOK, gin.H{
    "name":   form.Name,
    "avatar": form.Avatar.Filename,
    "photos": len(form.Photos),
  })
})
```

```sh
curl -X POST http://localhost:8080/profile \
  -F "name=gopher" \
  -F "avatar=@avatar.png" \
  -F "photos=@photo1.png" -F "photos=@photo2.png"
# Output: {"avatar":"avatar.png","name":"gopher","photos":2}
```

Dosyaları kaydetmek için [Dosya yükleme](/tr/docs/routing/upload-file/) sayfasına bakın.

## Ayrıca bakınız

- [Bağlama ve doğrulama](/tr/docs/binding/binding-and-validation/)
- [HTML checkbox bağlama](/tr/docs/binding/bind-html-checkbox/)
