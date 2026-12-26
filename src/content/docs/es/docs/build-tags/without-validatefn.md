---
title: "Compilar sin la regla validateFn"
sidebar:
  order: 3
---

Gin valida las solicitudes con [validator](https://github.com/go-playground/validator). Su regla `validateFn` llama a un método por un nombre que solo se conoce en tiempo de ejecución, por lo que el enlazador de Go debe conservar en el binario todos los métodos exportados, incluso los que nadie usa.

Si no usas esta regla, puedes excluirla con la etiqueta de compilación `validator_novalidatefn` (v1.13+) y obtener un binario más pequeño.

## Compilar sin validateFn

Pasa la etiqueta `validator_novalidatefn` a `go build`:

```sh
go build -tags=validator_novalidatefn .
```

Puedes combinarla con `nomsgpack` para reducir aún más el tamaño:

```sh
go build -tags=validator_novalidatefn,nomsgpack .
```

Según la documentación de Gin, el primer comando reduce en más de una cuarta parte una aplicación pequeña que llama a `ShouldBindJSON`, y combinar ambas etiquetas la deja en menos de la mitad del tamaño original. El ahorro en tu aplicación depende de sus demás dependencias.

## Qué cambia

Todas las demás reglas de validación funcionan como antes. Solo se ve afectada la regla `validateFn`. El siguiente código funciona en una compilación estándar, pero provoca un panic durante la validación cuando se compila con `validator_novalidatefn`:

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
La compilación tiene éxito aunque tu código use `validateFn`. El panic solo ocurre cuando se ejecuta la regla, y el middleware Recovery de Gin lo convierte en una respuesta `500`. Busca `validateFn` en tu código y en tus dependencias antes de usar esta etiqueta.
:::

## Verificar el resultado

```sh
# Standard build
go build -o gin-app .
ls -lh gin-app

# Build without validateFn
go build -tags=validator_novalidatefn -o gin-app-novalidatefn .
ls -lh gin-app-novalidatefn
```

Para más contexto, consulta el [pull request de validator](https://github.com/go-playground/validator/pull/1542).

## Ver también

- [Compilar sin MsgPack](/es/docs/build-tags/nomsgpack/)
- [Enlace y validación de modelos](/es/docs/binding/binding-and-validation/)
