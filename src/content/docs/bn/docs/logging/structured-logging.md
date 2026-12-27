---
title: "স্ট্রাকচার্ড লগিং"
sidebar:
  order: 7
---

স্ট্রাকচার্ড লগিং সাধারণ টেক্সটের বদলে মেশিনে পাঠযোগ্য লগ আউটপুট (সাধারণত JSON) তৈরি করে। এতে ELK Stack, Datadog বা Grafana Loki-এর মতো লগ অ্যাগ্রিগেশন সিস্টেমে লগ খোঁজা, ফিল্টার করা ও বিশ্লেষণ করা সহজ হয়।

## স্ট্রাকচার্ড লগিং কেন?

Gin-এর ডিফল্ট লগার মানুষের পড়ার উপযোগী টেক্সট আউটপুট দেয়। ডেভেলপমেন্টের জন্য এটি চমৎকার, কিন্তু বড় পরিসরে পার্স করা কঠিন। স্ট্রাকচার্ড লগিং আপনাকে দেয়:

- **কোয়েরিযোগ্য ফিল্ড** — স্ট্যাটাস কোড, ল্যাটেন্সি বা ইউজার ID দিয়ে লগ ফিল্টার করুন
- **সামঞ্জস্যপূর্ণ ফরম্যাট** — প্রতিটি লগ এন্ট্রির গঠন একই রকম
- **পারস্পরিক সংযোগ** — রিকোয়েস্ট ID ব্যবহার করে একাধিক সার্ভিসজুড়ে একটি রিকোয়েস্ট অনুসরণ করুন

## slog ব্যবহার (Go 1.21+)

Go-এর স্ট্যান্ডার্ড লাইব্রেরিতে স্ট্রাকচার্ড লগিংয়ের জন্য `log/slog` রয়েছে। Gin-এর সঙ্গে এটি এভাবে ব্যবহার করবেন:

```go
package main

import (
  "log/slog"
  "os"
  "time"

  "github.com/gin-gonic/gin"
)

func SlogMiddleware(logger *slog.Logger) gin.HandlerFunc {
  return func(c *gin.Context) {
    start := time.Now()
    path := c.Request.URL.Path
    query := c.Request.URL.RawQuery

    c.Next()

    logger.Info("request",
      slog.String("method", c.Request.Method),
      slog.String("path", path),
      slog.String("query", query),
      slog.Int("status", c.Writer.Status()),
      slog.Duration("latency", time.Since(start)),
      slog.String("client_ip", c.ClientIP()),
      slog.Int("body_size", c.Writer.Size()),
    )

    if len(c.Errors) > 0 {
      for _, err := range c.Errors {
        logger.Error("request error", slog.String("error", err.Error()))
      }
    }
  }
}

func main() {
  logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))

  r := gin.New()
  r.Use(SlogMiddleware(logger))
  r.Use(gin.Recovery())

  r.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "pong"})
  })

  r.Run(":8080")
}
```

এতে এ ধরনের লগ এন্ট্রি তৈরি হয়:

```json
{"time":"2024-01-15T10:30:00Z","level":"INFO","msg":"request","method":"GET","path":"/ping","query":"","status":200,"latency":"125µs","client_ip":"127.0.0.1","body_size":18}
```

## রিকোয়েস্ট ID / কোরিলেশন ID

প্রতিটি লগ এন্ট্রিতে একটি অনন্য রিকোয়েস্ট ID যোগ করলে একাধিক সার্ভিসজুড়ে রিকোয়েস্ট অনুসরণ করা সহজ হয়:

```go
package main

import (
  "log/slog"
  "os"
  "time"

  "github.com/gin-gonic/gin"
  "github.com/google/uuid"
)

func RequestIDMiddleware() gin.HandlerFunc {
  return func(c *gin.Context) {
    requestID := c.GetHeader("X-Request-ID")
    if requestID == "" {
      requestID = uuid.New().String()
    }
    c.Set("request_id", requestID)
    c.Header("X-Request-ID", requestID)
    c.Next()
  }
}

func SlogMiddleware(logger *slog.Logger) gin.HandlerFunc {
  return func(c *gin.Context) {
    start := time.Now()

    c.Next()

    requestID, _ := c.Get("request_id")
    logger.Info("request",
      slog.String("request_id", requestID.(string)),
      slog.String("method", c.Request.Method),
      slog.String("path", c.Request.URL.Path),
      slog.Int("status", c.Writer.Status()),
      slog.Duration("latency", time.Since(start)),
    )
  }
}

func main() {
  logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))

  r := gin.New()
  r.Use(RequestIDMiddleware())
  r.Use(SlogMiddleware(logger))
  r.Use(gin.Recovery())

  r.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "pong"})
  })

  r.Run(":8080")
}
```

## zerolog ব্যবহার

[zerolog](https://github.com/rs/zerolog) একটি জনপ্রিয় জিরো-অ্যালোকেশন JSON লগার:

```go
package main

import (
  "os"
  "time"

  "github.com/gin-gonic/gin"
  "github.com/rs/zerolog"
  "github.com/rs/zerolog/log"
)

func ZerologMiddleware() gin.HandlerFunc {
  return func(c *gin.Context) {
    start := time.Now()

    c.Next()

    log.Info().
      Str("method", c.Request.Method).
      Str("path", c.Request.URL.Path).
      Int("status", c.Writer.Status()).
      Dur("latency", time.Since(start)).
      Str("client_ip", c.ClientIP()).
      Msg("request")
  }
}

func main() {
  zerolog.TimeFieldFormat = zerolog.TimeFormatUnix

  // Pretty logging for development
  if gin.Mode() == gin.DebugMode {
    log.Logger = log.Output(zerolog.ConsoleWriter{Out: os.Stderr})
  }

  r := gin.New()
  r.Use(ZerologMiddleware())
  r.Use(gin.Recovery())

  r.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "pong"})
  })

  r.Run(":8080")
}
```

## সর্বোত্তম চর্চা

- **প্রোডাকশনে JSON ফরম্যাট ব্যবহার করুন** — ডেভেলপমেন্টে মানুষের পড়ার উপযোগী ফরম্যাট, প্রোডাকশনে লগ অ্যাগ্রিগেশনের জন্য JSON
- **রিকোয়েস্ট ID যুক্ত করুন** — ডিস্ট্রিবিউটেড ট্রেসিংয়ের জন্য এক সার্ভিস থেকে অন্য সার্ভিসে `X-Request-ID` হেডার এগিয়ে দিন
- **উপযুক্ত লেভেলে লগ করুন** — সাধারণ রিকোয়েস্টের জন্য `Info`, 4xx-এর জন্য `Warn`, 5xx-এর জন্য `Error` ব্যবহার করুন
- **সংবেদনশীল ডেটা লগ করবেন না** — লগ আউটপুট থেকে পাসওয়ার্ড, টোকেন ও ব্যক্তিগত শনাক্তকরণযোগ্য তথ্য (PII) বাদ দিন
- **`GIN_MODE=release` সেট করুন** — এটি প্রোডাকশনে Gin-এর ডিফল্ট ডিবাগ লগিং বন্ধ করে

## আরও দেখুন

- [কীভাবে লগ ফাইল লিখবেন](/bn/docs/logging/write-log/)
- [কোয়েরি স্ট্রিং লগ করা এড়ানো](/bn/docs/logging/avoid-logging-query-strings/)
- [কাস্টম লগ ফরম্যাট](/bn/docs/logging/custom-log-format/)
