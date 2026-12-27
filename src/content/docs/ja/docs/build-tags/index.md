---
title: "ビルドタグ"
sidebar:
  order: 0
---

Goの[ビルドタグ](https://pkg.go.dev/go/build#hdr-Build_Constraints)（ビルド制約とも呼ばれます）は、コンパイル時にファイルを含めるか除外するかをGoコンパイラに指示するディレクティブです。Ginはビルドタグを使用しており、アプリケーションコードを変更せずに、コンパイル時に内部実装を差し替えたり、オプション機能を無効にしたりできます。

これは次のような場面で役立ちます：

- **パフォーマンスの最適化** -- デフォルトの`encoding/json`パッケージをより高速なサードパーティ製エンコーダーに置き換えて、APIのJSONシリアライズを高速化します。
- **バイナリサイズの削減** -- MsgPackレンダリングなど使用しない機能を取り除き、コンパイル後のバイナリを小さくします。
- **デプロイの調整** -- 環境ごとに異なるエンコーダーを選択します（例：高スループットの本番ビルドと標準の開発ビルド）。

ビルドタグは`-tags`フラグでGoツールチェーンに渡します：

```sh
go build -tags=<tag_name> .
```

カンマで区切ると、複数のタグを組み合わせることができます：

```sh
go build -tags=nomsgpack,go_json .
```

### 利用可能なビルドタグ

| タグ | 効果 |
|---|---|
| `go_json` | `encoding/json`を[go-json](https://github.com/goccy/go-json)に置き換えます |
| `jsoniter` | `encoding/json`を[jsoniter](https://github.com/json-iterator/go)に置き換えます |
| `sonic` | `encoding/json`を[sonic](https://github.com/bytedance/sonic)に置き換えます（amd64とarm64で高速化） |
| `nomsgpack` | MsgPackレンダリングのサポートを無効にします |
| `validator_novalidatefn` | `validateFn`バリデーションルールを無効にしてバイナリサイズを削減します（v1.13+） |

:::note
ビルドタグが影響するのは、Ginのコンパイル方法だけです。タグを切り替えても、アプリケーションコード（ルートハンドラ、ミドルウェアなど）を変更する必要はありません。
:::

## このセクションの内容

以下のページで、各ビルドタグを詳しく説明します：

- [**JSON置き換えでビルド**](./json-replacement/) -- デフォルトのJSONエンコーダーをgo-json、jsoniter、またはsonicに置き換えて、シリアライズを高速化します。
- [**MsgPackなしでビルド**](./nomsgpack/) -- `nomsgpack`ビルドタグでMsgPackレンダリングを無効にし、バイナリサイズを削減します。
- [**validateFnルールなしでのビルド**](./without-validatefn/) -- `validator_novalidatefn`ビルドタグで`validateFn`ルールを無効にし、バイナリサイズを削減します（v1.13+）。
