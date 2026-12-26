---
title: "Anuncio de Gin 1.13.0: Soporte para HTTP QUERY, valores predeterminados más seguros, correcciones y más"
linkTitle: "Anuncio de lanzamiento de Gin 1.13.0"
lastUpdated: 2026-12-26
---

## Gin v1.13.0 ha llegado

Nos alegra anunciar el lanzamiento de Gin v1.13.0. Esta versión añade soporte para el nuevo método HTTP `QUERY`, aplica de forma predeterminada un tiempo de espera más seguro en el servidor y corrige una larga lista de errores, incluidos varios panics en el enrutamiento y el binding.

### Antes de actualizar

La mayoría de las aplicaciones pueden actualizarse sin cambios en el código, pero revisa primero estos cuatro puntos:

- **Go 1.26 como mínimo:** Gin ahora requiere Go **1.26** o superior.
- **Tiempo de espera predeterminado para leer encabezados:** Los servidores iniciados con `Run`, `RunTLS`, `RunUnix`, `RunFd` o `RunListener` ahora permiten 10 segundos para leer los encabezados de la solicitud. Usa `Engine.ReadHeaderTimeout` para cambiar el límite. Si lo estableces en cero, se mantiene el valor predeterminado; para desactivarlo, usa tu propio `http.Server`.
- **`Any` incluye `QUERY`:** `RouterGroup.Any` ahora también registra el método `QUERY`. Si ya registras `QUERY` por separado en la misma ruta, Gin provoca un panic al iniciar por la ruta duplicada.
- **Panics recuperados en `c.Errors`:** El manejador de recuperación predeterminado ahora añade el panic recuperado a `c.Errors`. El middleware que registra o informa `c.Errors` empezará a ver estas entradas.

### Características principales

