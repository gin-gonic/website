---
title: "Mengumumkan Gin 1.13.0: Dukungan HTTP QUERY, Default yang Lebih Aman, Perbaikan Bug & Lainnya"
linkTitle: "Pengumuman Rilis Gin 1.13.0"
lastUpdated: 2026-12-26
---

## Gin v1.13.0 Telah Hadir

Dengan senang hati kami mengumumkan rilis Gin v1.13.0. Rilis ini menambahkan dukungan untuk metode HTTP `QUERY` yang baru, menerapkan timeout server yang lebih aman secara default, dan memperbaiki banyak bug, termasuk beberapa panic pada routing dan binding.

### Sebelum Melakukan Upgrade

Sebagian besar aplikasi dapat di-upgrade tanpa perubahan kode, tetapi periksa empat hal berikut terlebih dahulu:

- **Minimum Go 1.26:** Gin kini membutuhkan Go **1.26** atau lebih baru.
- **Timeout Default untuk Membaca Header:** Server yang dijalankan dengan `Run`, `RunTLS`, `RunUnix`, `RunFd`, atau `RunListener` kini memberi waktu 10 detik untuk membaca header request. Gunakan `Engine.ReadHeaderTimeout` untuk mengubah batasnya. Nilai nol tetap menggunakan default, jadi gunakan `http.Server` Anda sendiri jika perlu menonaktifkannya.
- **`Any` Menyertakan `QUERY`:** `RouterGroup.Any` kini juga mendaftarkan metode `QUERY`. Jika Anda sudah mendaftarkan `QUERY` secara terpisah pada path yang sama, Gin akan panic saat startup karena rute duplikat.
- **Panic yang Dipulihkan di `c.Errors`:** Handler recovery default kini menambahkan panic yang dipulihkan ke `c.Errors`. Middleware yang mencatat atau melaporkan `c.Errors` akan mulai melihat entri ini.

### Fitur Utama

