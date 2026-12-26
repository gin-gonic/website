---
title: "معرفی Gin 1.13.0: پشتیبانی از HTTP QUERY، پیش‌فرض‌های امن‌تر، رفع اشکال‌ها و موارد بیشتر"
linkTitle: "اعلام انتشار Gin 1.13.0"
lastUpdated: 2026-12-26
---

## Gin v1.13.0 منتشر شد

با خوشحالی انتشار Gin v1.13.0 را اعلام می‌کنیم. این نسخه از متد جدید HTTP یعنی `QUERY` پشتیبانی می‌کند، به‌طور پیش‌فرض مهلت زمانی امن‌تری برای سرور اعمال می‌کند و اشکال‌های زیادی، از جمله چند مورد panic در مسیریابی و اتصال داده را برطرف می‌کند.

### ⚠️ پیش از ارتقا

بیشتر برنامه‌ها بدون تغییر کد قابل ارتقا هستند، اما ابتدا این چهار مورد را بررسی کنید:

- **حداقل Go 1.26:** اکنون Gin به Go **1.26** یا بالاتر نیاز دارد.
- **مهلت پیش‌فرض خواندن هدرها:** سرورهایی که با `Run`، `RunTLS`، `RunUnix`، `RunFd` یا `RunListener` اجرا می‌شوند، اکنون 10 ثانیه برای خواندن هدرهای درخواست فرصت می‌دهند. برای تغییر این حد از `Engine.ReadHeaderTimeout` استفاده کنید. مقدار صفر همان پیش‌فرض را حفظ می‌کند؛ اگر باید آن را غیرفعال کنید، از `http.Server` خودتان استفاده کنید.
- **`Any` شامل `QUERY` است:** اکنون `RouterGroup.Any` متد `QUERY` را هم ثبت می‌کند. اگر از قبل `QUERY` را جداگانه برای همان مسیر ثبت کرده‌اید، Gin هنگام راه‌اندازی به دلیل مسیر تکراری panic می‌کند.
- **panicهای بازیابی‌شده در `c.Errors`:** اکنون هندلر بازیابی پیش‌فرض، panic بازیابی‌شده را به `c.Errors` اضافه می‌کند. میان‌افزارهایی که `c.Errors` را ثبت یا گزارش می‌کنند، این موارد را خواهند دید.

### 🌟 ویژگی‌های کلیدی