- **Método HTTP QUERY:** Gin ahora admite el método `QUERY` definido en RFC 10008, que permite a los clientes enviar parámetros de consulta en el cuerpo de la solicitud ([#4806](https://github.com/gin-gonic/gin/pull/4806), [#4830](https://github.com/gin-gonic/gin/pull/4830), [#4878](https://github.com/gin-gonic/gin/pull/4878)). El binding de formularios y `PostForm` leen los cuerpos urlencoded de `QUERY` igual que los de `POST` ([#4997](https://github.com/gin-gonic/gin/pull/4997)):

  ```go
  router.QUERY("/search", func(c *gin.Context) {
    var filter struct {
      Term string `form:"term" binding:"required"`
    }
    if err := c.ShouldBind(&filter); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    c.JSON(http.StatusOK, gin.H{"term": filter.Term})
  })
  ```

- **Esquema de la solicitud:** `c.Scheme()` devuelve `http` o `https`, incluso cuando Gin se ejecuta detrás de un proxy inverso ([#4655](https://github.com/gin-gonic/gin/pull/4655)). Los encabezados reenviados solo se usan cuando la solicitud proviene de un proxy de confianza o de un socket Unix ([#5024](https://github.com/gin-gonic/gin/pull/5024)). Gin confía en todos los proxies de forma predeterminada, así que configura `SetTrustedProxies` antes de confiar en el resultado.

- **Renderizado de PDF:** `c.PDF()` escribe datos PDF con el tipo de contenido correcto ([#4491](https://github.com/gin-gonic/gin/pull/4491)).

### Rendimiento y mejoras

- **Logger más ligero:** El logger predeterminado construye cada línea sin `fmt.Sprintf` ([#4925](https://github.com/gin-gonic/gin/pull/4925)) y la escribe con `io.WriteString` ([#4652](https://github.com/gin-gonic/gin/pull/4652)).
- **Go moderno:** El código ahora usa características del lenguaje y de la biblioteca estándar de Go 1.26 ([#5015](https://github.com/gin-gonic/gin/pull/5015)).

### Correcciones de errores

**Servidor y enrutamiento**

- **Protección contra encabezados lentos:** El `ReadHeaderTimeout` predeterminado ayuda a proteger contra ataques de tipo Slowloris ([#4800](https://github.com/gin-gonic/gin/pull/4800), [#4950](https://github.com/gin-gonic/gin/pull/4950)).
- **Panics del enrutador:** Se corrigieron panics causados por un desbordamiento de la pila skipped-nodes del enrutador ([#4819](https://github.com/gin-gonic/gin/pull/4819), [#4852](https://github.com/gin-gonic/gin/pull/4852)).
- **Proxies de confianza:** Una dirección IPv4 mapeada como `::ffff:192.0.2.1` ahora confía solo en ese host ([#5000](https://github.com/gin-gonic/gin/pull/5000)).

**Binding**

- **Structs autorreferenciados:** El binding de un struct que se referencia a sí mismo ya no desborda la pila ([#4916](https://github.com/gin-gonic/gin/pull/4916)).
- **Valores predeterminados de colecciones:** Los valores predeterminados separados por punto y coma ahora funcionan en punteros a slices y arrays ([#4837](https://github.com/gin-gonic/gin/pull/4837)).
- **Validación de BSON:** El binding de BSON ahora ejecuta la validación de etiquetas de struct ([#4985](https://github.com/gin-gonic/gin/pull/4985)).
- **Valores y cuerpos ausentes:** Se corrigieron problemas con slices de valores vacíos en el binding de mapas ([#4984](https://github.com/gin-gonic/gin/pull/4984)) y con cuerpos de solicitud nil en `ShouldBindBodyWith` ([#4841](https://github.com/gin-gonic/gin/pull/4841)).

**Context y renderizado**

- **Copias de Context más completas:** `Copy()` ahora incluye `Errors`, `Accepted` y el modo SameSite ([#4695](https://github.com/gin-gonic/gin/pull/4695), [#4961](https://github.com/gin-gonic/gin/pull/4961)), y lee `Keys` bajo el bloqueo ([#4854](https://github.com/gin-gonic/gin/pull/4854)).
- **Subida de archivos:** `SaveUploadedFile` ya no cambia los permisos de directorios existentes ([#4702](https://github.com/gin-gonic/gin/pull/4702)).
- **Descarga de archivos:** Los espacios en nombres no ASCII de `FileAttachment` ahora se codifican como `%20` ([#4951](https://github.com/gin-gonic/gin/pull/4951)).
- **Emojis en AsciiJSON:** `AsciiJSON` ahora escapa correctamente los emojis y otros caracteres por encima de U+FFFF ([#4693](https://github.com/gin-gonic/gin/pull/4693)).
- **ResponseWriter sin soporte:** `Hijack` y `CloseNotify` ya no provocan un panic cuando el writer subyacente no los admite ([#4645](https://github.com/gin-gonic/gin/pull/4645)).

### Actualizaciones de compilación, dependencias y CI

- **Actualizaciones de seguridad:** Se actualizó `golang.org/x/crypto` para corregir vulnerabilidades conocidas ([#4832](https://github.com/gin-gonic/gin/pull/4832)) y `golang.org/x/net` a v0.64.0 ([#4980](https://github.com/gin-gonic/gin/pull/4980)).
- **Otras dependencias:** Se actualizó `quic-go` a v0.60.0 ([#4713](https://github.com/gin-gonic/gin/pull/4713)) y `validator` a v10.30.3 ([#4707](https://github.com/gin-gonic/gin/pull/4707)).

Para ver todos los cambios destacados, consulta el [registro de cambios](https://github.com/gin-gonic/gin/blob/v1.13.0/CHANGELOG.md).

---

Gracias a todas las personas que informaron problemas, revisaron cambios y aportaron código a esta versión.

¿Listo para probar Gin 1.13.0? Ejecuta `go get github.com/gin-gonic/gin@v1.13.0` o consulta el [lanzamiento en GitHub](https://github.com/gin-gonic/gin/releases/tag/v1.13.0) y cuéntanos qué te parece.
