---
title: "Build dengan penggantian JSON"
sidebar:
  order: 1
---

Gin menggunakan paket `encoding/json` pustaka standar untuk serialisasi dan deserialisasi JSON secara default. Encoder pustaka standar telah diuji dengan baik dan sepenuhnya kompatibel, tetapi bukan opsi tercepat yang tersedia. Jika performa JSON menjadi bottleneck dalam aplikasi Anda -- misalnya, dalam API throughput tinggi yang menyerialisasi payload respons besar -- Anda dapat mengganti dengan pengganti drop-in yang lebih cepat pada waktu build menggunakan tag build. Tidak diperlukan perubahan kode.

## Pengganti yang tersedia

Gin mendukung tiga encoder JSON alternatif. Masing-masing mengimplementasikan antarmuka yang sama yang diharapkan Gin, sehingga handler, middleware, dan logika binding Anda terus bekerja tanpa modifikasi.

### go-json

[go-json](https://github.com/goccy/go-json) adalah encoder JSON murni Go yang menawarkan peningkatan performa signifikan dibandingkan `encoding/json` dengan tetap menjaga kompatibilitas penuh. Encoder ini bekerja di semua platform dan arsitektur.

```sh
go build -tags=go_json .
```

### jsoniter

[jsoniter](https://github.com/json-iterator/go) (json-iterator) adalah pustaka JSON murni Go lainnya yang berperforma tinggi. API-nya kompatibel dengan `encoding/json` dan menyediakan sistem konfigurasi yang fleksibel untuk kasus penggunaan lanjutan.

```sh
go build -tags=jsoniter .
```

### sonic

[sonic](https://github.com/bytedance/sonic) adalah encoder JSON super cepat yang dikembangkan oleh ByteDance. Encoder ini menggunakan kompilasi JIT dan instruksi SIMD untuk mencapai throughput maksimum, sehingga menjadi opsi tercepat di antara ketiganya.

```sh
go build -tags=sonic .
```

:::note
Akselerasi Sonic mendukung Linux, macOS, dan Windows pada amd64 dan arm64. Pada arsitektur CPU lain, sonic beralih ke mode kompatibilitas berbasis `encoding/json`. Pada sistem operasi lain, Gin mengabaikan tag ini dan menggunakan `encoding/json`. Versi sebelumnya dari halaman ini menggunakan `-tags="sonic avx"`; tag `avx` tidak lagi diperlukan.

Gin v1.13.0 bergantung pada sonic v1.15.0, yang juga menggunakan mode kompatibilitas pada Go 1.27 dan yang lebih baru. Program Anda tetap dapat dibangun dan dijalankan, tetapi tanpa akselerasi JIT.
:::

## Memilih pengganti

| Encoder | Dukungan platform | Keunggulan utama |
|---|---|---|
| `encoding/json` (default) | Semua | Kompatibilitas maksimum, tanpa dependensi tambahan |
| go-json | Semua | Peningkatan kecepatan yang baik, murni Go, kompatibilitas luas |
| jsoniter | Semua | Peningkatan kecepatan yang baik, konfigurasi fleksibel |
| sonic | amd64 dan arm64 pada Linux, macOS, dan Windows (hingga Go 1.26 dengan sonic v1.15.0) | Throughput tertinggi melalui JIT dan SIMD |

Untuk sebagian besar aplikasi, **go-json** adalah pilihan yang aman dan efektif -- bekerja di mana saja dan memberikan peningkatan performa yang berarti. Pilih **sonic** ketika Anda membutuhkan throughput JSON maksimum serta platform dan versi Go Anda mendukung akselerasinya. Pilih **jsoniter** jika Anda membutuhkan fitur konfigurasi spesifiknya atau sudah menggunakannya di tempat lain dalam kode Anda.

## Memverifikasi pengganti

Anda dapat mengonfirmasi bahwa pengganti aktif dengan membandingkan performa serialisasi dengan benchmark sederhana, atau dengan memeriksa tabel simbol binary:

```sh
# Build with go-json
go build -tags=go_json -o myapp .

# Check that go-json symbols are present
go tool nm myapp | grep goccy
```

Tag build juga dapat digunakan dengan perintah Go lainnya:

```sh
go run -tags=go_json .
go test -tags=go_json ./...
```

:::note
Gunakan hanya satu tag pengganti JSON pada satu waktu. Jika Anda menentukan beberapa tag JSON (mis., `-tags=go_json,jsoniter`), perilakunya tidak terdefinisi. Tag `nomsgpack` dapat digabungkan dengan aman bersama tag pengganti JSON mana pun.
:::
