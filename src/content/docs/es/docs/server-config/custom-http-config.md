---
title: "Configuración HTTP personalizada"
sidebar:
  order: 1
---

Por defecto, `router.Run()` inicia un servidor HTTP básico. Para uso en producción, puede que necesites personalizar los tiempos de espera, límites de encabezados o configuración TLS. Puedes hacerlo creando tu propio `http.Server` y pasando el router de Gin como el `Handler`.

## Uso básico

Pasa el router de Gin directamente a `http.ListenAndServe`:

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

## Con configuración de servidor personalizada

Crea un struct `http.Server` para configurar los tiempos de espera de lectura/escritura y otras opciones:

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

## Tiempo límite de lectura de cabeceras (v1.13+)

Si solo necesitas limitar cuánto espera el servidor las cabeceras de la solicitud, no necesitas tu propio `http.Server`. Configura `Engine.ReadHeaderTimeout`, que se aplica a los servidores iniciados con `Run`, `RunTLS`, `RunUnix`, `RunFd` y `RunListener`:

```go
router := gin.Default()
router.ReadHeaderTimeout = 5 * time.Second
router.Run(":8080")
```

El valor predeterminado es de 10 segundos, lo que protege contra ataques Slowloris. Cero o un valor negativo también usan el valor predeterminado, por lo que no puedes desactivar el límite de esta forma. Gin no aplica esta configuración a un `http.Server` creado por ti: establece su campo `ReadHeaderTimeout`, como en el ejemplo anterior.

## Pruébalo

```sh
curl http://localhost:8080/ping
# Output: pong
```

## Ver también

- [Reinicio o parada elegante](/es/docs/server-config/graceful-restart-or-stop/)
- [Ejecutar múltiples servicios](/es/docs/server-config/run-multiple-service/)
