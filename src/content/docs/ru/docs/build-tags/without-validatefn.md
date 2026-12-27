---
title: "Сборка без правила validateFn"
sidebar:
  order: 3
---

Gin проверяет запросы с помощью [validator](https://github.com/go-playground/validator). Правило `validateFn` вызывает метод по имени, которое известно только во время выполнения, поэтому компоновщик Go вынужден сохранять в бинарном файле все экспортируемые методы, даже те, которые никто не использует.

Если вы не используете это правило, его можно исключить с помощью тега сборки `validator_novalidatefn` (v1.13+) и получить бинарный файл меньшего размера.

## Как собрать без validateFn

Передайте тег `validator_novalidatefn` команде `go build`:

```sh
go build -tags=validator_novalidatefn .
```

Его можно объединить с `nomsgpack`, чтобы ещё больше уменьшить размер:

```sh
go build -tags=validator_novalidatefn,nomsgpack .
```

Согласно документации Gin, первая команда уменьшает небольшое приложение, вызывающее `ShouldBindJSON`, более чем на четверть, а сочетание обоих тегов делает его меньше половины исходного размера. Экономия в вашем приложении зависит от остальных зависимостей.

## Что изменится

Все остальные правила валидации работают как раньше. Затронуто только правило `validateFn`. Следующий код работает в стандартной сборке, но вызывает panic при валидации, если собрать его с `validator_novalidatefn`:

```go
package main

import (
  "errors"
  "net/http"

  "github.com/gin-gonic/gin"
)

type Status string

func (s Status) Validate() error {
  if s != "open" && s != "closed" {
    return errors.New("unknown status")
  }
  return nil
}

type Ticket struct {
  // Calls Status.Validate
  Status Status `json:"status" binding:"validateFn"`
}

func main() {
  router := gin.Default()

  router.POST("/tickets", func(c *gin.Context) {
    var ticket Ticket
    if err := c.ShouldBindJSON(&ticket); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    c.JSON(http.StatusOK, gin.H{"status": ticket.Status})
  })

  router.Run(":8080")
}
```

:::caution
Сборка пройдёт успешно, даже если ваш код использует `validateFn`. Panic возникает только при выполнении правила, и middleware Recovery превращает его в ответ `500`. Перед использованием этого тега найдите `validateFn` в своём коде и зависимостях.
:::

## Проверка результата

```sh
# Standard build
go build -o gin-app .
ls -lh gin-app

# Build without validateFn
go build -tags=validator_novalidatefn -o gin-app-novalidatefn .
ls -lh gin-app-novalidatefn
```

Подробности смотрите в [pull request проекта validator](https://github.com/go-playground/validator/pull/1542).

## Смотрите также

- [Сборка без MsgPack](/ru/docs/build-tags/nomsgpack/)
- [Привязка модели и валидация](/ru/docs/binding/binding-and-validation/)
