---
title: "Build tanpa MsgPack"
sidebar:
  order: 2
---

[MsgPack](https://msgpack.org/) (MessagePack) adalah format serialisasi binary yang ringkas -- anggap saja sebagai alternatif JSON yang lebih cepat dan lebih kecil. Gin menyertakan dukungan rendering dan binding MsgPack secara default, yang berarti aplikasi Anda dapat menerima dan mengembalikan data berenkode MsgPack langsung menggunakan `c.Bind()` dan `c.Render()` dengan tipe konten yang sesuai.

Namun, banyak aplikasi hanya menggunakan JSON dan tidak pernah membutuhkan MsgPack. Dalam kasus tersebut, dependensi MsgPack menambah bobot yang tidak perlu ke binary yang dikompilasi. Anda dapat menghapusnya dengan tag build `nomsgpack`.

## Build tanpa MsgPack

Berikan tag `nomsgpack` ke `go build`:

```sh
go build -tags=nomsgpack .
```

Ini juga dapat digunakan dengan perintah Go lainnya:

```sh
go run -tags=nomsgpack .
go test -tags=nomsgpack ./...
```

## Apa yang berubah

Saat Anda melakukan build dengan `nomsgpack`, Gin mengecualikan kode rendering dan binding MsgPack pada waktu kompilasi. Ini memiliki beberapa dampak praktis:

- Binary hasil kompilasi lebih kecil karena pustaka serialisasi MsgPack tidak ditautkan.
- Handler yang mencoba me-render atau mem-bind data MsgPack tidak akan berfungsi lagi. `c.ProtoBuf()` atau renderer non-MsgPack lainnya tidak terpengaruh.
- Semua fitur JSON, XML, YAML, TOML, dan ProtoBuf tetap berfungsi normal.

:::note
Jika API Anda tidak menyajikan respons MsgPack dan Anda tidak menggunakan `render.MsgPack` di mana pun, tag ini aman digunakan. Handler JSON dan HTML yang sudah ada akan berperilaku sama.
:::

## Memverifikasi hasil

Anda dapat memastikan pengurangan ukuran binary dengan membandingkan hasil build:

```sh
# Standard build
go build -o gin-app .
ls -lh gin-app

# Build without MsgPack
go build -tags=nomsgpack -o gin-app-nomsgpack .
ls -lh gin-app-nomsgpack
```

Penghematan persisnya bergantung pada aplikasi Anda, tetapi menghapus MsgPack biasanya sedikit mengurangi ukuran binary akhir. Untuk latar belakang lebih lanjut, lihat [pull request aslinya](https://github.com/gin-gonic/gin/pull/1852).
