---
title: "Tag Build"
sidebar:
  order: 0
---

Go [build tags](https://pkg.go.dev/go/build#hdr-Build_Constraints) (juga disebut build constraints) adalah direktif yang memberitahu compiler Go untuk menyertakan atau mengecualikan file selama kompilasi. Gin menggunakan build tags untuk memungkinkan Anda mengganti implementasi internal atau menonaktifkan fitur opsional pada waktu kompilasi, tanpa mengubah kode aplikasi apa pun.

Ini berguna dalam beberapa skenario:

- **Optimasi performa** -- Ganti paket `encoding/json` default dengan encoder pihak ketiga yang lebih cepat untuk mempercepat serialisasi JSON di API Anda.
- **Pengurangan ukuran binary** -- Hapus fitur yang tidak Anda gunakan, seperti rendering MsgPack, untuk menghasilkan binary yang lebih kecil.
- **Penyesuaian deployment** -- Pilih encoder berbeda untuk lingkungan berbeda (mis., build produksi throughput tinggi vs. build pengembangan standar).

Tag build diteruskan ke toolchain Go dengan flag `-tags`:

```sh
go build -tags=<tag_name> .
```

Anda dapat menggabungkan beberapa tag dengan memisahkannya menggunakan koma:

```sh
go build -tags=nomsgpack,go_json .
```

### Tag build yang tersedia

| Tag | Efek |
|---|---|
| `go_json` | Mengganti `encoding/json` dengan [go-json](https://github.com/goccy/go-json) |
| `jsoniter` | Mengganti `encoding/json` dengan [jsoniter](https://github.com/json-iterator/go) |
| `sonic` | Mengganti `encoding/json` dengan [sonic](https://github.com/bytedance/sonic) (dipercepat pada amd64 dan arm64) |
| `nomsgpack` | Menonaktifkan dukungan rendering MsgPack |
| `validator_novalidatefn` | Menonaktifkan aturan validasi `validateFn` untuk mengurangi ukuran binary (v1.13+) |

:::note
Tag build hanya memengaruhi cara Gin dikompilasi. Kode aplikasi Anda (handler rute, middleware, dll.) tidak perlu berubah saat Anda berganti tag.
:::

## Dalam bagian ini

Halaman-halaman di bawah ini membahas setiap tag build secara detail:

- [**Build dengan penggantian JSON**](./json-replacement/) -- Ganti encoder JSON default dengan go-json, jsoniter, atau sonic untuk serialisasi yang lebih cepat.
- [**Build tanpa MsgPack**](./nomsgpack/) -- Nonaktifkan rendering MsgPack dengan tag build `nomsgpack` untuk mengurangi ukuran binary.
- [**Build tanpa aturan validateFn**](./without-validatefn/) -- Nonaktifkan aturan `validateFn` dengan build tag `validator_novalidatefn` untuk mengurangi ukuran binary (v1.13+).
