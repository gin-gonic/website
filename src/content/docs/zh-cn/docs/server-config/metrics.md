---
title: "指标与监控"
sidebar:
  order: 13
---

暴露应用指标允许你在生产环境中监控请求速率、延迟、错误率和资源使用情况。[Prometheus](https://prometheus.io/) 是与 Go 应用一起使用的最常见监控系统。

## 自定义 Prometheus 指标

使用 [prometheus/client_golang](https://github.com/prometheus/client_golang) 库定义并暴露你自己的指标：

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
路径标签请使用 `c.FullPath()`（例如 `/user/:id`），而不是 `c.Request.URL.Path`（例如 `/user/123`）。这样可以避免产生可能压垮 Prometheus 的高基数标签。
:::

## 需要监控的关键指标

对于生产环境中的 Gin 应用，请跟踪以下指标：

| 指标 | 类型 | 用途 |
|--------|------|---------|
| `http_requests_total` | Counter | 按方法、路径和状态统计的请求总数 |
| `http_request_duration_seconds` | Histogram | 请求延迟分布 |
| `http_requests_in_flight` | Gauge | 当前正在处理的请求数 |
| `http_response_size_bytes` | Histogram | 响应体大小 |

## 在单独的端口上提供指标

在生产环境中，请在单独的端口上提供指标，使其仅供内部访问：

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

这样，你可以公开 8080 端口，同时让 9090 端口仅在基础设施内部可用。

## Prometheus 抓取配置

将你的应用添加到 Prometheus 配置中：

```yaml
# prometheus.yml
scrape_configs:
  - job_name: "gin-app"
    scrape_interval: 15s
    static_configs:
      - targets: ["localhost:9090"]
```

## 测试

```sh
# Generate some traffic
curl http://localhost:8080/ping

# Check metrics
curl http://localhost:9090/metrics
```

你应该会看到类似如下的输出：

```
# HELP http_requests_total Total number of HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET",path="/ping",status="200"} 1

# HELP http_request_duration_seconds HTTP request duration in seconds
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{method="GET",path="/ping",le="0.005"} 1
...
```

## 另请参阅

- [健康检查](/zh-cn/docs/server-config/health-check/)
- [运行多个服务](/zh-cn/docs/server-config/run-multiple-service/)
