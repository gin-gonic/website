---
title: "Gin 1.13.0 发布公告：支持 HTTP QUERY、更安全的默认值、错误修复及更多"
linkTitle: "Gin 1.13.0 发布公告"
lastUpdated: 2026-12-26
---

## Gin v1.13.0 正式发布

我们很高兴宣布 Gin v1.13.0 正式发布。此版本支持新的 HTTP `QUERY` 方法，默认应用更安全的服务器超时设置，并修复了大量错误，包括路由和绑定中的多个 panic。

### 升级前请注意

大多数应用无需修改代码即可升级，但请先确认以下四点：

- **最低需要 Go 1.26：** Gin 现在需要 Go **1.26** 或更高版本。
- **默认的请求头读取超时：** 使用 `Run`、`RunTLS`、`RunUnix`、`RunFd` 或 `RunListener` 启动的服务器，现在读取请求头的时间上限为 10 秒。可以通过 `Engine.ReadHeaderTimeout` 调整。设为零仍会使用默认值，如需禁用，请使用自定义的 `http.Server`。
- **`Any` 包含 `QUERY`：** `RouterGroup.Any` 现在也会注册 `QUERY` 方法。如果你已经在同一路径上单独注册了 `QUERY`，Gin 会在启动时因路由重复而 panic。
- **`c.Errors` 包含已恢复的 panic：** 默认的 recovery 处理函数现在会把恢复的 panic 添加到 `c.Errors`。记录或上报 `c.Errors` 的中间件将开始看到这些条目。

### 主要特性

- **HTTP QUERY 方法：** Gin 现在支持 RFC 10008 定义的 `QUERY` 方法，客户端可以把查询参数放在请求体中（[#4806](https://github.com/gin-gonic/gin/pull/4806)、[#4830](https://github.com/gin-gonic/gin/pull/4830)、[#4878](https://github.com/gin-gonic/gin/pull/4878)）。表单绑定和 `PostForm` 会读取 `QUERY` 请求的 urlencoded 请求体，行为与 `POST` 相同（[#4997](https://github.com/gin-gonic/gin/pull/4997)）：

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

- **获取请求的 scheme：** `c.Scheme()` 返回 `http` 或 `https`，在反向代理之后同样适用（[#4655](https://github.com/gin-gonic/gin/pull/4655)）。只有来自受信任代理或 Unix socket 的请求，才会采用转发的请求头（[#5024](https://github.com/gin-gonic/gin/pull/5024)）。Gin 默认信任所有代理，因此在依赖该结果之前，请先配置 `SetTrustedProxies`。

- **PDF 渲染：** `c.PDF()` 以正确的内容类型写入 PDF 数据（[#4491](https://github.com/gin-gonic/gin/pull/4491)）。

### 性能和增强

- **更轻量的日志器：** 默认日志器不再使用 `fmt.Sprintf` 构建每行日志（[#4925](https://github.com/gin-gonic/gin/pull/4925)），并改用 `io.WriteString` 写入（[#4652](https://github.com/gin-gonic/gin/pull/4652)）。
- **现代化的 Go 写法：** 代码库已采用 Go 1.26 的语言和标准库特性（[#5015](https://github.com/gin-gonic/gin/pull/5015)）。

### 错误修复

**服务器与路由**

- **防范缓慢发送请求头：** 默认的 `ReadHeaderTimeout` 有助于防范 Slowloris 类型的攻击（[#4800](https://github.com/gin-gonic/gin/pull/4800)、[#4950](https://github.com/gin-gonic/gin/pull/4950)）。
- **路由器 panic：** 修复了路由器 skipped-nodes 栈溢出导致的 panic（[#4819](https://github.com/gin-gonic/gin/pull/4819)、[#4852](https://github.com/gin-gonic/gin/pull/4852)）。
- **受信任代理：** `::ffff:192.0.2.1` 这类 IPv4 映射地址，现在只会信任该主机（[#5000](https://github.com/gin-gonic/gin/pull/5000)）。

**绑定**

- **自引用结构体：** 绑定引用自身的结构体时，不再导致栈溢出（[#4916](https://github.com/gin-gonic/gin/pull/4916)）。
- **集合默认值：** 指向切片和数组的指针字段，现在可以使用以分号分隔的默认值（[#4837](https://github.com/gin-gonic/gin/pull/4837)）。
- **BSON 验证：** BSON 绑定现在会执行结构体标签验证（[#4985](https://github.com/gin-gonic/gin/pull/4985)）。
- **缺失的值与请求体：** 修复了 map 绑定遇到空值切片（[#4984](https://github.com/gin-gonic/gin/pull/4984)），以及 `ShouldBindBodyWith` 遇到 nil 请求体时的问题（[#4841](https://github.com/gin-gonic/gin/pull/4841)）。

**Context 与渲染**

- **更完整的 Context 副本：** `Copy()` 现在包含 `Errors`、`Accepted` 和 SameSite 模式（[#4695](https://github.com/gin-gonic/gin/pull/4695)、[#4961](https://github.com/gin-gonic/gin/pull/4961)），并在锁的保护下读取 `Keys`（[#4854](https://github.com/gin-gonic/gin/pull/4854)）。
- **文件上传：** `SaveUploadedFile` 不再更改已有目录的权限（[#4702](https://github.com/gin-gonic/gin/pull/4702)）。
- **文件下载：** `FileAttachment` 的非 ASCII 文件名中，空格现在会编码为 `%20`（[#4951](https://github.com/gin-gonic/gin/pull/4951)）。
- **AsciiJSON 中的 emoji：** `AsciiJSON` 现在能正确转义 emoji 和其他高于 U+FFFF 的字符（[#4693](https://github.com/gin-gonic/gin/pull/4693)）。
- **不支持的 ResponseWriter：** 当底层 writer 不支持 `Hijack` 或 `CloseNotify` 时，调用它们不再引发 panic（[#4645](https://github.com/gin-gonic/gin/pull/4645)）。

### 构建、依赖和 CI 更新

- **安全更新：** 更新 `golang.org/x/crypto` 以修补已知漏洞（[#4832](https://github.com/gin-gonic/gin/pull/4832)），并将 `golang.org/x/net` 更新至 v0.64.0（[#4980](https://github.com/gin-gonic/gin/pull/4980)）。
- **其他依赖：** 将 `quic-go` 更新至 v0.60.0（[#4713](https://github.com/gin-gonic/gin/pull/4713)），`validator` 更新至 v10.30.3（[#4707](https://github.com/gin-gonic/gin/pull/4707)）。

所有重要变更请参阅[更新日志](https://github.com/gin-gonic/gin/blob/v1.13.0/CHANGELOG.md)。

---

感谢每一位报告问题、审阅变更和贡献代码的朋友。

准备好试用 Gin 1.13.0 了吗？运行 `go get github.com/gin-gonic/gin@v1.13.0`，或查看 [GitHub 上的发布页面](https://github.com/gin-gonic/gin/releases/tag/v1.13.0)，并告诉我们你的想法！
