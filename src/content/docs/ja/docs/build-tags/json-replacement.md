---
title: "JSON置換でのビルド"
sidebar:
  order: 1
---

Gin uses the standard library `encoding/json` package for JSON serialization and deserialization by default. The standard library encoder is well-tested and fully compatible, but it is not the fastest option available. If JSON performance is a bottleneck in your application -- for example, in high-throughput APIs that serialize large response payloads -- you can swap in a faster drop-in replacement at build time using build tags. No code changes are required.

## Available replacements

Gin supports three alternative JSON encoders. Each one implements the same interface that Gin expects, so your handlers, middleware, and binding logic continue to work without modification.

### go-json

[go-json](https://github.com/goccy/go-json) is a pure-Go JSON encoder that offers significant performance improvements over `encoding/json` while maintaining full compatibility. It works on all platforms and architectures.

```sh
go build -tags=go_json .
```

### jsoniter

[jsoniter](https://github.com/json-iterator/go) (json-iterator) is another pure-Go, high-performance JSON library. It is API-compatible with `encoding/json` and provides a flexible configuration system for advanced use cases.

```sh
go build -tags=jsoniter .
```

### sonic

[sonic](https://github.com/bytedance/sonic) is a blazing-fast JSON encoder developed by ByteDance. It uses JIT compilation and SIMD instructions to achieve maximum throughput, making it the fastest option among the three.

```sh
go build -tags=sonic .
```

:::note
Sonicの高速化は、amd64とarm64上のLinux、macOS、Windowsをサポートします。その他のCPUアーキテクチャでは、sonicは`encoding/json`に基づく互換モードに切り替わります。その他のオペレーティングシステムでは、Ginはこのタグを無視して`encoding/json`を使用します。このページの以前のバージョンでは`-tags="sonic avx"`を使用していましたが、`avx`タグは不要になりました。

Gin v1.13.0はsonic v1.15.0に依存しており、このバージョンはGo 1.27以降でも互換モードを使用します。プログラムのビルドと実行は可能ですが、JITによる高速化はありません。
:::

## Choosing a replacement

| Encoder | Platform support | Key strength |
|---|---|---|
| `encoding/json` (default) | All | Maximum compatibility, no extra dependency |
| go-json | All | Good speedup, pure Go, broad compatibility |
| jsoniter | All | Good speedup, flexible configuration |
| sonic | Linux、macOS、Windows上のamd64とarm64（sonic v1.15.0ではGo 1.26まで） | JITとSIMDによる最高のスループット |

ほとんどのアプリケーションでは、**go-json**が安全で効果的な選択です。どの環境でも動作し、十分な性能向上が得られます。最大のJSONスループットが必要で、プラットフォームとGoのバージョンが高速化に対応している場合は、**sonic**を選択してください。固有の設定機能が必要な場合や、コードベースの他の場所ですでに使用している場合は、**jsoniter**を選択してください。

## Verifying the replacement

You can confirm that the replacement is active by comparing serialization performance with a simple benchmark, or by checking the binary's symbol table:

```sh
# Build with go-json
go build -tags=go_json -o myapp .

# Check that go-json symbols are present
go tool nm myapp | grep goccy
```

The build tag also works with other Go commands:

```sh
go run -tags=go_json .
go test -tags=go_json ./...
```

:::note
Only use one JSON replacement tag at a time. If you specify multiple JSON tags (e.g., `-tags=go_json,jsoniter`), the behavior is undefined. The `nomsgpack` tag can be safely combined with any JSON replacement tag.
:::
