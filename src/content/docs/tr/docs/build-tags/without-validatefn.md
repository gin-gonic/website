---
title: "validateFn kuralı olmadan derleme"
sidebar:
  order: 3
---

Gin, istekleri [validator](https://github.com/go-playground/validator) ile doğrular. `validateFn` kuralı, adı yalnızca çalışma zamanında bilinen bir metodu çağırır; bu yüzden Go bağlayıcısı, hiç kullanılmayanlar dahil dışa aktarılan tüm metotları ikili dosyada tutmak zorundadır.

Bu kuralı kullanmıyorsanız, `validator_novalidatefn` derleme etiketiyle (v1.13+) dışarıda bırakıp daha küçük bir ikili dosya elde edebilirsiniz.

## validateFn olmadan derleme yapma

`validator_novalidatefn` etiketini `go build` komutuna geçirin:

```sh
go build -tags=validator_novalidatefn .
```

Boyutu daha da azaltmak için `nomsgpack` ile birleştirebilirsiniz:

```sh
go build -tags=validator_novalidatefn,nomsgpack .
```

Gin belgelerine göre ilk komut, `ShouldBindJSON` çağıran küçük bir uygulamayı dörtte birden fazla küçültür; iki etiketi birleştirmek ise boyutu ilk halinin yarısından azına indirir. Uygulamanızdaki kazanç, diğer bağımlılıklarına bağlıdır.

## Neler değişir

Diğer tüm doğrulama kuralları eskisi gibi çalışır. Yalnızca `validateFn` kuralı etkilenir. Aşağıdaki kod standart derlemede çalışır, ancak `validator_novalidatefn` ile derlendiğinde doğrulama sırasında panic oluşturur:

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
Kodunuz `validateFn` kullansa bile derleme başarılı olur. Panic yalnızca kural çalıştığında oluşur ve Gin'in Recovery middleware'i bunu `500` yanıtına dönüştürür. Bu etiketi kullanmadan önce kodunuzda ve bağımlılıklarınızda `validateFn` araması yapın.
:::

## Sonucu doğrulama

```sh
# Standard build
go build -o gin-app .
ls -lh gin-app

# Build without validateFn
go build -tags=validator_novalidatefn -o gin-app-novalidatefn .
ls -lh gin-app-novalidatefn
```

Daha fazla bilgi için [validator pull request'ine](https://github.com/go-playground/validator/pull/1542) bakın.

## Ayrıca bakınız

- [MsgPack olmadan derleme](/tr/docs/build-tags/nomsgpack/)
- [Model bağlama ve doğrulama](/tr/docs/binding/binding-and-validation/)
