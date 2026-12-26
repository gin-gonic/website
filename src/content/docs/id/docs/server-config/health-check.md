---
title: "Pemeriksaan Kesehatan"
sidebar:
  order: 12
---

Endpoint pemeriksaan kesehatan memungkinkan load balancer, orkestrator seperti Kubernetes, dan sistem pemantauan untuk memverifikasi bahwa aplikasi Anda berjalan dan siap melayani lalu lintas. Pengaturan tipikal mencakup dua endpoint: **liveness** (apakah prosesnya hidup?) dan **readiness** (apakah siap menerima permintaan?).

## Pemeriksaan kesehatan dasar

Endpoint kesehatan sederhana yang mengembalikan 200 OK:

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  r := gin.Default()

  r.GET("/healthz", func(c *gin.Context) {
    c.JSON(http.StatusOK, gin.H{"status": "ok"})
  })

  r.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  r.Run(":8080")
}
```

## Liveness vs readiness

Di Kubernetes dan lingkungan serupa, Anda biasanya memerlukan dua jenis pemeriksaan kesehatan:

- **Liveness probe** — memeriksa apakah proses aplikasi masih hidup. Jika gagal, container akan di-restart.
- **Readiness probe** — memeriksa apakah aplikasi siap menangani lalu lintas. Jika gagal, lalu lintas dihentikan sementara tetapi container tidak di-restart.

```go
package main

import (
  "database/sql"
  "net/http"
  "sync/atomic"

  "github.com/gin-gonic/gin"
  _ "github.com/lib/pq"
)

var isReady atomic.Bool

func main() {
  db, err := sql.Open("postgres", "postgres://user:pass@localhost/dbname?sslmode=disable")
  if err != nil {
    panic(err)
  }
  defer db.Close()

  r := gin.Default()

  // Liveness: is the process alive?
  r.GET("/healthz", func(c *gin.Context) {
    c.JSON(http.StatusOK, gin.H{"status": "alive"})
  })

  // Readiness: can we serve traffic?
  r.GET("/readyz", func(c *gin.Context) {
    if !isReady.Load() {
      c.JSON(http.StatusServiceUnavailable, gin.H{"status": "not ready"})
      return
    }

    // Check database connectivity
    if err := db.Ping(); err != nil {
      c.JSON(http.StatusServiceUnavailable, gin.H{
        "status": "not ready",
        "reason": "database unreachable",
      })
      return
    }

    c.JSON(http.StatusOK, gin.H{"status": "ready"})
  })

  // Mark as ready after initialization is complete
  isReady.Store(true)

  r.Run(":8080")
}
```

## Konfigurasi Kubernetes

Konfigurasikan probe di manifest deployment Kubernetes Anda:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-gin-app
spec:
  template:
    spec:
      containers:
        - name: app
          image: my-gin-app:latest
          ports:
            - containerPort: 8080
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /readyz
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
```

## Memeriksa beberapa dependensi

Untuk aplikasi dengan beberapa dependensi, periksa masing-masing dan laporkan status terperinci:

```go
package main

import (
  "context"
  "database/sql"
  "net/http"
  "time"

  "github.com/gin-gonic/gin"
  "github.com/redis/go-redis/v9"
)

type HealthChecker struct {
  DB    *sql.DB
  Redis *redis.Client
}

func (h *HealthChecker) CheckHealth(c *gin.Context) {
  ctx, cancel := context.WithTimeout(c.Request.Context(), 2*time.Second)
  defer cancel()

  checks := gin.H{}
  healthy := true

  // Check database
  if err := h.DB.PingContext(ctx); err != nil {
    checks["database"] = gin.H{"status": "unhealthy", "error": err.Error()}
    healthy = false
  } else {
    checks["database"] = gin.H{"status": "healthy"}
  }

  // Check Redis
  if err := h.Redis.Ping(ctx).Err(); err != nil {
    checks["redis"] = gin.H{"status": "unhealthy", "error": err.Error()}
    healthy = false
  } else {
    checks["redis"] = gin.H{"status": "healthy"}
  }

  status := http.StatusOK
  if !healthy {
    status = http.StatusServiceUnavailable
  }

  c.JSON(status, gin.H{
    "status": map[bool]string{true: "healthy", false: "unhealthy"}[healthy],
    "checks": checks,
  })
}
```

:::note
Selalu tetapkan batas waktu pada handler pemeriksaan kesehatan. Koneksi database yang menggantung tidak boleh memblokir pemeriksaan kesehatan tanpa batas waktu — kembalikan status tidak sehat sebagai gantinya.
:::

## Pengujian

```sh
# Check liveness
curl -i http://localhost:8080/healthz

# Check readiness
curl -i http://localhost:8080/readyz
```

Output yang diharapkan:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"status":"ready"}
```

## Lihat juga

- [Restart atau stop graceful](/id/docs/server-config/graceful-restart-or-stop/)
- [Deployment](/id/docs/deployment/)
