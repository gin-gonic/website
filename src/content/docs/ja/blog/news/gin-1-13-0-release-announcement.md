---
title: "Gin 1.13.0 リリースのお知らせ: HTTP QUERYサポート、より安全なデフォルト、バグ修正など"
linkTitle: "Gin 1.13.0 リリースのお知らせ"
lastUpdated: 2026-12-26
---

## Gin v1.13.0 がリリースされました

Gin v1.13.0のリリースをお知らせします。このリリースでは、新しいHTTP `QUERY`メソッドをサポートし、より安全なサーバータイムアウトをデフォルトで適用します。また、ルーティングやバインディングでのpanicを含む、多くのバグを修正しました。

### アップグレード前の確認事項

ほとんどのアプリケーションはコードを変更せずにアップグレードできますが、まず次の4点を確認してください。

- **Go 1.26以上が必要:** GinにはGo **1.26**以上が必要になりました。
- **ヘッダー読み取りのデフォルトタイムアウト:** `Run`、`RunTLS`、`RunUnix`、`RunFd`、`RunListener`で起動したサーバーは、リクエストヘッダーの読み取りを10秒に制限するようになりました。制限は`Engine.ReadHeaderTimeout`で変更できます。ゼロを設定してもデフォルト値が使われるため、無効にする場合は独自の`http.Server`を使用してください。
- **`Any`に`QUERY`が追加:** `RouterGroup.Any`は`QUERY`メソッドも登録するようになりました。同じパスに`QUERY`を個別に登録している場合、ルートの重複により起動時にpanicが発生します。
- **`c.Errors`にリカバリーしたpanicを記録:** デフォルトのリカバリーハンドラーは、リカバリーしたpanicを`c.Errors`に追加するようになりました。`c.Errors`を記録または報告するミドルウェアには、これらのエントリが表示されるようになります。

### 主な機能

