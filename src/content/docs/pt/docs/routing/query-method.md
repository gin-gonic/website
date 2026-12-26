---
title: "Usando o método QUERY"
sidebar:
  order: 11
---

`QUERY` é o método HTTP seguro e idempotente definido pela [RFC 10008](https://www.rfc-editor.org/info/rfc10008/). Diferente do `GET`, ele leva a consulta no corpo da requisição. O Gin oferece suporte a ele com `router.QUERY` (v1.13+).

Use-o quando uma consulta for longa ou estruturada demais para uma URL, mas a requisição apenas ler dados e `POST` for enganoso. `ShouldBind` escolhe o binding pelo cabeçalho `Content-Type`, então o mesmo handler aceita corpos JSON e codificados como URL.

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

## Teste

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

## A constante `gin.MethodQuery`

A biblioteca padrão ainda não define uma constante para este método, então o Gin fornece `gin.MethodQuery`. Use-a onde um nome de método for esperado, por exemplo, ao criar uma requisição em um teste:

```go
body := strings.NewReader(`{"term":"gin"}`)
req := httptest.NewRequest(gin.MethodQuery, "/search", body)
req.Header.Set("Content-Type", "application/json")
```

## `Any` inclui QUERY

`router.Any` também registra `QUERY`, junto com os métodos HTTP padrão. Como `QUERY` é seguro e idempotente, um handler registrado com `Any` não deve alterar nenhum estado ao processar uma requisição `QUERY`.

:::caution
Registrar `router.Any` e `router.QUERY` no mesmo caminho causa um panic na inicialização, porque a rota `QUERY` já existe. Se você adicionar `QUERY` a um caminho que usa `Any`, registre individualmente os métodos de que precisa.
:::

## Usando QUERY por meio de uma interface

`*gin.Engine` e `*gin.RouterGroup` têm o método `QUERY`, mas a interface `gin.IRoutes` não o inclui. Se você tiver apenas um valor `gin.IRoutes`, faça primeiro uma asserção para `gin.IQueryRoutes`:

```go
func register(routes gin.IRoutes) {
  if q, ok := routes.(gin.IQueryRoutes); ok {
    q.QUERY("/search", searching)
  }
}
```

## Veja também

- [Usando métodos HTTP](/pt/docs/routing/http-method/)
- [Vincular query string ou dados post](/pt/docs/binding/bind-query-or-post/)
- [Melhores Práticas de Segurança](/pt/docs/middleware/security-guide/)
