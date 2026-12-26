---
title: "Build sem a regra validateFn"
sidebar:
  order: 3
---

O Gin valida requisições com o [validator](https://github.com/go-playground/validator). A regra `validateFn` chama um método por um nome conhecido apenas em tempo de execução, então o linker do Go precisa manter no binário todos os métodos exportados, mesmo os que ninguém usa.

Se você não usa essa regra, pode excluí-la com a build tag `validator_novalidatefn` (v1.13+) e obter um binário menor.

## Compilando sem validateFn

Passe a tag `validator_novalidatefn` para `go build`:

```sh
go build -tags=validator_novalidatefn .
```

Você pode combiná-la com `nomsgpack` para reduzir ainda mais o tamanho:

```sh
go build -tags=validator_novalidatefn,nomsgpack .
```

Segundo a documentação do Gin, o primeiro comando reduz em mais de um quarto uma aplicação pequena que chama `ShouldBindJSON`, e combinar as duas tags a deixa com menos da metade do tamanho original. A economia na sua aplicação depende das outras dependências dela.

## O que muda

Todas as outras regras de validação funcionam como antes. Apenas a regra `validateFn` é afetada. O código a seguir funciona em um build padrão, mas causa um panic na validação quando compilado com `validator_novalidatefn`:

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
O build é concluído mesmo que seu código use `validateFn`. O panic só ocorre quando a regra é executada, e o middleware Recovery do Gin o transforma em uma resposta `500`. Procure por `validateFn` no seu código e nas suas dependências antes de usar esta tag.
:::

## Verificando o resultado

```sh
# Standard build
go build -o gin-app .
ls -lh gin-app

# Build without validateFn
go build -tags=validator_novalidatefn -o gin-app-novalidatefn .
ls -lh gin-app-novalidatefn
```

Para mais contexto, veja o [pull request do validator](https://github.com/go-playground/validator/pull/1542).

## Veja também

- [Build sem MsgPack](/pt/docs/build-tags/nomsgpack/)
- [Model binding e validação](/pt/docs/binding/binding-and-validation/)
