---
title: "Konfigurasi HTTP kustom"
sidebar:
  order: 1
---

Secara default, `router.Run()` memulai server HTTP dasar. Untuk penggunaan produksi, Anda mungkin perlu menyesuaikan timeout, batas header, atau pengaturan TLS. Anda dapat melakukan ini dengan membuat `http.Server` sendiri dan meneruskan router Gin sebagai `Handler`.

## Penggunaan dasar

Teruskan router Gin langsung ke `http.ListenAndServe`:

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  http.ListenAndServe(":8080", router)
}
```

## Dengan pengaturan server kustom

Buat struct `http.Server` untuk mengonfigurasi timeout baca/tulis dan opsi lainnya:

```go
package main

import (
  "net/http"
  "time"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  s := &http.Server{
    Addr:              ":8080",
    Handler:           router,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      10 * time.Second,
    MaxHeaderBytes:    1 << 20,
  }
  s.ListenAndServe()
}
```

## Timeout pembacaan header (v1.13+)

Jika Anda hanya perlu membatasi berapa lama server menunggu header permintaan, Anda tidak memerlukan `http.Server` sendiri. Atur `Engine.ReadHeaderTimeout`, yang berlaku untuk server yang dijalankan dengan `Run`, `RunTLS`, `RunUnix`, `RunFd`, dan `RunListener`:

```go
router := gin.Default()
router.ReadHeaderTimeout = 5 * time.Second
router.Run(":8080")
```

Nilai default-nya adalah 10 detik, yang melindungi dari serangan Slowloris. Nol atau nilai negatif juga menggunakan default, sehingga Anda tidak dapat menonaktifkan timeout dengan cara ini. Gin tidak menerapkan pengaturan ini pada `http.Server` yang Anda buat sendiri: atur field `ReadHeaderTimeout`-nya, seperti pada contoh di atas.

## Uji coba

```sh
curl http://localhost:8080/ping
# Output: pong
```

## Lihat juga

- [Restart atau stop secara graceful](/id/docs/server-config/graceful-restart-or-stop/)
- [Menjalankan beberapa layanan](/id/docs/server-config/run-multiple-service/)
