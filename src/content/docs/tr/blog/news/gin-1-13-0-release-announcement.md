---
title: "Gin 1.13.0 Duyurusu: HTTP QUERY Desteği, Daha Güvenli Varsayılanlar, Hata Düzeltmeleri ve Daha Fazlası"
linkTitle: "Gin 1.13.0 Sürüm Duyurusu"
lastUpdated: 2026-12-26
---

## Gin v1.13.0 Yayınlandı

Gin v1.13.0 sürümünü duyurmaktan mutluluk duyuyoruz. Bu sürüm yeni HTTP `QUERY` metodunu destekliyor, varsayılan olarak daha güvenli bir sunucu zaman aşımı uyguluyor ve yönlendirme ile bağlamadaki çeşitli panic'ler dahil birçok hatayı düzeltiyor.

### ⚠️ Yükseltmeden Önce

Çoğu uygulama kod değişikliği olmadan yükseltilebilir, ancak önce şu dört noktayı kontrol edin:

- **En Az Go 1.26:** Gin artık Go **1.26** veya üstünü gerektiriyor.
- **Varsayılan Başlık Okuma Zaman Aşımı:** `Run`, `RunTLS`, `RunUnix`, `RunFd` veya `RunListener` ile başlatılan sunucular artık istek başlıklarını okumak için 10 saniye tanıyor. Sınırı değiştirmek için `Engine.ReadHeaderTimeout` değerini ayarlayın. Sıfır değeri varsayılanı korur; devre dışı bırakmanız gerekiyorsa kendi `http.Server` örneğinizi kullanın.
- **`Any` Artık `QUERY` İçeriyor:** `RouterGroup.Any` artık `QUERY` metodunu da kaydediyor. Aynı yol için `QUERY` metodunu zaten ayrıca kaydediyorsanız, Gin yinelenen rota nedeniyle başlangıçta panic oluşturur.
- **`c.Errors` İçinde Kurtarılan Panic'ler:** Varsayılan kurtarma işleyicisi artık kurtarılan panic'i `c.Errors` listesine ekliyor. `c.Errors` içeriğini günlüğe yazan veya raporlayan middleware bu girdileri görmeye başlayacak.

### 🌟 Temel Özellikler

- **HTTP QUERY Metodu:** Gin artık RFC 10008'de tanımlanan `QUERY` metodunu destekliyor. Bu metot, istemcilerin sorgu parametrelerini istek gövdesinde göndermesini sağlar ([#4806](https://github.com/gin-gonic/gin/pull/4806), [#4830](https://github.com/gin-gonic/gin/pull/4830), [#4878](https://github.com/gin-gonic/gin/pull/4878)). Form bağlama ve `PostForm`, `QUERY` isteklerinin urlencoded gövdelerini `POST` ile aynı şekilde okur ([#4997](https://github.com/gin-gonic/gin/pull/4997)):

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

