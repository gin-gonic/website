---
title: "Анонс Gin 1.13.0: поддержка HTTP QUERY, более безопасные настройки по умолчанию, исправления ошибок и многое другое"
linkTitle: "Анонс релиза Gin 1.13.0"
lastUpdated: 2026-12-26
---

## Gin v1.13.0 уже здесь

Мы рады объявить о выходе Gin v1.13.0. В этом релизе добавлена поддержка нового HTTP-метода `QUERY`, по умолчанию применяется более безопасный тайм-аут сервера и исправлено множество ошибок, включая несколько случаев panic в маршрутизации и привязке данных.

### Перед обновлением

Большинство приложений можно обновить без изменений в коде, но сначала проверьте четыре пункта:

- **Минимум Go 1.26:** теперь Gin требует Go **1.26** или выше.
- **Тайм-аут чтения заголовков по умолчанию:** серверы, запущенные через `Run`, `RunTLS`, `RunUnix`, `RunFd` или `RunListener`, теперь отводят 10 секунд на чтение заголовков запроса. Изменить лимит можно через `Engine.ReadHeaderTimeout`. При нулевом значении используется тайм-аут по умолчанию, поэтому для его отключения используйте собственный `http.Server`.
- **`Any` включает `QUERY`:** `RouterGroup.Any` теперь регистрирует и метод `QUERY`. Если вы уже отдельно регистрируете `QUERY` для того же пути, при запуске произойдёт panic из-за дублирования маршрута.
- **Перехваченные panic в `c.Errors`:** обработчик восстановления по умолчанию теперь добавляет перехваченный panic в `c.Errors`. Middleware, которое логирует `c.Errors` или отправляет их в отчёты, начнёт видеть эти записи.

### Ключевые возможности

- **HTTP-метод QUERY:** Gin теперь поддерживает метод `QUERY`, определённый в RFC 10008. Он позволяет клиентам передавать параметры запроса в теле ([#4806](https://github.com/gin-gonic/gin/pull/4806), [#4830](https://github.com/gin-gonic/gin/pull/4830), [#4878](https://github.com/gin-gonic/gin/pull/4878)). Привязка форм и `PostForm` читают urlencoded-тело `QUERY` так же, как и для `POST` ([#4997](https://github.com/gin-gonic/gin/pull/4997)):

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

- **Схема запроса:** `c.Scheme()` возвращает `http` или `https`, в том числе когда Gin работает за обратным прокси ([#4655](https://github.com/gin-gonic/gin/pull/4655)). Пересылаемые заголовки учитываются, только если запрос пришёл от доверенного прокси или через Unix-сокет ([#5024](https://github.com/gin-gonic/gin/pull/5024)). По умолчанию Gin доверяет всем прокси, поэтому настройте `SetTrustedProxies`, прежде чем полагаться на результат.

- **Рендеринг PDF:** `c.PDF()` записывает данные PDF с правильным типом содержимого ([#4491](https://github.com/gin-gonic/gin/pull/4491)).

### Производительность и улучшения

- **Более лёгкий логгер:** логгер по умолчанию формирует строки без `fmt.Sprintf` ([#4925](https://github.com/gin-gonic/gin/pull/4925)) и записывает их через `io.WriteString` ([#4652](https://github.com/gin-gonic/gin/pull/4652)).
- **Современный Go:** в коде теперь используются возможности языка и стандартной библиотеки Go 1.26 ([#5015](https://github.com/gin-gonic/gin/pull/5015)).

### Исправления ошибок

**Сервер и маршрутизация**

- **Защита от медленной отправки заголовков:** `ReadHeaderTimeout` по умолчанию помогает защититься от атак типа Slowloris ([#4800](https://github.com/gin-gonic/gin/pull/4800), [#4950](https://github.com/gin-gonic/gin/pull/4950)).
- **Panic в маршрутизаторе:** исправлены случаи panic, вызванные переполнением стека skipped-nodes маршрутизатора ([#4819](https://github.com/gin-gonic/gin/pull/4819), [#4852](https://github.com/gin-gonic/gin/pull/4852)).
- **Доверенные прокси:** IPv4-отображённый адрес, например `::ffff:192.0.2.1`, теперь задаёт доверие только к этому хосту ([#5000](https://github.com/gin-gonic/gin/pull/5000)).

**Привязка данных**

- **Структуры, ссылающиеся на себя:** привязка структуры, ссылающейся на саму себя, больше не приводит к переполнению стека ([#4916](https://github.com/gin-gonic/gin/pull/4916)).
- **Значения по умолчанию для коллекций:** значения по умолчанию, разделённые точкой с запятой, теперь работают для указателей на срезы и массивы ([#4837](https://github.com/gin-gonic/gin/pull/4837)).
- **Валидация BSON:** привязка BSON теперь выполняет валидацию по тегам структур ([#4985](https://github.com/gin-gonic/gin/pull/4985)).
- **Отсутствующие значения и тела:** исправлены проблемы с пустыми срезами значений при привязке к map ([#4984](https://github.com/gin-gonic/gin/pull/4984)) и с телом запроса nil в `ShouldBindBodyWith` ([#4841](https://github.com/gin-gonic/gin/pull/4841)).

**Контекст и рендеринг**

- **Более полные копии контекста:** `Copy()` теперь включает `Errors`, `Accepted` и режим SameSite ([#4695](https://github.com/gin-gonic/gin/pull/4695), [#4961](https://github.com/gin-gonic/gin/pull/4961)) и читает `Keys` под блокировкой ([#4854](https://github.com/gin-gonic/gin/pull/4854)).
- **Загрузка файлов на сервер:** `SaveUploadedFile` больше не меняет права существующих каталогов ([#4702](https://github.com/gin-gonic/gin/pull/4702)).
- **Скачивание файлов:** пробелы в именах `FileAttachment` с символами вне ASCII теперь кодируются как `%20` ([#4951](https://github.com/gin-gonic/gin/pull/4951)).
- **Эмодзи в AsciiJSON:** `AsciiJSON` теперь правильно экранирует эмодзи и другие символы выше U+FFFF ([#4693](https://github.com/gin-gonic/gin/pull/4693)).
- **ResponseWriter без поддержки:** `Hijack` и `CloseNotify` больше не вызывают panic, если базовый writer их не поддерживает ([#4645](https://github.com/gin-gonic/gin/pull/4645)).

### Сборка, зависимости и CI

- **Обновления безопасности:** `golang.org/x/crypto` обновлён для устранения известных уязвимостей ([#4832](https://github.com/gin-gonic/gin/pull/4832)), а `golang.org/x/net` — до v0.64.0 ([#4980](https://github.com/gin-gonic/gin/pull/4980)).
- **Другие зависимости:** `quic-go` обновлён до v0.60.0 ([#4713](https://github.com/gin-gonic/gin/pull/4713)), а `validator` — до v10.30.3 ([#4707](https://github.com/gin-gonic/gin/pull/4707)).

Все заметные изменения перечислены в [журнале изменений](https://github.com/gin-gonic/gin/blob/v1.13.0/CHANGELOG.md).

---

Спасибо всем, кто сообщал о проблемах, проверял изменения и вносил код в этот релиз.

Готовы попробовать Gin 1.13.0? Выполните `go get github.com/gin-gonic/gin@v1.13.0` или откройте [релиз на GitHub](https://github.com/gin-gonic/gin/releases/tag/v1.13.0) и сообщите нам, что вы думаете!
