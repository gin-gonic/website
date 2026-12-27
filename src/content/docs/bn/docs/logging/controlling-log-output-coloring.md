---
title: "লগ আউটপুটের রং নিয়ন্ত্রণ"
sidebar:
  order: 4
---

ডিফল্টভাবে, শনাক্ত করা TTY-এর ওপর নির্ভর করে কনসোলের লগ আউটপুট রঙিন হয়।

লগ কখনোই রঙিন না করতে:

```go
func main() {
    // Disable log's color
    gin.DisableConsoleColor()
    
    // Creates a gin router with default middleware:
    // logger and recovery (crash-free) middleware
    router := gin.Default()
    
    router.GET("/ping", func(c *gin.Context) {
        c.String(200, "pong")
    })
    
    router.Run(":8080")
}
```

লগ সব সময় রঙিন করতে:

```go
func main() {
    // Force log's color
    gin.ForceConsoleColor()
    
    // Creates a gin router with default middleware:
    // logger and recovery (crash-free) middleware
    router := gin.Default()
    
    router.GET("/ping", func(c *gin.Context) {
        c.String(200, "pong")
    })
    
    router.Run(":8080")
}
```
