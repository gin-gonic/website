---
title: "Uso del método QUERY"
sidebar:
  order: 11
---

`QUERY` es el método HTTP seguro e idempotente definido por el [RFC 10008](https://www.rfc-editor.org/info/rfc10008/). A diferencia de `GET`, lleva la consulta en el cuerpo de la solicitud. Gin lo admite con `router.QUERY` (v1.13+).

Úsalo cuando una consulta sea demasiado larga o compleja para una URL, pero la solicitud solo lea datos y `POST` resulte engañoso. `ShouldBind` elige el enlace según la cabecera `Content-Type`, por lo que el mismo handler acepta cuerpos JSON y codificados como URL.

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

## Pruébalo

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

## La constante `gin.MethodQuery`

La biblioteca estándar aún no define una constante para este método, por lo que Gin proporciona `gin.MethodQuery`. Úsala donde se espere un nombre de método, por ejemplo, al crear una solicitud en una prueba:

```go
body := strings.NewReader(`{"term":"gin"}`)
req := httptest.NewRequest(gin.MethodQuery, "/search", body)
req.Header.Set("Content-Type", "application/json")
```

## `Any` incluye QUERY

`router.Any` también registra `QUERY`, junto con los métodos HTTP estándar. Como `QUERY` es seguro e idempotente, un handler registrado con `Any` no debe cambiar ningún estado cuando procesa una solicitud `QUERY`.

:::caution
Registrar `router.Any` y `router.QUERY` en la misma ruta provoca un panic al iniciar, porque la ruta `QUERY` ya existe. Si agregas `QUERY` a una ruta que usa `Any`, registra uno por uno los métodos que necesites.
:::

## Usar QUERY a través de una interfaz

`*gin.Engine` y `*gin.RouterGroup` tienen el método `QUERY`, pero la interfaz `gin.IRoutes` no lo incluye. Si solo tienes un valor `gin.IRoutes`, haz primero una aserción a `gin.IQueryRoutes`:

```go
func register(routes gin.IRoutes) {
  if q, ok := routes.(gin.IQueryRoutes); ok {
    q.QUERY("/search", searching)
  }
}
```

## Ver también

- [Uso de métodos HTTP](/es/docs/routing/http-method/)
- [Enlazar cadena de consulta o datos post](/es/docs/binding/bind-query-or-post/)
- [Mejores prácticas de seguridad](/es/docs/middleware/security-guide/)
