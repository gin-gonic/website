---
title: "Привязка Multipart/Urlencoded"
sidebar:
  order: 11
---

`ShouldBind` автоматически определяет `Content-Type` и привязывает тела запросов `multipart/form-data` или `application/x-www-form-urlencoded` к структуре. Используйте тег структуры `form` для сопоставления имён полей формы с полями структуры, и `binding:"required"` для обязательных полей.

Это обычно используется для форм входа, страниц регистрации или любых отправок HTML-форм.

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

## Тестирование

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

## Привязка загруженных файлов

При использовании `multipart/form-data` загруженные файлы можно привязать вместе с остальными полями. Используйте `*multipart.FileHeader` (из `mime/multipart`) для одного файла и `[]*multipart.FileHeader` для нескольких файлов с одним именем поля:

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

О сохранении файлов см. [Загрузка файлов](/ru/docs/routing/upload-file/).

## Смотрите также

- [Привязка и валидация](/ru/docs/binding/binding-and-validation/)
- [Привязка HTML-чекбоксов](/ru/docs/binding/bind-html-checkbox/)
