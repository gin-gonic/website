---
title: "JSON置換でのビルド"
sidebar:
  order: 1
---

Ginはデフォルトで、JSONのシリアライズとデシリアライズに標準ライブラリの`encoding/json`パッケージを使用します。標準ライブラリのエンコーダーは十分にテストされており完全な互換性がありますが、最速の選択肢ではありません。大きなレスポンスペイロードをシリアライズする高スループットAPIなど、JSONの性能がアプリケーションのボトルネックになっている場合は、ビルドタグを使用してビルド時により高速な互換実装に差し替えることができます。コードの変更は不要です。

## 利用可能な置き換え

Ginは3つの代替JSONエンコーダーをサポートしています。いずれもGinが想定する同じインターフェースを実装しているため、ハンドラ、ミドルウェア、バインディングのロジックは変更なしでそのまま動作します。

### go-json

[go-json](https://github.com/goccy/go-json)は純粋なGoで書かれたJSONエンコーダーで、完全な互換性を維持しながら`encoding/json`よりも大幅に性能を向上させます。すべてのプラットフォームとアーキテクチャで動作します。

```sh
go build -tags=go_json .
```

### jsoniter

[jsoniter](https://github.com/json-iterator/go)（json-iterator）も、純粋なGoで書かれた高性能なJSONライブラリです。`encoding/json`とAPI互換性があり、高度な用途に対応する柔軟な設定の仕組みを提供します。

```sh
go build -tags=jsoniter .
```

### sonic

[sonic](https://github.com/bytedance/sonic)は、ByteDanceが開発した非常に高速なJSONエンコーダーです。JITコンパイルとSIMD命令を使用して最大限のスループットを実現し、3つの中で最も高速な選択肢です。

```sh
go build -tags=sonic .
```

:::note
Sonicの高速化は、amd64とarm64上のLinux、macOS、Windowsをサポートします。その他のCPUアーキテクチャでは、sonicは`encoding/json`に基づく互換モードに切り替わります。その他のオペレーティングシステムでは、Ginはこのタグを無視して`encoding/json`を使用します。このページの以前のバージョンでは`-tags="sonic avx"`を使用していましたが、`avx`タグは不要になりました。

Gin v1.13.0はsonic v1.15.0に依存しており、このバージョンはGo 1.27以降でも互換モードを使用します。プログラムのビルドと実行は可能ですが、JITによる高速化はありません。
:::

## 置き換え先の選択

| エンコーダー | 対応プラットフォーム | 主な強み |
|---|---|---|
| `encoding/json`（デフォルト） | すべて | 最大限の互換性、追加の依存関係なし |
| go-json | すべて | 良好な高速化、純粋なGo、幅広い互換性 |
| jsoniter | すべて | 良好な高速化、柔軟な設定 |
| sonic | Linux、macOS、Windows上のamd64とarm64（sonic v1.15.0ではGo 1.26まで） | JITとSIMDによる最高のスループット |

ほとんどのアプリケーションでは、**go-json**が安全で効果的な選択です。どの環境でも動作し、十分な性能向上が得られます。最大のJSONスループットが必要で、プラットフォームとGoのバージョンが高速化に対応している場合は、**sonic**を選択してください。固有の設定機能が必要な場合や、コードベースの他の場所ですでに使用している場合は、**jsoniter**を選択してください。

## 置き換えの確認

置き換えが有効になっていることは、簡単なベンチマークでシリアライズ性能を比較するか、バイナリのシンボルテーブルを調べることで確認できます：

```sh
# Build with go-json
go build -tags=go_json -o myapp .

# Check that go-json symbols are present
go tool nm myapp | grep goccy
```

ビルドタグは他のGoコマンドでも使用できます：

```sh
go run -tags=go_json .
go test -tags=go_json ./...
```

:::note
JSON置き換えタグは一度に1つだけ使用してください。複数のJSONタグ（例：`-tags=go_json,jsoniter`）を指定した場合の動作は未定義です。`nomsgpack`タグは、どのJSON置き換えタグとも安全に組み合わせることができます。
:::
