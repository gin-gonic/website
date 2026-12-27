---
title: "MsgPackなしでのビルド"
sidebar:
  order: 2
---

[MsgPack](https://msgpack.org/)（MessagePack）はコンパクトなバイナリシリアライズ形式で、JSONより高速で小さい代替と考えることができます。GinにはデフォルトでMsgPackのレンダリングとバインディングのサポートが含まれているため、アプリケーションは適切なコンテンツタイプを指定して`c.Bind()`と`c.Render()`を使用するだけで、MsgPackでエンコードされたデータを送受信できます。

しかし、多くのアプリケーションはJSONだけを使用し、MsgPackを必要としません。その場合、MsgPackの依存関係はコンパイル後のバイナリを不必要に大きくします。`nomsgpack`ビルドタグを使用すると、これを取り除くことができます。

## MsgPackなしでのビルド

`go build`に`nomsgpack`タグを渡します：

```sh
go build -tags=nomsgpack .
```

他のGoコマンドでも使用できます：

```sh
go run -tags=nomsgpack .
go test -tags=nomsgpack ./...
```

## 変更点

`nomsgpack`を付けてビルドすると、Ginはコンパイル時にMsgPackのレンダリングとバインディングのコードを除外します。これには次のような実際の影響があります：

- MsgPackのシリアライズライブラリがリンクされないため、コンパイル後のバイナリが小さくなります。
- MsgPackデータをレンダリングまたはバインドしようとするハンドラは動作しなくなります。`c.ProtoBuf()`など、MsgPack以外のレンダラーには影響しません。
- JSON、XML、YAML、TOML、ProtoBufのすべての機能は引き続き通常どおり動作します。

:::note
APIがMsgPackレスポンスを提供せず、どこからも`render.MsgPack`を使用していなければ、このタグを安全に使用できます。既存のJSONハンドラとHTMLハンドラの動作は変わりません。
:::

## 結果の確認

ビルド結果を比較すると、バイナリサイズの削減を確認できます：

```sh
# Standard build
go build -o gin-app .
ls -lh gin-app

# Build without MsgPack
go build -tags=nomsgpack -o gin-app-nomsgpack .
ls -lh gin-app-nomsgpack
```

実際の削減量はアプリケーションによって異なりますが、通常、MsgPackを取り除くと最終的なバイナリが少し小さくなります。詳しい背景については、[元のプルリクエスト](https://github.com/gin-gonic/gin/pull/1852)を参照してください。
