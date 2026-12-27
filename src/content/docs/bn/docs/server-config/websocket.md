---
title: "WebSocket সাপোর্ট"
sidebar:
  order: 9
---

Gin-এ বিল্ট-ইন WebSocket ইমপ্লিমেন্টেশন নেই, তবে এটি [gorilla/websocket](https://github.com/gorilla/websocket) প্যাকেজের সঙ্গে অনায়াসে কাজ করে। Gin হ্যান্ডলার মূল `http.ResponseWriter` ও `*http.Request` পায়, তাই যেকোনো Gin রাউটকে খুব সহজেই WebSocket সংযোগে আপগ্রেড করা যায়।

## ইনস্টলেশন

`gorilla/websocket` প্যাকেজটি ইনস্টল করুন:

```bash
go get github.com/gorilla/websocket
```

## সাধারণ ইকো সার্ভার

সবচেয়ে সরল WebSocket সার্ভার ক্লায়েন্টের কাছ থেকে একটি মেসেজ পড়ে এবং সেটিই ফেরত পাঠায়। আপগ্রেড প্রক্রিয়াটি বোঝার জন্য এটি একটি ভালো সূচনা।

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

## চ্যাট ব্রডকাস্টের উদাহরণ

আরও বাস্তবসম্মত একটি উদাহরণ: একটি সরল চ্যাট সার্ভার, যা আসা প্রতিটি মেসেজ সংযুক্ত সব ক্লায়েন্টের কাছে ব্রডকাস্ট করে।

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

> **দ্রষ্টব্য:** উপরের ব্রডকাস্ট উদাহরণটি একটি রিড লক ধরে রেখে একাধিক সংযোগে লেখে। প্রোডাকশনে প্রতিটি ক্লায়েন্টের জন্য আলাদা চ্যানেলের মাধ্যমে মেসেজ পাঠানোর কথা বিবেচনা করুন, যাতে ধীর কোনো সংযোগের কারণে ব্রডকাস্ট লুপ আটকে না যায়। প্রোডাকশনের উপযোগী প্যাটার্নের জন্য [gorilla/websocket-এর চ্যাট উদাহরণ](https://github.com/gorilla/websocket/tree/main/examples/chat) দেখুন।

## সংযোগ আপগ্রেড ও কনফিগারেশন

HTTP সংযোগ কীভাবে WebSocket-এ আপগ্রেড হবে, তা `websocket.Upgrader` নিয়ন্ত্রণ করে। এর প্রধান ফিল্ডগুলো:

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

আপগ্রেডের সময় রেসপন্স হেডারও সেট করতে পারেন:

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

## উত্তম অনুশীলন

### সংযোগ সচল রাখতে Ping/Pong

WebSocket সংযোগ কোনো ইঙ্গিত ছাড়াই অচল হয়ে যেতে পারে। অচল সংযোগ শনাক্ত করতে ping/pong ফ্রেম ব্যবহার করুন:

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

### সংযোগ পরিষ্কার করা

কাজ শেষ হলে সব সময় সংযোগ বন্ধ করুন এবং রিসোর্স ছেড়ে দিন:

- আপগ্রেড সফল হওয়ার ঠিক পরেই `defer conn.Close()` ব্যবহার করুন।
- রিড লুপ শেষ হলে শেয়ার করা ডেটা স্ট্রাকচার (যেমন চ্যাট উদাহরণের হাব) থেকে সংযোগটি সরিয়ে দিন।
- নিষ্ক্রিয় সংযোগের কারণে গোরুটিন লিক ঠেকাতে রিড ও রাইট ডেডলাইন সেট করুন।

### একই সময়ে একাধিক রাইট

`gorilla/websocket` প্যাকেজ একটি সংযোগে একই সময়ে একাধিক রাইট সাপোর্ট **করে না**। একাধিক গোরুটিনের লেখার প্রয়োজন হলে নিচের যেকোনো একটি উপায়ে রাইটগুলো একটির পর একটি করান:

- **মিউটেক্স:** `sync.Mutex` দিয়ে রাইট সুরক্ষিত রাখুন।
- **চ্যানেল:** বাইরে পাঠানোর সব মেসেজ একটিমাত্র চ্যানেলে দিন, যেখান থেকে একটি রাইটার গোরুটিন সেগুলো পড়ে।

সাধারণত চ্যানেলের পদ্ধতিটিই বেশি পছন্দনীয়, কারণ এটি স্বাভাবিকভাবেই ব্যাক-প্রেশার সামলায় এবং লেখার লজিক এক জায়গায় রাখে।

## টেস্টিং

### wscat ব্যবহার করে

[wscat](https://github.com/websockets/wscat) একটি কমান্ড-লাইন WebSocket ক্লায়েন্ট। npm দিয়ে এটি ইনস্টল করুন:

```bash
npm install -g wscat
```

আপনার সার্ভারে সংযোগ করুন:

```bash
wscat -c ws://localhost:8080/ws
```

একটি মেসেজ লিখে Enter চাপুন। ইকো সার্ভার সেটি ফেরত পাঠাবে।

### curl ব্যবহার করে

curl 7.86+ সংস্করণ WebSocket সাপোর্ট করে। ইকো সার্ভারে একটি মেসেজ পাঠান:

```bash
curl --include \
  --no-buffer \
  --header "Connection: Upgrade" \
  --header "Upgrade: websocket" \
  --header "Sec-WebSocket-Version: 13" \
  --header "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  http://localhost:8080/ws
```

> ইন্টারঅ্যাকটিভ টেস্টিংয়ের জন্য curl-এর চেয়ে `wscat` বেশি সুবিধাজনক, কারণ এটি WebSocket ফ্রেমিং প্রোটোকল স্বয়ংক্রিয়ভাবে সামলায়।

## আরও দেখুন

- [gorilla/websocket ডকুমেন্টেশন](https://pkg.go.dev/github.com/gorilla/websocket)
- [gorilla/websocket-এর চ্যাট উদাহরণ](https://github.com/gorilla/websocket/tree/main/examples/chat) -- প্রোডাকশনের উপযোগী চ্যাট, যেখানে প্রতিটি ক্লায়েন্টের জন্য আলাদা রাইট গোরুটিন আছে
- [RFC 6455 -- The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
- [কাস্টম HTTP কনফিগারেশন](/bn/docs/server-config/custom-http-config/) -- Gin-এর সঙ্গে ব্যবহৃত মূল HTTP সার্ভার কাস্টমাইজ করা
