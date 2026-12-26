---
title: "Build tanpa aturan validateFn"
sidebar:
  order: 3
---

Gin memvalidasi permintaan dengan [validator](https://github.com/go-playground/validator). Aturan `validateFn` memanggil metode dengan nama yang baru diketahui saat runtime, sehingga linker Go harus mempertahankan setiap metode yang diekspor di dalam binary, bahkan yang tidak digunakan sama sekali.

Jika Anda tidak menggunakan aturan ini, Anda dapat mengecualikannya dengan build tag `validator_novalidatefn` (v1.13+) dan mendapatkan binary yang lebih kecil.

## Membangun tanpa validateFn

Berikan tag `validator_novalidatefn` ke `go build`:

```sh
go build -tags=validator_novalidatefn .
```

Anda dapat menggabungkannya dengan `nomsgpack` untuk mengurangi ukuran lebih jauh:

```sh
go build -tags=validator_novalidatefn,nomsgpack .
```

Menurut dokumentasi Gin, perintah pertama membuat aplikasi kecil yang memanggil `ShouldBindJSON` lebih dari seperempat lebih kecil, dan menggabungkan kedua tag membuat ukurannya kurang dari setengah ukuran semula. Penghematan pada aplikasi Anda bergantung pada dependensi lainnya.

## Apa yang berubah

Semua aturan validasi lainnya bekerja seperti sebelumnya. Hanya aturan `validateFn` yang terpengaruh. Kode berikut berfungsi pada build standar, tetapi mengalami panic saat validasi jika dibangun dengan `validator_novalidatefn`:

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
Build tetap berhasil meskipun kode Anda menggunakan `validateFn`. Panic hanya terjadi ketika aturan dijalankan, dan middleware Recovery Gin mengubahnya menjadi respons `500`. Cari `validateFn` di kode dan dependensi Anda sebelum menggunakan tag ini.
:::

## Memverifikasi hasilnya

```sh
# Standard build
go build -o gin-app .
ls -lh gin-app

# Build without validateFn
go build -tags=validator_novalidatefn -o gin-app-novalidatefn .
ls -lh gin-app-novalidatefn
```

Untuk latar belakang lebih lanjut, lihat [pull request validator](https://github.com/go-playground/validator/pull/1542).

## Lihat juga

- [Build tanpa MsgPack](/id/docs/build-tags/nomsgpack/)
- [Model binding dan validasi](/id/docs/binding/binding-and-validation/)
