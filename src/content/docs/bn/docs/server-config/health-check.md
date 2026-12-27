---
title: "হেলথ চেক"
sidebar:
  order: 12
---

হেলথ চেক এন্ডপয়েন্টের মাধ্যমে লোড ব্যালেন্সার, Kubernetes-এর মতো অর্কেস্ট্রেটর এবং মনিটরিং সিস্টেম যাচাই করতে পারে যে আপনার অ্যাপ্লিকেশন চলছে এবং ট্রাফিক নিতে প্রস্তুত। সাধারণত দুটি এন্ডপয়েন্ট থাকে: **liveness** (প্রসেসটি কি সচল?) এবং **readiness** (এটি কি রিকোয়েস্ট নিতে প্রস্তুত?)।

## সাধারণ হেলথ চেক

200 OK ফেরত দেয় এমন একটি সহজ হেলথ এন্ডপয়েন্ট:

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

## Liveness বনাম readiness

Kubernetes ও এ ধরনের পরিবেশে সাধারণত দুই ধরনের হেলথ চেক দরকার হয়:

- **Liveness প্রোব** — অ্যাপ্লিকেশনের প্রসেস সচল কি না তা পরীক্ষা করে। ব্যর্থ হলে কনটেইনারটি রিস্টার্ট করা হয়।
- **Readiness প্রোব** — অ্যাপ্লিকেশনটি ট্রাফিক সামলাতে প্রস্তুত কি না তা পরীক্ষা করে। ব্যর্থ হলে ট্রাফিক সাময়িকভাবে বন্ধ রাখা হয়, তবে কনটেইনার রিস্টার্ট করা হয় না।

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

## Kubernetes কনফিগারেশন

আপনার Kubernetes ডিপ্লয়মেন্ট ম্যানিফেস্টে প্রোবগুলো কনফিগার করুন:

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

## একাধিক ডিপেন্ডেন্সি পরীক্ষা করা

একাধিক ডিপেন্ডেন্সি আছে এমন অ্যাপ্লিকেশনে প্রতিটি আলাদাভাবে পরীক্ষা করুন এবং বিস্তারিত অবস্থা জানান:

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
হেলথ চেক হ্যান্ডলারে সব সময় টাইমআউট সেট করুন। আটকে থাকা ডেটাবেস সংযোগের কারণে হেলথ চেক যেন অনির্দিষ্টকাল আটকে না থাকে — এর বদলে unhealthy ফেরত দিন।
:::

## টেস্টিং

```sh
# Check liveness
curl -i http://localhost:8080/healthz

# Check readiness
curl -i http://localhost:8080/readyz
```

প্রত্যাশিত আউটপুট:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"status":"ready"}
```

## আরও দেখুন

- [গ্রেসফুল রিস্টার্ট বা স্টপ](/bn/docs/server-config/graceful-restart-or-stop/)
- [ডিপ্লয়মেন্ট](/bn/docs/deployment/)