- **Metode HTTP QUERY:** Gin kini mendukung metode `QUERY` yang didefinisikan dalam RFC 10008, yang memungkinkan klien mengirim parameter query di dalam body request ([#4806](https://github.com/gin-gonic/gin/pull/4806), [#4830](https://github.com/gin-gonic/gin/pull/4830), [#4878](https://github.com/gin-gonic/gin/pull/4878)). Form binding dan `PostForm` membaca body urlencoded pada `QUERY` sama seperti pada `POST` ([#4997](https://github.com/gin-gonic/gin/pull/4997)):

  ```go
  router.QUERY("/search", func(c *gin.Context) {
    var filter struct {
      Term string `form:"term" binding:"required"`
    }
    if err := c.ShouldBind(&filter); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    c.JSON(http.StatusOK, gin.H{"term": filter.Term})
  })
  ```

- **Skema Request:** `c.Scheme()` mengembalikan `http` atau `https`, termasuk saat Gin berjalan di belakang reverse proxy ([#4655](https://github.com/gin-gonic/gin/pull/4655)). Header yang diteruskan hanya digunakan jika request berasal dari proxy tepercaya atau Unix socket ([#5024](https://github.com/gin-gonic/gin/pull/5024)). Gin memercayai semua proxy secara default, jadi konfigurasikan `SetTrustedProxies` sebelum mengandalkan hasilnya.

- **Rendering PDF:** `c.PDF()` menulis data PDF dengan content type yang benar ([#4491](https://github.com/gin-gonic/gin/pull/4491)).

### Performa & Peningkatan

- **Logger Lebih Ringan:** Logger default menyusun setiap baris tanpa `fmt.Sprintf` ([#4925](https://github.com/gin-gonic/gin/pull/4925)) dan menulisnya dengan `io.WriteString` ([#4652](https://github.com/gin-gonic/gin/pull/4652)).
- **Idiom Go Modern:** Codebase kini menggunakan fitur bahasa dan library Go 1.26 ([#5015](https://github.com/gin-gonic/gin/pull/5015)).

### Perbaikan Bug

**Server dan routing**

- **Perlindungan dari Header Lambat:** `ReadHeaderTimeout` default membantu melindungi dari serangan bergaya Slowloris ([#4800](https://github.com/gin-gonic/gin/pull/4800), [#4950](https://github.com/gin-gonic/gin/pull/4950)).
- **Panic pada Router:** Memperbaiki panic akibat overflow pada stack skipped-nodes milik router ([#4819](https://github.com/gin-gonic/gin/pull/4819), [#4852](https://github.com/gin-gonic/gin/pull/4852)).
- **Proxy Tepercaya:** Alamat IPv4-mapped seperti `::ffff:192.0.2.1` kini hanya memercayai host tersebut ([#5000](https://github.com/gin-gonic/gin/pull/5000)).

**Binding**

- **Struct yang Merujuk Dirinya Sendiri:** Binding struct yang merujuk dirinya sendiri tidak lagi menyebabkan stack overflow ([#4916](https://github.com/gin-gonic/gin/pull/4916)).
- **Nilai Default Koleksi:** Nilai default yang dipisahkan titik koma kini berfungsi pada pointer ke slice dan array ([#4837](https://github.com/gin-gonic/gin/pull/4837)).
- **Validasi BSON:** Binding BSON kini menjalankan validasi tag struct ([#4985](https://github.com/gin-gonic/gin/pull/4985)).
- **Nilai dan Body yang Kosong:** Memperbaiki masalah pada slice nilai kosong dalam binding map ([#4984](https://github.com/gin-gonic/gin/pull/4984)) dan body request nil di `ShouldBindBodyWith` ([#4841](https://github.com/gin-gonic/gin/pull/4841)).

**Context dan rendering**

- **Salinan Context Lebih Lengkap:** `Copy()` kini menyertakan `Errors`, `Accepted`, dan mode SameSite ([#4695](https://github.com/gin-gonic/gin/pull/4695), [#4961](https://github.com/gin-gonic/gin/pull/4961)), serta membaca `Keys` di bawah lock ([#4854](https://github.com/gin-gonic/gin/pull/4854)).
- **Upload File:** `SaveUploadedFile` tidak lagi mengubah izin direktori yang sudah ada ([#4702](https://github.com/gin-gonic/gin/pull/4702)).
- **Download File:** Spasi pada nama `FileAttachment` non-ASCII kini dikodekan sebagai `%20` ([#4951](https://github.com/gin-gonic/gin/pull/4951)).
- **Emoji di AsciiJSON:** `AsciiJSON` kini meng-escape emoji dan karakter lain di atas U+FFFF dengan benar ([#4693](https://github.com/gin-gonic/gin/pull/4693)).
- **ResponseWriter yang Tidak Mendukung:** `Hijack` dan `CloseNotify` tidak lagi panic ketika writer yang mendasarinya tidak mendukungnya ([#4645](https://github.com/gin-gonic/gin/pull/4645)).

### Build, Dependensi & Pembaruan CI

- **Pembaruan Keamanan:** Memperbarui `golang.org/x/crypto` untuk menambal kerentanan yang diketahui ([#4832](https://github.com/gin-gonic/gin/pull/4832)) dan `golang.org/x/net` ke v0.64.0 ([#4980](https://github.com/gin-gonic/gin/pull/4980)).
- **Dependensi Lainnya:** Memperbarui `quic-go` ke v0.60.0 ([#4713](https://github.com/gin-gonic/gin/pull/4713)) dan `validator` ke v10.30.3 ([#4707](https://github.com/gin-gonic/gin/pull/4707)).

Untuk semua perubahan penting, lihat [changelog](https://github.com/gin-gonic/gin/blob/v1.13.0/CHANGELOG.md).

---

Terima kasih kepada semua yang telah melaporkan masalah, meninjau perubahan, dan menyumbangkan kode untuk rilis ini.

Siap mencoba Gin 1.13.0? Jalankan `go get github.com/gin-gonic/gin@v1.13.0`, atau lihat [rilis di GitHub](https://github.com/gin-gonic/gin/releases/tag/v1.13.0), dan beri tahu kami pendapat Anda!
