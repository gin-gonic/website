---
title: "Пользовательская конфигурация HTTP"
sidebar:
  order: 1
---

По умолчанию `router.Run()` запускает базовый HTTP-сервер. Для продакшена вам может потребоваться настроить таймауты, лимиты заголовков или параметры TLS. Вы можете сделать это, создав собственный `http.Server` и передав маршрутизатор Gin в качестве `Handler`.

## Базовое использование

Передайте маршрутизатор Gin непосредственно в `http.ListenAndServe`:

```go
package main

import (
  "net/http"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  http.ListenAndServe(":8080", router)
}
```

## С пользовательскими настройками сервера

Создайте структуру `http.Server` для настройки таймаутов чтения/записи и других параметров:

```go
package main

import (
  "net/http"
  "time"

  "github.com/gin-gonic/gin"
)

func main() {
  router := gin.Default()

  router.GET("/ping", func(c *gin.Context) {
    c.String(http.StatusOK, "pong")
  })

  s := &http.Server{
    Addr:              ":8080",
    Handler:           router,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      10 * time.Second,
    MaxHeaderBytes:    1 << 20,
  }
  s.ListenAndServe()
}
```

## Тайм-аут чтения заголовков (v1.13+)

Если нужно лишь ограничить время ожидания заголовков запроса, собственный `http.Server` не требуется. Задайте `Engine.ReadHeaderTimeout`: он применяется к серверам, запущенным через `Run`, `RunTLS`, `RunUnix`, `RunFd` и `RunListener`:

```go
router := gin.Default()
router.ReadHeaderTimeout = 5 * time.Second
router.Run(":8080")
```

Значение по умолчанию — 10 секунд, что защищает от атак Slowloris. При нулевом или отрицательном значении также используется значение по умолчанию, поэтому отключить тайм-аут таким способом нельзя. Gin не применяет эту настройку к `http.Server`, созданному вами: задайте его поле `ReadHeaderTimeout`, как в примере выше.

## Тестирование

```sh
curl http://localhost:8080/ping
# Output: pong
```

## Смотрите также

- [Плавный перезапуск или остановка](/ru/docs/server-config/graceful-restart-or-stop/)
- [Запуск нескольких сервисов](/ru/docs/server-config/run-multiple-service/)
