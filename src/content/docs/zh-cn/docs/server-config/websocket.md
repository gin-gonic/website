---
title: "WebSocket 支持"
sidebar:
  order: 9
---

Gin 不包含内置的 WebSocket 实现，但可以与 [gorilla/websocket](https://github.com/gorilla/websocket) 包无缝集成。由于 Gin 处理函数接收底层的 `http.ResponseWriter` 和 `*http.Request`，你可以用最少的代码将任何 Gin 路由升级为 WebSocket 连接。

## 安装

安装 `gorilla/websocket` 包：

```bash
go get github.com/gorilla/websocket
```

## 基本回显服务器

最简单的 WebSocket 服务器从客户端读取一条消息，然后原样返回。这是理解升级过程的良好起点。

```go
package main

import (
  "log"
  "net/http"

  "github.com/gin-gonic/gin"
  "github.com/gorilla/websocket"
)

var upgrader = websocket.Upgrader{
  // Allow all origins for development; restrict this in production.
  CheckOrigin: func(r *http.Request) bool {
    return true
  },
}

func handleWebSocket(c *gin.Context) {
  conn, err := upgrader.Upgrade(c.Writer, c.Request, nil)
  if err != nil {
    log.Printf("WebSocket upgrade error: %v", err)
    return
  }
  defer conn.Close()

  for {
    messageType, message, err := conn.ReadMessage()
    if err != nil {
      log.Printf("Read error: %v", err)
      break
    }
    log.Printf("Received: %s", message)

    if err := conn.WriteMessage(messageType, message); err != nil {
      log.Printf("Write error: %v", err)
      break
    }
  }
}

func main() {
  router := gin.Default()
  router.GET("/ws", handleWebSocket)
  router.Run(":8080")
}
```

## 聊天广播示例

一个更实用的示例：一个简单的聊天服务器，将收到的每条消息广播给所有已连接的客户端。

```go
package main

import (
  "log"
  "net/http"
  "sync"

  "github.com/gin-gonic/gin"
  "github.com/gorilla/websocket"
)

var upgrader = websocket.Upgrader{
  CheckOrigin: func(r *http.Request) bool {
    return true
  },
}

type Hub struct {
  mu      sync.RWMutex
  clients map[*websocket.Conn]bool
}

func newHub() *Hub {
  return &Hub{
    clients: make(map[*websocket.Conn]bool),
  }
}

func (h *Hub) addClient(conn *websocket.Conn) {
  h.mu.Lock()
  defer h.mu.Unlock()
  h.clients[conn] = true
}

func (h *Hub) removeClient(conn *websocket.Conn) {
  h.mu.Lock()
  defer h.mu.Unlock()
  delete(h.clients, conn)
  conn.Close()
}

func (h *Hub) broadcast(messageType int, message []byte) {
  h.mu.RLock()
  defer h.mu.RUnlock()
  for conn := range h.clients {
    if err := conn.WriteMessage(messageType, message); err != nil {
      log.Printf("Broadcast error: %v", err)
    }
  }
}

func main() {
  hub := newHub()
  router := gin.Default()

  router.GET("/ws", func(c *gin.Context) {
    conn, err := upgrader.Upgrade(c.Writer, c.Request, nil)
    if err != nil {
      log.Printf("Upgrade error: %v", err)
      return
    }
    hub.addClient(conn)
    defer hub.removeClient(conn)

    for {
      messageType, message, err := conn.ReadMessage()
      if err != nil {
        log.Printf("Read error: %v", err)
        break
      }
      hub.broadcast(messageType, message)
    }
  })

  router.Run(":8080")
}
```

> **注意：** 上面的广播示例在持有读锁的同时向多个连接写入。在生产环境中，请考虑为每个客户端使用一个 channel 发送消息，以免慢速连接阻塞广播循环。生产级的实现模式请参阅 [gorilla/websocket 聊天示例](https://github.com/gorilla/websocket/tree/main/examples/chat)。

## 连接升级与配置

`websocket.Upgrader` 控制如何将 HTTP 连接升级为 WebSocket。主要字段如下：

```go
var upgrader = websocket.Upgrader{
  // ReadBufferSize and WriteBufferSize specify the I/O buffer sizes in bytes.
  // The default (4096) works for most use cases. Increase them for large messages.
  ReadBufferSize:  1024,
  WriteBufferSize: 1024,

  // CheckOrigin controls whether the request Origin header is acceptable.
  // By default it rejects cross-origin requests. Override it for CORS support.
  CheckOrigin: func(r *http.Request) bool {
    origin := r.Header.Get("Origin")
    return origin == "https://your-app.example.com"
  },

  // Subprotocols specifies the server's supported protocols in order of preference.
  Subprotocols: []string{"graphql-ws", "graphql-transport-ws"},
}
```

你还可以在升级过程中设置响应头：

```go
func handleWebSocket(c *gin.Context) {
  responseHeader := http.Header{}
  responseHeader.Set("X-Custom-Header", "value")

  conn, err := upgrader.Upgrade(c.Writer, c.Request, responseHeader)
  if err != nil {
    log.Printf("Upgrade error: %v", err)
    return
  }
  defer conn.Close()
  // ...
}
```

## 最佳实践

### 使用 Ping/Pong 检查连接健康状况

WebSocket 连接可能会在没有任何提示的情况下失效。使用 ping/pong 帧来检测已断开的连接：

```go
import "time"

const (
  pongWait   = 60 * time.Second
  pingPeriod = (pongWait * 9) / 10 // must be less than pongWait
)

func handleWebSocket(c *gin.Context) {
  conn, err := upgrader.Upgrade(c.Writer, c.Request, nil)
  if err != nil {
    return
  }
  defer conn.Close()

  conn.SetReadDeadline(time.Now().Add(pongWait))
  conn.SetPongHandler(func(string) error {
    conn.SetReadDeadline(time.Now().Add(pongWait))
    return nil
  })

  // Start a goroutine to send pings.
  go func() {
    ticker := time.NewTicker(pingPeriod)
    defer ticker.Stop()
    for range ticker.C {
      if err := conn.WriteMessage(websocket.PingMessage, nil); err != nil {
        return
      }
    }
  }()

  // Read loop
  for {
    _, message, err := conn.ReadMessage()
    if err != nil {
      break
    }
    log.Printf("Received: %s", message)
  }
}
```

### 连接清理

使用完毕后，务必关闭连接并释放资源：

- 升级成功后立即使用 `defer conn.Close()`。
- 读取循环退出时，从所有共享数据结构（例如聊天示例中的 hub）中移除连接。
- 设置读写截止时间，防止空闲连接导致 goroutine 泄漏。

### 并发写入

`gorilla/websocket` 包**不支持**对单个连接进行并发写入。如果多个 goroutine 需要写入，请使用以下方法之一将访问串行化：

- **Mutex：** 使用 `sync.Mutex` 保护写入操作。
- **Channel：** 将所有传出消息汇集到一个 channel，由单个写入 goroutine 消费。

通常推荐使用 channel 方法，因为它能自然地处理背压，并将写入逻辑集中在一处。

## 测试

### 使用 wscat

[wscat](https://github.com/websockets/wscat) 是一个命令行 WebSocket 客户端。使用 npm 安装：

```bash
npm install -g wscat
```

连接到你的服务器：

```bash
wscat -c ws://localhost:8080/ws
```

输入一条消息并按 Enter 键，回显服务器会将其返回。

### 使用 curl

curl 7.86+ 支持 WebSocket。连接到回显服务器：

```bash
curl --include \
  --no-buffer \
  --header "Connection: Upgrade" \
  --header "Upgrade: websocket" \
  --header "Sec-WebSocket-Version: 13" \
  --header "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  http://localhost:8080/ws
```

> 对于交互式测试，`wscat` 比 curl 更方便，因为它会自动处理 WebSocket 帧协议。

## 另请参阅

- [gorilla/websocket 文档](https://pkg.go.dev/github.com/gorilla/websocket)
- [gorilla/websocket 聊天示例](https://github.com/gorilla/websocket/tree/main/examples/chat) -- 生产级聊天示例，每个客户端使用独立的写入 goroutine
- [RFC 6455 -- WebSocket 协议](https://datatracker.ietf.org/doc/html/rfc6455)
- [自定义 HTTP 配置](/zh-cn/docs/server-config/custom-http-config/) -- 自定义与 Gin 配合使用的底层 HTTP 服务器
