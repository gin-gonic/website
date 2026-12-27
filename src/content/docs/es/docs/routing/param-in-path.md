---
title: "Parámetros en la ruta"
sidebar:
  order: 2
---

Gin admite dos tipos de parámetros de ruta que permiten capturar valores directamente de la URL:

- **`:name`** — coincide con un solo segmento de ruta. Por ejemplo, `/user/:name` coincide con `/user/john` pero **no** coincide con `/user/` ni `/user`.
- **`*action`** — coincide con todo lo que sigue después del prefijo, incluidas las barras. Por ejemplo, `/user/:name/*action` coincide con `/user/john/send` y `/user/john/`. El valor capturado incluye la `/` inicial.

Usa `c.Param("name")` para obtener el valor de un parámetro de ruta dentro de tu handler.

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  // This handler will match /user/john but will not match /user/ or /user
  router.GET("/user/:name", func(c *gin.Context) {
    name := c.Param("name")
    c.String(http.StatusOK, "Hello %s", name)
  })

  // However, this one will match /user/john/ and also /user/john/send
  // If no other routers match /user/john, it will redirect to /user/john/
  router.GET("/user/:name/*action", func(c *gin.Context) {
    name := c.Param("name")
    action := c.Param("action")
    message := name + " is " + action
    c.String(http.StatusOK, message)
  })

  router.Run(":8080")
}
```

## Pruébalo

```sh
# Single parameter -- matches :name
curl http://localhost:8080/user/john
# Output: Hello john

# Wildcard parameter -- matches :name and *action
curl http://localhost:8080/user/john/send
# Output: john is /send

# Trailing slash is captured by the wildcard
curl http://localhost:8080/user/john/
# Output: john is /
```

:::note
El valor del comodín `*action` siempre incluye la `/` inicial. En el ejemplo anterior, `c.Param("action")` devuelve `/send`, no `send`.
:::

:::caution
Los comodines en la misma posición de la ruta deben usar el mismo nombre. Por ejemplo, registrar `/user/:name` y `/user/:id/profile` hace que Gin genere un panic al iniciar. Las rutas que comparten el nombre, como `/user/:name` y `/user/:name/*action`, funcionan juntas.
:::

## Ver también

- [Parámetros de cadena de consulta](/es/docs/routing/querystring-param/)
- [Consulta y formulario post](/es/docs/routing/query-and-post-form/)