- **HTTP QUERYメソッド:** RFC 10008で定義された`QUERY`メソッドをサポートしました。クライアントはクエリパラメータをリクエストボディで送信できます（[#4806](https://github.com/gin-gonic/gin/pull/4806)、[#4830](https://github.com/gin-gonic/gin/pull/4830)、[#4878](https://github.com/gin-gonic/gin/pull/4878)）。フォームバインディングと`PostForm`は、`POST`と同じように`QUERY`のurlencodedボディを読み取ります（[#4997](https://github.com/gin-gonic/gin/pull/4997)）。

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

- **リクエストスキームの取得:** `c.Scheme()`は`http`または`https`を返します。リバースプロキシの背後でも利用できます（[#4655](https://github.com/gin-gonic/gin/pull/4655)）。転送ヘッダーは、信頼できるプロキシまたはUnixソケットからのリクエストでのみ使用されます（[#5024](https://github.com/gin-gonic/gin/pull/5024)）。Ginはデフォルトですべてのプロキシを信頼するため、結果を利用する前に`SetTrustedProxies`を設定してください。

- **PDFレンダリング:** `c.PDF()`は、正しいContent-TypeでPDFデータを書き込みます（[#4491](https://github.com/gin-gonic/gin/pull/4491)）。

### パフォーマンスと機能強化

- **ロガーの軽量化:** デフォルトのロガーは、`fmt.Sprintf`を使わずに各行を組み立て（[#4925](https://github.com/gin-gonic/gin/pull/4925)）、`io.WriteString`で書き込むようになりました（[#4652](https://github.com/gin-gonic/gin/pull/4652)）。
- **モダンなGoの書き方:** コードベースでGo 1.26の言語機能と標準ライブラリを活用するようになりました（[#5015](https://github.com/gin-gonic/gin/pull/5015)）。

### バグ修正

**サーバーとルーティング**

- **低速なヘッダー送信への対策:** デフォルトの`ReadHeaderTimeout`は、Slowloris型の攻撃からの保護に役立ちます（[#4800](https://github.com/gin-gonic/gin/pull/4800)、[#4950](https://github.com/gin-gonic/gin/pull/4950)）。
- **ルーターのpanic:** ルーターのskipped-nodesスタックのオーバーフローによるpanicを修正しました（[#4819](https://github.com/gin-gonic/gin/pull/4819)、[#4852](https://github.com/gin-gonic/gin/pull/4852)）。
- **信頼できるプロキシ:** `::ffff:192.0.2.1`のようなIPv4射影アドレスは、そのホストのみを信頼するようになりました（[#5000](https://github.com/gin-gonic/gin/pull/5000)）。

**バインディング**

- **自己参照する構造体:** 自身を参照する構造体をバインドしても、スタックオーバーフローが発生しなくなりました（[#4916](https://github.com/gin-gonic/gin/pull/4916)）。
- **コレクションのデフォルト値:** スライスや配列へのポインタでも、セミコロン区切りのデフォルト値が使えるようになりました（[#4837](https://github.com/gin-gonic/gin/pull/4837)）。
- **BSONのバリデーション:** BSONバインディングで構造体タグのバリデーションが実行されるようになりました（[#4985](https://github.com/gin-gonic/gin/pull/4985)）。
- **値やボディがない場合:** マップのバインディングでの空の値スライス（[#4984](https://github.com/gin-gonic/gin/pull/4984)）と、`ShouldBindBodyWith`でのnilのリクエストボディ（[#4841](https://github.com/gin-gonic/gin/pull/4841)）に関する問題を修正しました。

**Contextとレンダリング**

- **より完全なContextのコピー:** `Copy()`に`Errors`、`Accepted`、SameSiteモードが含まれるようになり（[#4695](https://github.com/gin-gonic/gin/pull/4695)、[#4961](https://github.com/gin-gonic/gin/pull/4961)）、`Keys`をロック下で読み取るようになりました（[#4854](https://github.com/gin-gonic/gin/pull/4854)）。
- **ファイルのアップロード:** `SaveUploadedFile`が既存のディレクトリの権限を変更しなくなりました（[#4702](https://github.com/gin-gonic/gin/pull/4702)）。
- **ファイルのダウンロード:** 非ASCIIの`FileAttachment`ファイル名に含まれる空白は、`%20`としてエンコードされるようになりました（[#4951](https://github.com/gin-gonic/gin/pull/4951)）。
- **AsciiJSONの絵文字:** `AsciiJSON`が、絵文字などU+FFFFを超える文字を正しくエスケープするようになりました（[#4693](https://github.com/gin-gonic/gin/pull/4693)）。
- **未対応のResponseWriter:** 基になるwriterが対応していない場合でも、`Hijack`と`CloseNotify`でpanicが発生しなくなりました（[#4645](https://github.com/gin-gonic/gin/pull/4645)）。

### ビルド、依存関係、CIの更新

- **セキュリティ更新:** 既知の脆弱性を修正するために`golang.org/x/crypto`を更新し（[#4832](https://github.com/gin-gonic/gin/pull/4832)）、`golang.org/x/net`をv0.64.0に更新しました（[#4980](https://github.com/gin-gonic/gin/pull/4980)）。
- **その他の依存関係:** `quic-go`をv0.60.0（[#4713](https://github.com/gin-gonic/gin/pull/4713)）、`validator`をv10.30.3（[#4707](https://github.com/gin-gonic/gin/pull/4707)）に更新しました。

主な変更点はすべて[変更履歴](https://github.com/gin-gonic/gin/blob/v1.13.0/CHANGELOG.md)をご覧ください。

---

問題の報告、変更のレビュー、コードの貢献をしてくださった皆様に感謝します。

Gin 1.13.0を試してみませんか？`go get github.com/gin-gonic/gin@v1.13.0`を実行するか、[GitHubのリリースページ](https://github.com/gin-gonic/gin/releases/tag/v1.13.0)をご覧のうえ、ご感想をお聞かせください！
