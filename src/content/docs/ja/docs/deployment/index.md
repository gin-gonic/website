---
title: "デプロイメント"
sidebar:
  order: 10
---

Ginプロジェクトはあらゆるクラウドプロバイダーに簡単にデプロイできます。

## [Railway](https://www.railway.com)

Railwayは、アプリケーションやサービスのデプロイ、管理、スケーリングを行うための最先端のクラウド開発プラットフォームです。スケーラブルで使いやすい単一のプラットフォームで、サーバーからオブザーバビリティまでのインフラスタックをシンプルにします。

Railwayの[Ginプロジェクトのデプロイガイド](https://docs.railway.com/guides/gin)に従ってください。

## [Seenode](https://seenode.com)

Seenodeは、アプリケーションを迅速かつ効率的にデプロイしたい開発者向けに設計された、モダンなクラウドプラットフォームです。gitベースのデプロイ、SSL証明書の自動発行、組み込みのデータベース、そしてGinアプリケーションを数分で公開できる洗練されたインターフェースを提供します。

Seenodeの[Ginプロジェクトのデプロイガイド](https://seenode.com/docs/frameworks/go/gin)に従ってください。

## [Koyeb](https://www.koyeb.com)

Koyebは、アプリをグローバルにデプロイできる開発者向けのサーバーレスプラットフォームです。gitベースのデプロイ、TLS暗号化、ネイティブなオートスケーリング、グローバルなエッジネットワーク、組み込みのサービスメッシュとサービスディスカバリーを備えています。

Koyebの[Ginプロジェクトのデプロイガイド](https://www.koyeb.com/tutorials/deploy-go-gin-on-koyeb)に従ってください。

## [Qovery](https://www.qovery.com)

Qoveryは、データベース、SSL、グローバルCDN、Gitによる自動デプロイを備えた無料のクラウドホスティングを提供します。

詳細は[Qovery](https://hub.qovery.com/guides/getting-started/deploy-your-first-application/)を参照してください。

## [Render](https://render.com)

Renderは、Goのネイティブサポート、フルマネージドSSL、データベース、ダウンタイムなしのデプロイ、HTTP/2、WebSocketサポートを提供するモダンなクラウドプラットフォームです。

Renderの[Ginプロジェクトのデプロイガイド](https://render.com/docs/deploy-go-gin)に従ってください。

## [Google App Engine](https://cloud.google.com/appengine/)

GAEでGoアプリケーションをデプロイする方法は2つあります。スタンダード環境は使いやすい一方でカスタマイズ性が低く、セキュリティ上の理由から[システムコール](https://github.com/gin-gonic/gin/issues/1639)が制限されます。フレキシブル環境では、任意のフレームワークやライブラリを実行できます。

詳細を確認して希望する環境を選択するには、[Google App EngineでのGo](https://cloud.google.com/appengine/docs/go/)を参照してください。

## セルフホスト

Ginプロジェクトはセルフホスト方式でもデプロイできます。デプロイアーキテクチャとセキュリティの考慮事項はターゲット環境によって異なります。以下のセクションでは、デプロイを計画する際に検討すべき設定オプションの概要のみを提示します。

## 設定オプション

Ginプロジェクトのデプロイは、環境変数またはコード内で直接チューニングできます。

Ginの設定に利用可能な環境変数は以下の通りです：

| 環境変数 | 説明 |
| --- | --- |
| PORT | `router.Run()`（引数なし）でGinサーバーを起動するときにリッスンするTCPポート。 |
| GIN_MODE | `debug`、`release`、`test`のいずれかを設定します。デバッグ出力を行うタイミングなど、Ginのモードを管理します。コード内で`gin.SetMode(gin.ReleaseMode)`または`gin.SetMode(gin.TestMode)`を使用して設定することもできます。 |

以下のコードでGinを設定できます。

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

信頼済みプロキシの設定については、[信頼済みプロキシ](/ja/docs/server-config/trusted-proxies/)を参照してください。
