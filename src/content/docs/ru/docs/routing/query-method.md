---
title: "Использование метода QUERY"
sidebar:
  order: 11
---

`QUERY` — безопасный и идемпотентный HTTP-метод, определённый в [RFC 10008](https://www.rfc-editor.org/info/rfc10008/). В отличие от `GET`, он передаёт запрос в теле. Gin поддерживает его через `router.QUERY` (v1.13+).

Используйте его, когда параметры поиска слишком длинные или сложные для URL, но запрос только читает данные и `POST` вводил бы в заблуждение. `ShouldBind` выбирает привязку по заголовку `Content-Type`, поэтому один обработчик принимает тела в формате JSON и URL-encoded.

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

## Тестирование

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

## Константа `gin.MethodQuery`

В стандартной библиотеке пока нет константы для этого метода, поэтому Gin предоставляет `gin.MethodQuery`. Используйте её везде, где ожидается имя метода, например при создании запроса в тесте:

```go
body := strings.NewReader(`{"term":"gin"}`)
req := httptest.NewRequest(gin.MethodQuery, "/search", body)
req.Header.Set("Content-Type", "application/json")
```

## `Any` включает QUERY

`router.Any` регистрирует `QUERY` вместе со стандартными HTTP-методами. Поскольку `QUERY` безопасен и идемпотентен, обработчик, зарегистрированный через `Any`, не должен изменять состояние при обработке запроса `QUERY`.

:::caution
Регистрация `router.Any` и `router.QUERY` на одном пути вызывает panic при запуске, потому что маршрут `QUERY` уже существует. Если вы добавляете `QUERY` к пути, где используется `Any`, зарегистрируйте нужные методы по отдельности.
:::

## Использование QUERY через интерфейс

У `*gin.Engine` и `*gin.RouterGroup` есть метод `QUERY`, но интерфейс `gin.IRoutes` его не включает. Если у вас есть только значение `gin.IRoutes`, сначала приведите его к `gin.IQueryRoutes`:

```go
func register(routes gin.IRoutes) {
  if q, ok := routes.(gin.IQueryRoutes); ok {
    q.QUERY("/search", searching)
  }
}
```

## Смотрите также

- [Использование HTTP-методов](/ru/docs/routing/http-method/)
- [Привязка строки запроса или POST-данных](/ru/docs/binding/bind-query-or-post/)
- [Лучшие практики безопасности](/ru/docs/middleware/security-guide/)
