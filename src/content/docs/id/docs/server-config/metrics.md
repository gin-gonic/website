---
title: "Metrik dan Pemantauan"
sidebar:
  order: 13
---

Mengekspos metrik aplikasi memungkinkan Anda memantau tingkat permintaan, latensi, tingkat error, dan penggunaan sumber daya di produksi. [Prometheus](https://prometheus.io/) adalah sistem pemantauan paling umum yang digunakan dengan aplikasi Go.

## Metrik Prometheus kustom

Gunakan pustaka [prometheus/client_golang](https://github.com/prometheus/client_golang) untuk mendefinisikan dan mengekspos metrik Anda sendiri:

```go
package main

import (
  "strconv"
  "time"

  "github.com/gin-gonic/gin"
  "github.com/prometheus/client_golang/prometheus"
  "github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
  httpRequestsTotal = prometheus.NewCounterVec(
    prometheus.CounterOpts{
      Name: "http_requests_total",
      Help: "Total number of HTTP requests",
    },
    []string{"method", "path", "status"},
  )

  httpRequestDuration = prometheus.NewHistogramVec(
    prometheus.HistogramOpts{
      Name:    "http_request_duration_seconds",
      Help:    "HTTP request duration in seconds",
      Buckets: prometheus.DefBuckets,
    },
    []string{"method", "path"},
  )
)

func init() {
  prometheus.MustRegister(httpRequestsTotal)
  prometheus.MustRegister(httpRequestDuration)
}

func MetricsMiddleware() gin.HandlerFunc {
  return func(c *gin.Context) {
    start := time.Now()

    c.Next()

    duration := time.Since(start).Seconds()
    status := strconv.Itoa(c.Writer.Status())

    httpRequestsTotal.WithLabelValues(c.Request.Method, c.FullPath(), status).Inc()
    httpRequestDuration.WithLabelValues(c.Request.Method, c.FullPath()).Observe(duration)
  }
}

func main() {
  r := gin.Default()
  r.Use(MetricsMiddleware())

  // Expose metrics endpoint (separate from application routes)
  r.GET("/metrics", gin.WrapH(promhttp.Handler()))

  r.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "pong"})
  })

  r.Run(":8080")
}
```

:::note
Gunakan `c.FullPath()` (mis., `/user/:id`) alih-alih `c.Request.URL.Path` (mis., `/user/123`) untuk label path. Ini mencegah label berkardinalitas tinggi yang dapat membebani Prometheus.
:::

## Metrik utama yang perlu dipantau

Untuk aplikasi Gin di produksi, lacak metrik berikut:

| Metrik | Tipe | Tujuan |
|--------|------|---------|
| `http_requests_total` | Counter | Jumlah total permintaan berdasarkan metode, path, dan status |
| `http_request_duration_seconds` | Histogram | Distribusi latensi permintaan |
| `http_requests_in_flight` | Gauge | Permintaan yang sedang diproses |
| `http_response_size_bytes` | Histogram | Ukuran body respons |

## Menyajikan metrik di port terpisah

Di produksi, sajikan metrik di port terpisah agar tetap internal:

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
  "github.com/prometheus/client_golang/prometheus/promhttp"
)

func main() {
  // Application server
  app := gin.Default()
  app.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "pong"})
  })

  // Metrics server on a separate port
  go func() {
    metrics := http.NewServeMux()
    metrics.Handle("/metrics", promhttp.Handler())
    http.ListenAndServe(":9090", metrics)
  }()

  app.Run(":8080")
}
```

Dengan cara ini, Anda dapat mengekspos port 8080 ke publik sambil menjaga port 9090 tetap internal di infrastruktur Anda.

## Konfigurasi scrape Prometheus

Tambahkan aplikasi Anda ke konfigurasi Prometheus:

```yaml
# prometheus.yml
scrape_configs:
  - job_name: "gin-app"
    scrape_interval: 15s
    static_configs:
      - targets: ["localhost:9090"]
```

## Pengujian

```sh
# Generate some traffic
curl http://localhost:8080/ping

# Check metrics
curl http://localhost:9090/metrics
```

Anda akan melihat output seperti:

```
# HELP http_requests_total Total number of HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET",path="/ping",status="200"} 1

# HELP http_request_duration_seconds HTTP request duration in seconds
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{method="GET",path="/ping",le="0.005"} 1
...
```

## Lihat juga

- [Pemeriksaan Kesehatan](/id/docs/server-config/health-check/)
- [Menjalankan beberapa layanan](/id/docs/server-config/run-multiple-service/)