- **İstek Şeması:** `c.Scheme()`, Gin bir ters proxy arkasında çalışırken de `http` veya `https` döndürür ([#4655](https://github.com/gin-gonic/gin/pull/4655)). İletilen başlıklar yalnızca istek güvenilir bir proxy'den veya Unix soketinden geldiğinde kullanılır ([#5024](https://github.com/gin-gonic/gin/pull/5024)). Gin varsayılan olarak tüm proxy'lere güvenir; bu nedenle sonuca güvenmeden önce `SetTrustedProxies` ayarını yapın.

- **PDF Render:** `c.PDF()`, PDF verisini doğru içerik türüyle yazar ([#4491](https://github.com/gin-gonic/gin/pull/4491)).

### 🚀 Performans ve İyileştirmeler

- **Daha Hafif Logger:** Varsayılan logger her satırı `fmt.Sprintf` kullanmadan oluşturur ([#4925](https://github.com/gin-gonic/gin/pull/4925)) ve `io.WriteString` ile yazar ([#4652](https://github.com/gin-gonic/gin/pull/4652)).
- **Modern Go:** Kod tabanı artık Go 1.26 dil ve kütüphane özelliklerini kullanıyor ([#5015](https://github.com/gin-gonic/gin/pull/5015)).

### 🐛 Hata Düzeltmeleri

**Sunucu ve yönlendirme**

- **Yavaş Başlıklara Karşı Koruma:** Varsayılan `ReadHeaderTimeout`, Slowloris tarzı saldırılara karşı korunmaya yardımcı olur ([#4800](https://github.com/gin-gonic/gin/pull/4800), [#4950](https://github.com/gin-gonic/gin/pull/4950)).
- **Yönlendirici Panic'leri:** Yönlendiricinin skipped-nodes yığınının taşmasından kaynaklanan panic'ler düzeltildi ([#4819](https://github.com/gin-gonic/gin/pull/4819), [#4852](https://github.com/gin-gonic/gin/pull/4852)).
- **Güvenilir Proxy'ler:** `::ffff:192.0.2.1` gibi IPv4 eşlemeli bir adres artık yalnızca o ana makineye güvenir ([#5000](https://github.com/gin-gonic/gin/pull/5000)).

**Bağlama**

- **Kendine Referans Veren Struct'lar:** Kendine referans veren bir struct'ı bağlamak artık yığın taşmasına yol açmıyor ([#4916](https://github.com/gin-gonic/gin/pull/4916)).
- **Koleksiyon Varsayılanları:** Noktalı virgülle ayrılmış varsayılan değerler artık slice ve dizi işaretçilerinde çalışıyor ([#4837](https://github.com/gin-gonic/gin/pull/4837)).
- **BSON Doğrulaması:** BSON bağlama artık struct etiketi doğrulamasını çalıştırıyor ([#4985](https://github.com/gin-gonic/gin/pull/4985)).
- **Eksik Değerler ve Gövdeler:** Map bağlamadaki boş değer slice'ları ([#4984](https://github.com/gin-gonic/gin/pull/4984)) ve `ShouldBindBodyWith` içindeki nil istek gövdeleriyle ([#4841](https://github.com/gin-gonic/gin/pull/4841)) ilgili sorunlar düzeltildi.

**Context ve render**

- **Daha Eksiksiz Context Kopyaları:** `Copy()` artık `Errors`, `Accepted` ve SameSite modunu içeriyor ([#4695](https://github.com/gin-gonic/gin/pull/4695), [#4961](https://github.com/gin-gonic/gin/pull/4961)) ve `Keys` alanını kilit altında okuyor ([#4854](https://github.com/gin-gonic/gin/pull/4854)).
- **Dosya Yükleme:** `SaveUploadedFile` artık mevcut dizinlerin izinlerini değiştirmiyor ([#4702](https://github.com/gin-gonic/gin/pull/4702)).
- **Dosya İndirme:** ASCII dışı `FileAttachment` adlarındaki boşluklar artık `%20` olarak kodlanıyor ([#4951](https://github.com/gin-gonic/gin/pull/4951)).
- **AsciiJSON'da Emoji:** `AsciiJSON` artık emojileri ve U+FFFF üzerindeki diğer karakterleri doğru şekilde kaçışlıyor ([#4693](https://github.com/gin-gonic/gin/pull/4693)).
- **Desteklemeyen ResponseWriter'lar:** Alttaki writer desteklemediğinde `Hijack` ve `CloseNotify` artık panic oluşturmuyor ([#4645](https://github.com/gin-gonic/gin/pull/4645)).

### 🔧 Derleme, Bağımlılık ve CI Güncellemeleri

- **Güvenlik Güncellemeleri:** Bilinen güvenlik açıklarını gidermek için `golang.org/x/crypto` güncellendi ([#4832](https://github.com/gin-gonic/gin/pull/4832)) ve `golang.org/x/net` v0.64.0 sürümüne yükseltildi ([#4980](https://github.com/gin-gonic/gin/pull/4980)).
- **Diğer Bağımlılıklar:** `quic-go` v0.60.0 ([#4713](https://github.com/gin-gonic/gin/pull/4713)) ve `validator` v10.30.3 ([#4707](https://github.com/gin-gonic/gin/pull/4707)) sürümüne güncellendi.

Tüm önemli değişiklikler için [değişiklik günlüğüne](https://github.com/gin-gonic/gin/blob/v1.13.0/CHANGELOG.md) bakın.

---

Sorun bildiren, değişiklikleri inceleyen ve bu sürüme kod katkısında bulunan herkese teşekkür ederiz.

Gin 1.13.0'ı denemeye hazır mısınız? `go get github.com/gin-gonic/gin@v1.13.0` komutunu çalıştırın veya [GitHub'daki sürüme](https://github.com/gin-gonic/gin/releases/tag/v1.13.0) göz atın ve düşüncelerinizi bize bildirin!
