---
title: "Build without the validateFn rule"
sidebar:
  order: 3
---

Gin validates requests with [validator](https://github.com/go-playground/validator). Its `validateFn` rule calls a method by a name that is only known at run time, so the Go linker has to keep every exported method in your binary, even the ones nothing uses.

If you do not use this rule, you can leave it out with the `validator_novalidatefn` build tag (v1.13+) and get a smaller binary.

## Building without validateFn

Pass the `validator_novalidatefn` tag to `go build`:

```sh
go build -tags=validator_novalidatefn .
```

You can combine it with `nomsgpack` to reduce the size further:

```sh
go build -tags=validator_novalidatefn,nomsgpack .
```

According to the Gin documentation, the first command makes a small app that calls `ShouldBindJSON` more than a quarter smaller, and combining both tags makes it less than half the original size. The savings in your application depend on its other dependencies.

## What changes

All other validation rules work as before. Only the `validateFn` rule is affected. The following code works in a standard build, but panics on validation when you build it with `validator_novalidatefn`:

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
The build succeeds even if your code uses `validateFn`. The panic only happens when the rule runs, and Gin's Recovery middleware turns it into a `500` response. Search your code and your dependencies for `validateFn` before you use this tag.
:::

## Verifying the result

```sh
# Standard build
go build -o gin-app .
ls -lh gin-app

# Build without validateFn
go build -tags=validator_novalidatefn -o gin-app-novalidatefn .
ls -lh gin-app-novalidatefn
```

For more background, see the [validator pull request](https://github.com/go-playground/validator/pull/1542).

## See also

- [Build without MsgPack](/en/docs/build-tags/nomsgpack/)
- [Binding and validation](/en/docs/binding/binding-and-validation/)
