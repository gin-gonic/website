---
title: "Gin 1.13.0 發布公告：支援 HTTP QUERY、更安全的預設值、錯誤修復及更多"
linkTitle: "Gin 1.13.0 發布公告"
lastUpdated: 2026-12-26
---

## Gin v1.13.0 正式發布

我們很高興宣布 Gin v1.13.0 正式發布。這個版本支援新的 HTTP `QUERY` 方法、預設套用更安全的伺服器逾時設定，並修復了許多錯誤，包括路由和綁定中的數個 panic。

### 升級前請注意

大多數應用程式不需要修改程式碼就能升級，但請先確認以下四點：

- **最低需要 Go 1.26：** Gin 現在需要 Go **1.26** 或以上版本。
- **預設的標頭讀取逾時：** 使用 `Run`、`RunTLS`、`RunUnix`、`RunFd` 或 `RunListener` 啟動的伺服器，現在讀取請求標頭的時間上限為 10 秒。你可以用 `Engine.ReadHeaderTimeout` 調整。設為零仍會使用預設值，如果需要停用，請使用自訂的 `http.Server`。
- **`Any` 包含 `QUERY`：** `RouterGroup.Any` 現在也會註冊 `QUERY` 方法。如果你已經在同一個路徑另外註冊 `QUERY`，Gin 會在啟動時因為路由重複而 panic。
- **`c.Errors` 包含已恢復的 panic：** 預設的 recovery 處理函式現在會把恢復的 panic 加入 `c.Errors`。會記錄或回報 `c.Errors` 的中介軟體將開始看到這些項目。

### 主要功能

- **HTTP QUERY 方法：** Gin 現在支援 RFC 10008 定義的 `QUERY` 方法，讓客戶端可以把查詢參數放在請求主體中（[#4806](https://github.com/gin-gonic/gin/pull/4806)、[#4830](https://github.com/gin-gonic/gin/pull/4830)、[#4878](https://github.com/gin-gonic/gin/pull/4878)）。表單綁定和 `PostForm` 會讀取 `QUERY` 請求的 urlencoded 主體，行為和 `POST` 相同（[#4997](https://github.com/gin-gonic/gin/pull/4997)）：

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

- **取得請求的 scheme：** `c.Scheme()` 會回傳 `http` 或 `https`，在反向代理後方也適用（[#4655](https://github.com/gin-gonic/gin/pull/4655)）。只有來自受信任代理或 Unix socket 的請求，才會採用轉發標頭（[#5024](https://github.com/gin-gonic/gin/pull/5024)）。Gin 預設信任所有代理，因此在依賴這個結果之前，請先設定 `SetTrustedProxies`。

- **PDF 渲染：** `c.PDF()` 會以正確的內容類型寫入 PDF 資料（[#4491](https://github.com/gin-gonic/gin/pull/4491)）。

### 效能與增強

- **更輕量的日誌器：** 預設日誌器不再使用 `fmt.Sprintf` 組合每一行日誌（[#4925](https://github.com/gin-gonic/gin/pull/4925)），並改用 `io.WriteString` 寫入（[#4652](https://github.com/gin-gonic/gin/pull/4652)）。
- **現代化的 Go 寫法：** 程式碼已採用 Go 1.26 的語言和標準函式庫功能（[#5015](https://github.com/gin-gonic/gin/pull/5015)）。

### 錯誤修復

**伺服器與路由**

- **防範緩慢傳送標頭：** 預設的 `ReadHeaderTimeout` 有助於防範 Slowloris 類型的攻擊（[#4800](https://github.com/gin-gonic/gin/pull/4800)、[#4950](https://github.com/gin-gonic/gin/pull/4950)）。
- **路由器 panic：** 修復了路由器 skipped-nodes 堆疊溢位造成的 panic（[#4819](https://github.com/gin-gonic/gin/pull/4819)、[#4852](https://github.com/gin-gonic/gin/pull/4852)）。
- **受信任代理：** `::ffff:192.0.2.1` 這類 IPv4 對映位址，現在只會信任該主機（[#5000](https://github.com/gin-gonic/gin/pull/5000)）。

**綁定**

- **自我參照的結構體：** 綁定參照自身的結構體時，不再造成堆疊溢位（[#4916](https://github.com/gin-gonic/gin/pull/4916)）。
- **集合預設值：** 指向切片和陣列的指標欄位，現在可以使用以分號分隔的預設值（[#4837](https://github.com/gin-gonic/gin/pull/4837)）。
- **BSON 驗證：** BSON 綁定現在會執行結構體標籤驗證（[#4985](https://github.com/gin-gonic/gin/pull/4985)）。
- **缺少的值與主體：** 修復了 map 綁定遇到空值切片（[#4984](https://github.com/gin-gonic/gin/pull/4984)），以及 `ShouldBindBodyWith` 遇到 nil 請求主體時的問題（[#4841](https://github.com/gin-gonic/gin/pull/4841)）。

**Context 與渲染**

- **更完整的 Context 複本：** `Copy()` 現在包含 `Errors`、`Accepted` 和 SameSite 模式（[#4695](https://github.com/gin-gonic/gin/pull/4695)、[#4961](https://github.com/gin-gonic/gin/pull/4961)），並在鎖的保護下讀取 `Keys`（[#4854](https://github.com/gin-gonic/gin/pull/4854)）。
- **檔案上傳：** `SaveUploadedFile` 不再變更既有目錄的權限（[#4702](https://github.com/gin-gonic/gin/pull/4702)）。
- **檔案下載：** `FileAttachment` 的非 ASCII 檔名中，空格現在會編碼為 `%20`（[#4951](https://github.com/gin-gonic/gin/pull/4951)）。
- **AsciiJSON 中的 emoji：** `AsciiJSON` 現在能正確跳脫 emoji 和其他高於 U+FFFF 的字元（[#4693](https://github.com/gin-gonic/gin/pull/4693)）。
- **不支援的 ResponseWriter：** 當底層的 writer 不支援 `Hijack` 或 `CloseNotify` 時，呼叫它們不再引發 panic（[#4645](https://github.com/gin-gonic/gin/pull/4645)）。

### 建構、依賴項與 CI 更新

- **安全性更新：** 更新 `golang.org/x/crypto` 以修補已知漏洞（[#4832](https://github.com/gin-gonic/gin/pull/4832)），並將 `golang.org/x/net` 更新至 v0.64.0（[#4980](https://github.com/gin-gonic/gin/pull/4980)）。
- **其他依賴項：** 將 `quic-go` 更新至 v0.60.0（[#4713](https://github.com/gin-gonic/gin/pull/4713)），`validator` 更新至 v10.30.3（[#4707](https://github.com/gin-gonic/gin/pull/4707)）。

所有重要變更請參閱[更新日誌](https://github.com/gin-gonic/gin/blob/v1.13.0/CHANGELOG.md)。

---

感謝每一位回報問題、審查變更和貢獻程式碼的朋友。

準備好嘗試 Gin 1.13.0 了嗎？執行 `go get github.com/gin-gonic/gin@v1.13.0`，或查看 [GitHub 上的發布頁面](https://github.com/gin-gonic/gin/releases/tag/v1.13.0)，並告訴我們你的想法！
