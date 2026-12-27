---
title: "Deployment"
sidebar:
  order: 10
---

Proyek Gin dapat di-deploy dengan mudah di penyedia cloud mana pun.

## [Railway](https://www.railway.com)

Railway adalah platform pengembangan cloud mutakhir untuk men-deploy, mengelola, dan menskalakan aplikasi serta layanan. Platform ini menyederhanakan stack infrastruktur Anda, dari server hingga observabilitas, dengan satu platform yang skalabel dan mudah digunakan.

Ikuti [panduan Railway untuk men-deploy proyek Gin Anda](https://docs.railway.com/guides/gin).

## [Seenode](https://seenode.com)

Seenode adalah platform cloud modern yang dirancang khusus untuk pengembang yang ingin men-deploy aplikasi dengan cepat dan efisien. Platform ini menawarkan deployment berbasis git, sertifikat SSL otomatis, database bawaan, dan antarmuka sederhana yang membuat aplikasi Gin Anda aktif dalam hitungan menit.

Ikuti [panduan Seenode untuk men-deploy proyek Gin Anda](https://seenode.com/docs/frameworks/go/gin).

## [Koyeb](https://www.koyeb.com)

Koyeb adalah platform serverless yang ramah pengembang untuk men-deploy aplikasi secara global dengan deployment berbasis git, enkripsi TLS, autoscaling native, jaringan edge global, serta service mesh & discovery bawaan.

Ikuti [panduan Koyeb untuk men-deploy proyek Gin Anda](https://www.koyeb.com/tutorials/deploy-go-gin-on-koyeb).

## [Qovery](https://www.qovery.com)

Qovery menyediakan hosting Cloud gratis dengan database, SSL, CDN global, dan deployment otomatis dengan Git.

Lihat [Qovery](https://hub.qovery.com/guides/getting-started/deploy-your-first-application/) untuk informasi lebih lanjut.

## [Render](https://render.com)

Render adalah platform cloud modern yang menawarkan dukungan native untuk Go, SSL yang dikelola sepenuhnya, database, deployment tanpa downtime, HTTP/2, dan dukungan WebSocket.

Ikuti [panduan Render untuk men-deploy proyek Gin](https://render.com/docs/deploy-go-gin).

## [Google App Engine](https://cloud.google.com/appengine/)

GAE memiliki dua cara untuk men-deploy aplikasi Go. Lingkungan standar lebih mudah digunakan tetapi kurang dapat disesuaikan dan mencegah [syscall](https://github.com/gin-gonic/gin/issues/1639) karena alasan keamanan. Lingkungan fleksibel dapat menjalankan framework atau pustaka apa pun.

Pelajari lebih lanjut dan pilih lingkungan yang Anda inginkan di [Go di Google App Engine](https://cloud.google.com/appengine/docs/go/).

## Hosting mandiri

Proyek Gin juga dapat di-deploy secara self-hosted. Arsitektur deployment dan pertimbangan keamanan bervariasi tergantung pada lingkungan target. Bagian berikut hanya menyajikan gambaran tingkat tinggi dari opsi konfigurasi yang perlu dipertimbangkan saat merencanakan deployment.

## Opsi Konfigurasi

Deployment proyek Gin dapat disesuaikan menggunakan variabel lingkungan atau langsung dalam kode.

Variabel lingkungan berikut tersedia untuk mengonfigurasi Gin:

| Variabel Lingkungan | Deskripsi                                                                                                                                                                                                   |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PORT                 | Port TCP untuk didengarkan saat memulai server Gin dengan `router.Run()` (yaitu tanpa argumen apa pun).                                                                                                      |
| GIN_MODE             | Atur ke salah satu dari `debug`, `release`, atau `test`. Menangani manajemen mode Gin, seperti kapan mengeluarkan output debug. Juga dapat diatur dalam kode menggunakan `gin.SetMode(gin.ReleaseMode)` atau `gin.SetMode(gin.TestMode)` |

Kode berikut dapat digunakan untuk mengonfigurasi Gin.

```go
// Don't specify the bind address or port for Gin. Defaults to binding on all interfaces on port 8080.
// Can use the `PORT` environment variable to change the listen port when using `Run()` without any arguments.
router := gin.Default()
router.Run()

// Specify the bind address and port for Gin.
router := gin.Default()
router.Run("192.168.1.100:8080")

// Specify only the listen port. Will bind on all interfaces.
router := gin.Default()
router.Run(":8080")

// Set which IP addresses or CIDRs, are considered to be trusted for setting headers to document real client IP addresses.
// See the documentation for additional details.
router := gin.Default()
router.SetTrustedProxies([]string{"192.168.1.2"})
```

Untuk informasi tentang mengonfigurasi proxy tepercaya, lihat [Proxy Tepercaya](/id/docs/server-config/trusted-proxies/).
