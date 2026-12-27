---
title: "Anunciando Gin 1.13.0: Suporte a HTTP QUERY, Padrões Mais Seguros, Correções de Bugs e Mais"
linkTitle: "Anúncio do Lançamento do Gin 1.13.0"
lastUpdated: 2026-12-26
---

## Gin v1.13.0 Chegou

Temos o prazer de anunciar o lançamento do Gin v1.13.0. Esta versão adiciona suporte ao novo método HTTP `QUERY`, aplica por padrão um timeout de servidor mais seguro e corrige uma longa lista de bugs, incluindo vários panics no roteamento e no binding.

### Antes de Atualizar

A maioria das aplicações pode ser atualizada sem mudanças no código, mas verifique primeiro estes quatro pontos:

- **Go 1.26 no Mínimo:** O Gin agora requer Go **1.26** ou superior.
- **Timeout Padrão de Leitura de Cabeçalhos:** Servidores iniciados com `Run`, `RunTLS`, `RunUnix`, `RunFd` ou `RunListener` agora permitem 10 segundos para ler os cabeçalhos da requisição. Use `Engine.ReadHeaderTimeout` para alterar o limite. Definir o valor como zero mantém o padrão; para desativá-lo, use seu próprio `http.Server`.
- **`Any` Inclui `QUERY`:** `RouterGroup.Any` agora também registra o método `QUERY`. Se você já registra `QUERY` separadamente no mesmo caminho, o Gin gera um panic na inicialização por causa da rota duplicada.
- **Panics Recuperados em `c.Errors`:** O handler de recuperação padrão agora adiciona o panic recuperado a `c.Errors`. Middlewares que registram ou reportam `c.Errors` começarão a ver essas entradas.

### Recursos Principais

- **Método HTTP QUERY:** O Gin agora suporta o método `QUERY` definido na RFC 10008, que permite aos clientes enviar parâmetros de consulta no corpo da requisição ([#4806](https://github.com/gin-gonic/gin/pull/4806), [#4830](https://github.com/gin-gonic/gin/pull/4830), [#4878](https://github.com/gin-gonic/gin/pull/4878)). O binding de formulários e `PostForm` leem corpos urlencoded de `QUERY` da mesma forma que os de `POST` ([#4997](https://github.com/gin-gonic/gin/pull/4997)):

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

- **Esquema da Requisição:** `c.Scheme()` retorna `http` ou `https`, inclusive quando o Gin é executado atrás de um proxy reverso ([#4655](https://github.com/gin-gonic/gin/pull/4655)). Os cabeçalhos encaminhados só são usados quando a requisição vem de um proxy confiável ou de um socket Unix ([#5024](https://github.com/gin-gonic/gin/pull/5024)). O Gin confia em todos os proxies por padrão, portanto configure `SetTrustedProxies` antes de depender do resultado.

- **Renderização de PDF:** `c.PDF()` escreve dados PDF com o tipo de conteúdo correto ([#4491](https://github.com/gin-gonic/gin/pull/4491)).

### Desempenho e Melhorias

- **Logger Mais Leve:** O logger padrão monta cada linha sem `fmt.Sprintf` ([#4925](https://github.com/gin-gonic/gin/pull/4925)) e a escreve com `io.WriteString` ([#4652](https://github.com/gin-gonic/gin/pull/4652)).
- **Go Moderno:** O código agora usa recursos da linguagem e da biblioteca padrão do Go 1.26 ([#5015](https://github.com/gin-gonic/gin/pull/5015)).

### Correções de Bugs

**Servidor e roteamento**

- **Proteção Contra Cabeçalhos Lentos:** O `ReadHeaderTimeout` padrão ajuda a proteger contra ataques do tipo Slowloris ([#4800](https://github.com/gin-gonic/gin/pull/4800), [#4950](https://github.com/gin-gonic/gin/pull/4950)).
- **Panics no Roteador:** Corrigidos panics causados por um estouro da pilha skipped-nodes do roteador ([#4819](https://github.com/gin-gonic/gin/pull/4819), [#4852](https://github.com/gin-gonic/gin/pull/4852)).
- **Proxies Confiáveis:** Um endereço IPv4 mapeado, como `::ffff:192.0.2.1`, agora confia apenas naquele host ([#5000](https://github.com/gin-gonic/gin/pull/5000)).

**Binding**

- **Structs Autorreferenciadas:** O binding de uma struct que referencia a si mesma não causa mais estouro de pilha ([#4916](https://github.com/gin-gonic/gin/pull/4916)).
- **Valores Padrão de Coleções:** Valores padrão separados por ponto e vírgula agora funcionam em ponteiros para slices e arrays ([#4837](https://github.com/gin-gonic/gin/pull/4837)).
- **Validação de BSON:** O binding de BSON agora executa a validação de tags de struct ([#4985](https://github.com/gin-gonic/gin/pull/4985)).
- **Valores e Corpos Ausentes:** Corrigidos problemas com slices de valores vazios no binding de mapas ([#4984](https://github.com/gin-gonic/gin/pull/4984)) e com corpos de requisição nil em `ShouldBindBodyWith` ([#4841](https://github.com/gin-gonic/gin/pull/4841)).

**Context e renderização**

- **Cópias de Context Mais Completas:** `Copy()` agora inclui `Errors`, `Accepted` e o modo SameSite ([#4695](https://github.com/gin-gonic/gin/pull/4695), [#4961](https://github.com/gin-gonic/gin/pull/4961)), e lê `Keys` sob o lock ([#4854](https://github.com/gin-gonic/gin/pull/4854)).
- **Upload de Arquivos:** `SaveUploadedFile` não altera mais as permissões de diretórios existentes ([#4702](https://github.com/gin-gonic/gin/pull/4702)).
- **Download de Arquivos:** Espaços em nomes não ASCII de `FileAttachment` agora são codificados como `%20` ([#4951](https://github.com/gin-gonic/gin/pull/4951)).
- **Emojis em AsciiJSON:** `AsciiJSON` agora escapa corretamente emojis e outros caracteres acima de U+FFFF ([#4693](https://github.com/gin-gonic/gin/pull/4693)).
- **ResponseWriter Sem Suporte:** `Hijack` e `CloseNotify` não geram mais panic quando o writer subjacente não oferece suporte a eles ([#4645](https://github.com/gin-gonic/gin/pull/4645)).

### Atualizações de Build, Dependências e CI

- **Atualizações de Segurança:** `golang.org/x/crypto` foi atualizado para corrigir vulnerabilidades conhecidas ([#4832](https://github.com/gin-gonic/gin/pull/4832)) e `golang.org/x/net` foi atualizado para v0.64.0 ([#4980](https://github.com/gin-gonic/gin/pull/4980)).
- **Outras Dependências:** `quic-go` foi atualizado para v0.60.0 ([#4713](https://github.com/gin-gonic/gin/pull/4713)) e `validator` para v10.30.3 ([#4707](https://github.com/gin-gonic/gin/pull/4707)).

Para ver todas as mudanças relevantes, consulte o [changelog](https://github.com/gin-gonic/gin/blob/v1.13.0/CHANGELOG.md).

---

Obrigado a todas as pessoas que relataram problemas, revisaram mudanças e contribuíram com código para esta versão.

Pronto para experimentar o Gin 1.13.0? Execute `go get github.com/gin-gonic/gin@v1.13.0` ou veja o [lançamento no GitHub](https://github.com/gin-gonic/gin/releases/tag/v1.13.0) e diga-nos o que você acha!
