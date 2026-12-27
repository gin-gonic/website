---
title: "Конфигурация сервера"
sidebar:
  order: 0
---

Gin предлагает гибкие возможности конфигурации сервера. Поскольку `gin.Engine` реализует интерфейс `http.Handler`, вы можете использовать его со стандартным `net/http.Server` Go для управления таймаутами, TLS и другими настройками напрямую.

## Использование пользовательского http.Server

По умолчанию `router.Run()` запускает базовый HTTP-сервер. Для продакшна создайте свой собственный `http.Server` для установки таймаутов и других параметров:

```go
func main() {
  router := gin.Default()
  router.GET("/", func(c *gin.Context) {
    c.String(200, "ok")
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

Это даёт вам полный доступ к конфигурации сервера Go, сохраняя при этом все возможности маршрутизации и middleware Gin.

## В этом разделе

- [**Пользовательская конфигурация HTTP**](./custom-http-config/) -- Тонкая настройка базового HTTP-сервера
- [**Пользовательский JSON-кодек**](./custom-json-codec/) -- Использование альтернативных библиотек сериализации JSON
- [**Let's Encrypt**](./support-lets-encrypt/) -- Автоматические TLS-сертификаты с Let's Encrypt
- [**Запуск нескольких сервисов**](./run-multiple-service/) -- Обслуживание нескольких движков Gin на разных портах
- [**Плавная перезагрузка или остановка**](./graceful-restart-or-stop/) -- Завершение работы без разрыва активных соединений
- [**HTTP/2 server push**](./http2-server-push/) -- Проактивная отправка ресурсов клиенту
- [**Работа с cookies**](./cookie/) -- Чтение и запись HTTP-cookies
- [**Доверенные прокси**](./trusted-proxies/) -- Настройка прокси, которым Gin доверяет для определения IP клиента
