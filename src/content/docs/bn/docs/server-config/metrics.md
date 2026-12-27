---
title: "মেট্রিক্স ও মনিটরিং"
sidebar:
  order: 13
---

অ্যাপ্লিকেশনের মেট্রিক্স প্রকাশ করলে প্রোডাকশনে রিকোয়েস্টের হার, লেটেন্সি, এররের হার ও রিসোর্সের ব্যবহার পর্যবেক্ষণ করা যায়। Go অ্যাপ্লিকেশনের সঙ্গে সবচেয়ে বেশি ব্যবহৃত মনিটরিং সিস্টেম হলো [Prometheus](https://prometheus.io/)।

## কাস্টম Prometheus মেট্রিক্স

নিজের মেট্রিক্স ডিফাইন ও প্রকাশ করতে [prometheus/client_golang](https://github.com/prometheus/client_golang) লাইব্রেরি ব্যবহার করুন:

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
পাথ লেবেলের জন্য `c.Request.URL.Path` (যেমন `/user/123`)-এর বদলে `c.FullPath()` (যেমন `/user/:id`) ব্যবহার করুন। এতে লেবেলের ভিন্ন ভিন্ন মানের সংখ্যা অতিরিক্ত বেড়ে Prometheus-এর ওপর চাপ ফেলে না।
:::

## যেসব মূল মেট্রিক্স পর্যবেক্ষণ করবেন

প্রোডাকশনের Gin অ্যাপ্লিকেশনে এই মেট্রিক্সগুলো ট্র্যাক করুন:

| মেট্রিক | ধরন | উদ্দেশ্য |
|--------|------|---------|
| `http_requests_total` | Counter | মেথড, পাথ ও স্ট্যাটাস অনুযায়ী মোট রিকোয়েস্টের সংখ্যা |
| `http_request_duration_seconds` | Histogram | রিকোয়েস্টের লেটেন্সির বিন্যাস |
| `http_requests_in_flight` | Gauge | এই মুহূর্তে প্রসেস হচ্ছে এমন রিকোয়েস্ট |
| `http_response_size_bytes` | Histogram | রেসপন্স বডির আকার |

## আলাদা পোর্টে মেট্রিক্স সার্ভ করা

প্রোডাকশনে মেট্রিক্স যেন অভ্যন্তরীণ থাকে, সেজন্য আলাদা পোর্টে সার্ভ করুন:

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

এভাবে 8080 পোর্ট সবার জন্য উন্মুক্ত রেখে 9090 পোর্ট শুধু আপনার অবকাঠামোর ভেতরে সীমিত রাখতে পারেন।

## Prometheus স্ক্র্যাপ কনফিগারেশন

Prometheus কনফিগারেশনে আপনার অ্যাপ্লিকেশন যোগ করুন:

```yaml
# prometheus.yml
scrape_configs:
  - job_name: "gin-app"
    scrape_interval: 15s
    static_configs:
      - targets: ["localhost:9090"]
```

## টেস্টিং

```sh
# Generate some traffic
curl http://localhost:8080/ping

# Check metrics
curl http://localhost:9090/metrics
```

এরকম আউটপুট দেখতে পাবেন:

```
# HELP http_requests_total Total number of HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET",path="/ping",status="200"} 1

# HELP http_request_duration_seconds HTTP request duration in seconds
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{method="GET",path="/ping",le="0.005"} 1
...
```

## আরও দেখুন

- [হেলথ চেক](/bn/docs/server-config/health-check/)
- [একাধিক সার্ভিস চালানো](/bn/docs/server-config/run-multiple-service/)
