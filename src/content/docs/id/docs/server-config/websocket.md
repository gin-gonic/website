---
title: "Dukungan WebSocket"
sidebar:
  order: 9
---

Gin tidak menyertakan implementasi WebSocket bawaan, tetapi terintegrasi dengan mulus dengan paket [gorilla/websocket](https://github.com/gorilla/websocket). Karena handler Gin menerima `http.ResponseWriter` dan `*http.Request` yang mendasari, Anda dapat meng-upgrade rute Gin mana pun ke koneksi WebSocket dengan usaha minimal.

## Instalasi

Instal paket `gorilla/websocket`:

```bash
go get github.com/gorilla/websocket
```

## Server Echo Dasar

Server WebSocket paling sederhana membaca pesan dari klien lalu mengirimkannya kembali. Ini adalah titik awal yang baik untuk memahami proses upgrade.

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

## Contoh Siaran Chat

Contoh yang lebih praktis: server chat sederhana yang menyiarkan setiap pesan masuk ke semua klien yang terhubung.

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

> **Catatan:** Contoh siaran di atas menulis ke beberapa koneksi sambil memegang read lock. Untuk penggunaan produksi, pertimbangkan mengirim pesan melalui satu channel per klien agar koneksi yang lambat tidak memblokir loop siaran. Lihat [contoh chat gorilla/websocket](https://github.com/gorilla/websocket/tree/main/examples/chat) untuk pola yang siap produksi.

## Upgrade dan Konfigurasi Koneksi

`websocket.Upgrader` mengontrol cara koneksi HTTP di-upgrade ke WebSocket. Field utama:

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

Anda juga dapat mengatur header respons saat proses upgrade:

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

## Praktik Terbaik

### Ping/Pong untuk Kesehatan Koneksi

Koneksi WebSocket dapat terputus tanpa pemberitahuan. Gunakan frame ping/pong untuk mendeteksi koneksi yang mati:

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

### Pembersihan Koneksi

Selalu tutup koneksi dan lepaskan sumber daya setelah selesai:

- Gunakan `defer conn.Close()` segera setelah upgrade berhasil.
- Hapus koneksi dari semua struktur data bersama (seperti hub dalam contoh chat) saat loop pembacaan berakhir.
- Tetapkan batas waktu baca dan tulis untuk mencegah kebocoran goroutine dari koneksi yang menganggur.

### Penulisan Bersamaan

Paket `gorilla/websocket` **tidak** mendukung penulisan bersamaan ke satu koneksi. Jika beberapa goroutine perlu menulis, serialkan akses dengan salah satu pendekatan berikut:

- **Mutex:** Lindungi penulisan dengan `sync.Mutex`.
- **Channel:** Salurkan semua pesan keluar melalui satu channel yang dikonsumsi oleh satu goroutine penulis.

Pendekatan channel umumnya lebih disukai karena secara alami menangani back-pressure dan menjaga logika penulisan di satu tempat.

## Pengujian

### Menggunakan wscat

[wscat](https://github.com/websockets/wscat) adalah klien WebSocket baris perintah. Instal dengan npm:

```bash
npm install -g wscat
```

Hubungkan ke server Anda:

```bash
wscat -c ws://localhost:8080/ws
```

Ketik pesan lalu tekan Enter. Server echo akan mengirimkannya kembali.

### Menggunakan curl

curl 7.86+ mendukung WebSocket. Hubungkan ke server echo:

```bash
curl --include \
  --no-buffer \
  --header "Connection: Upgrade" \
  --header "Upgrade: websocket" \
  --header "Sec-WebSocket-Version: 13" \
  --header "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  http://localhost:8080/ws
```

> Untuk pengujian interaktif, `wscat` lebih praktis daripada curl karena menangani protokol framing WebSocket secara otomatis.

## Lihat juga

- [Dokumentasi gorilla/websocket](https://pkg.go.dev/github.com/gorilla/websocket)
- [Contoh chat gorilla/websocket](https://github.com/gorilla/websocket/tree/main/examples/chat) -- chat siap produksi dengan goroutine penulis per klien
- [RFC 6455 -- Protokol WebSocket](https://datatracker.ietf.org/doc/html/rfc6455)
- [Konfigurasi HTTP kustom](/id/docs/server-config/custom-http-config/) -- menyesuaikan server HTTP dasar yang digunakan dengan Gin