- **متد HTTP QUERY:** اکنون Gin از متد `QUERY` تعریف‌شده در RFC 10008 پشتیبانی می‌کند که به کلاینت‌ها اجازه می‌دهد پارامترهای پرس‌وجو را در بدنه درخواست بفرستند ([#4806](https://github.com/gin-gonic/gin/pull/4806)، [#4830](https://github.com/gin-gonic/gin/pull/4830)، [#4878](https://github.com/gin-gonic/gin/pull/4878)). اتصال فرم و `PostForm` بدنه‌های urlencoded درخواست‌های `QUERY` را درست مانند `POST` می‌خوانند ([#4997](https://github.com/gin-gonic/gin/pull/4997)):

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

- **طرح (scheme) درخواست:** `c.Scheme()` مقدار `http` یا `https` را برمی‌گرداند، حتی وقتی Gin پشت یک پراکسی معکوس اجرا می‌شود ([#4655](https://github.com/gin-gonic/gin/pull/4655)). هدرهای ارسال‌شده فقط زمانی استفاده می‌شوند که درخواست از یک پراکسی مورد اعتماد یا سوکت Unix آمده باشد ([#5024](https://github.com/gin-gonic/gin/pull/5024)). Gin به‌طور پیش‌فرض به همه پراکسی‌ها اعتماد می‌کند، بنابراین پیش از تکیه بر نتیجه، `SetTrustedProxies` را پیکربندی کنید.

- **رندر PDF:** `c.PDF()` داده‌های PDF را با نوع محتوای درست می‌نویسد ([#4491](https://github.com/gin-gonic/gin/pull/4491)).

### 🚀 کارایی و بهبودها

- **لاگر سبک‌تر:** لاگر پیش‌فرض هر خط را بدون `fmt.Sprintf` می‌سازد ([#4925](https://github.com/gin-gonic/gin/pull/4925)) و آن را با `io.WriteString` می‌نویسد ([#4652](https://github.com/gin-gonic/gin/pull/4652)).
- **شیوه‌های مدرن Go:** کد پروژه اکنون از قابلیت‌های زبان و کتابخانه Go 1.26 استفاده می‌کند ([#5015](https://github.com/gin-gonic/gin/pull/5015)).

### 🐛 رفع اشکال‌ها

**سرور و مسیریابی**

- **محافظت در برابر هدرهای کند:** `ReadHeaderTimeout` پیش‌فرض به محافظت در برابر حملات نوع Slowloris کمک می‌کند ([#4800](https://github.com/gin-gonic/gin/pull/4800)، [#4950](https://github.com/gin-gonic/gin/pull/4950)).
- **panicهای مسیریاب:** panicهای ناشی از سرریز پشته skipped-nodes مسیریاب برطرف شد ([#4819](https://github.com/gin-gonic/gin/pull/4819)، [#4852](https://github.com/gin-gonic/gin/pull/4852)).
- **پراکسی‌های مورد اعتماد:** آدرس IPv4 نگاشت‌شده مانند `::ffff:192.0.2.1` اکنون فقط به همان میزبان اعتماد می‌کند ([#5000](https://github.com/gin-gonic/gin/pull/5000)).

**اتصال داده**

- **ساختارهای خودارجاع:** اتصال ساختاری که به خودش ارجاع می‌دهد، دیگر باعث سرریز پشته نمی‌شود ([#4916](https://github.com/gin-gonic/gin/pull/4916)).
- **مقادیر پیش‌فرض مجموعه‌ها:** مقادیر پیش‌فرض جداشده با نقطه‌ویرگول اکنون برای اشاره‌گر به slice و آرایه کار می‌کنند ([#4837](https://github.com/gin-gonic/gin/pull/4837)).
- **اعتبارسنجی BSON:** اتصال BSON اکنون اعتبارسنجی تگ‌های ساختار را اجرا می‌کند ([#4985](https://github.com/gin-gonic/gin/pull/4985)).
- **مقادیر و بدنه‌های ناموجود:** مشکلات مربوط به sliceهای خالی مقدار در اتصال map ([#4984](https://github.com/gin-gonic/gin/pull/4984)) و بدنه درخواست nil در `ShouldBindBodyWith` ([#4841](https://github.com/gin-gonic/gin/pull/4841)) برطرف شد.

**Context و رندر**

- **کپی کامل‌تر Context:** اکنون `Copy()` شامل `Errors`، `Accepted` و حالت SameSite است ([#4695](https://github.com/gin-gonic/gin/pull/4695)، [#4961](https://github.com/gin-gonic/gin/pull/4961)) و `Keys` را زیر قفل می‌خواند ([#4854](https://github.com/gin-gonic/gin/pull/4854)).
- **آپلود فایل:** `SaveUploadedFile` دیگر مجوزهای پوشه‌های موجود را تغییر نمی‌دهد ([#4702](https://github.com/gin-gonic/gin/pull/4702)).
- **دانلود فایل:** فاصله‌ها در نام‌های غیر ASCII در `FileAttachment` اکنون به‌صورت `%20` کدگذاری می‌شوند ([#4951](https://github.com/gin-gonic/gin/pull/4951)).
- **ایموجی در AsciiJSON:** اکنون `AsciiJSON` ایموجی‌ها و دیگر نویسه‌های بالاتر از U+FFFF را درست escape می‌کند ([#4693](https://github.com/gin-gonic/gin/pull/4693)).
- **ResponseWriterهای بدون پشتیبانی:** وقتی writer زیرین از `Hijack` و `CloseNotify` پشتیبانی نکند، این دو دیگر panic نمی‌کنند ([#4645](https://github.com/gin-gonic/gin/pull/4645)).

### 🔧 به‌روزرسانی‌های ساخت، وابستگی‌ها و CI

- **به‌روزرسانی‌های امنیتی:** `golang.org/x/crypto` برای رفع آسیب‌پذیری‌های شناخته‌شده ([#4832](https://github.com/gin-gonic/gin/pull/4832)) و `golang.org/x/net` به v0.64.0 ([#4980](https://github.com/gin-gonic/gin/pull/4980)) به‌روزرسانی شد.
- **سایر وابستگی‌ها:** `quic-go` به v0.60.0 ([#4713](https://github.com/gin-gonic/gin/pull/4713)) و `validator` به v10.30.3 ([#4707](https://github.com/gin-gonic/gin/pull/4707)) به‌روزرسانی شد.

برای دیدن همه تغییرات مهم، [فهرست تغییرات](https://github.com/gin-gonic/gin/blob/v1.13.0/CHANGELOG.md) را ببینید.

---

از همه کسانی که مشکلات را گزارش کردند، تغییرات را بازبینی کردند و در کد این نسخه مشارکت داشتند، سپاسگزاریم.

آماده‌اید Gin 1.13.0 را امتحان کنید؟ دستور `go get github.com/gin-gonic/gin@v1.13.0` را اجرا کنید یا [انتشار در GitHub](https://github.com/gin-gonic/gin/releases/tag/v1.13.0) را ببینید و نظرتان را با ما در میان بگذارید!
