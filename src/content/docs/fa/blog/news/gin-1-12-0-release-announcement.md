---
title: "معرفی Gin 1.12.0: پشتیبانی BSON، بهبود Context، عملکرد و موارد بیشتر"
linkTitle: "اعلام انتشار Gin 1.12.0"
lastUpdated: 2026-02-28
---

## Gin v1.12.0 منتشر شد

با افتخار انتشار Gin v1.12.0 را اعلام می‌کنیم؛ نسخه‌ای سرشار از ویژگی‌های جدید، بهبودهای محسوس عملکرد و مجموعه‌ای از رفع اشکال‌ها. این نسخه پشتیبانی Gin از پروتکل‌های مدرن را عمیق‌تر می‌کند، تجربه توسعه‌دهنده را بهبود می‌بخشد و سنت پروژه در سریع و سبک ماندن را ادامه می‌دهد.

### 🌟 ویژگی‌های کلیدی

- **پشتیبانی از پروتکل BSON:** لایه رندر اکنون از کدگذاری BSON پشتیبانی می‌کند و راه را برای تبادل کارآمدتر داده‌های باینری باز می‌کند ([#4145](https://github.com/gin-gonic/gin/pull/4145)).

- **متدهای جدید Context:** متدهای کمکی جدید مدیریت خطا را تمیزتر و همسوتر با سبک Go می‌کنند:
  - `GetError` و `GetErrorSlice` برای دریافت خطاها از context با ایمنی نوع ([#4502](https://github.com/gin-gonic/gin/pull/4502))
  - متد `Delete` برای حذف کلیدها از context ([#38e7651](https://github.com/gin-gonic/gin/commit/38e7651))

- **اتصال انعطاف‌پذیر:** اتصال URI و query اکنون `encoding.UnmarshalText` را رعایت می‌کند و کنترل بیشتری بر تبدیل انواع سفارشی به شما می‌دهد ([#4203](https://github.com/gin-gonic/gin/pull/4203)).

- **گزینه مسیر escape‌شده:** با یک گزینه جدید در engine می‌توانید برای مسیریابی از مسیر escape‌شده (خام) درخواست استفاده کنید ([#4420](https://github.com/gin-gonic/gin/pull/4420)).

- **Protocol Buffers در مذاکره محتوا:** `context` اکنون از Protocol Buffers به‌عنوان نوع محتوای قابل مذاکره پشتیبانی می‌کند و ادغام پاسخ‌های سبک gRPC را آسان‌تر می‌سازد ([#4423](https://github.com/gin-gonic/gin/pull/4423)).

- **نمایش رنگی تأخیر در Logger:** logger پیش‌فرض اکنون تأخیر را رنگی نمایش می‌دهد تا درخواست‌های کند در یک نگاه مشخص شوند ([#4146](https://github.com/gin-gonic/gin/pull/4146)).

### 🚀 عملکرد و بهبودها

- **بهینه‌سازی درخت مسیریاب:** چندین بهبود در درخت radix تخصیص حافظه را کاهش می‌دهد و تجزیه مسیر را سریع‌تر می‌کند:
  - تخصیص حافظه کمتر در `findCaseInsensitivePath` ([#4417](https://github.com/gin-gonic/gin/pull/4417))
  - تجزیه کارآمدتر مسیر با `strings.Count` ([#4246](https://github.com/gin-gonic/gin/pull/4246))
  - جایگزینی عبارت منظم با توابع سفارشی در `redirectTrailingSlash` ([#4414](https://github.com/gin-gonic/gin/pull/4414))
- **بهینه‌سازی Recovery:** خواندن stack trace اکنون کارآمدتر است ([#4466](https://github.com/gin-gonic/gin/pull/4466)).
- **بهبودهای Logger:** اکنون می‌توان با پیکربندی از ثبت رشته پرس‌وجو صرف‌نظر کرد ([#4547](https://github.com/gin-gonic/gin/pull/4547)).
- **اعتماد به سوکت Unix:** وقتی درخواست‌ها از طریق سوکت Unix می‌رسند، هدرهای `X-Forwarded-For` اکنون همیشه مورد اعتماد هستند ([#3359](https://github.com/gin-gonic/gin/pull/3359)).
- **ایمنی Flush:** اگر `http.ResponseWriter` زیرین رابط `http.Flusher` را پیاده‌سازی نکرده باشد، `Flush()` دیگر panic نمی‌کند ([#4479](https://github.com/gin-gonic/gin/pull/4479)).
- **بازآرایی برای کیفیت کد:** مدیریت تمیزتر mapها با `maps.Copy` و `maps.Clone`، ثابت‌های نام‌دار به‌جای اعداد جادویی، حلقه‌های مدرن range-over-int و موارد دیگر ([#4352](https://github.com/gin-gonic/gin/pull/4352)، [#4333](https://github.com/gin-gonic/gin/pull/4333)، [#4529](https://github.com/gin-gonic/gin/pull/4529)، [#4392](https://github.com/gin-gonic/gin/pull/4392)).

### 🐛 رفع اشکال‌ها

- **رفع panic در مسیریاب:** panic در `findCaseInsensitivePathRec` هنگام فعال بودن `RedirectFixedPath` برطرف شد ([#4535](https://github.com/gin-gonic/gin/pull/4535)).
- **Content-Length در رندر Data:** `Data.Render` اکنون هدر `Content-Length` را درست می‌نویسد ([#4206](https://github.com/gin-gonic/gin/pull/4206)).
- **ClientIP با چند هدر:** `ClientIP` اکنون درخواست‌های دارای چند مقدار هدر `X-Forwarded-For` را درست پردازش می‌کند ([#4472](https://github.com/gin-gonic/gin/pull/4472)).
- **موارد مرزی اتصال:** خطاهای مقدار خالی در اتصال برطرف شد ([#2169](https://github.com/gin-gonic/gin/pull/2169)) و پردازش برش‌ها و آرایه‌های خالی در اتصال فرم بهبود یافت ([#4380](https://github.com/gin-gonic/gin/pull/4380)).
- **مسیرهای دارای دونقطه:** مسیرهایی که خود نویسه دونقطه را دارند اکنون با `engine.Handler()` درست کار می‌کنند ([#4415](https://github.com/gin-gonic/gin/pull/4415)).
- **نشت توصیفگر فایل:** `RunFd` اکنون `os.File` را به‌درستی می‌بندد تا از نشت منابع جلوگیری شود ([#4422](https://github.com/gin-gonic/gin/pull/4422)).
- **رفتار Hijack:** رفتار hijack اصلاح شد تا چرخه حیات پاسخ را درست مدل کند ([#4373](https://github.com/gin-gonic/gin/pull/4373)).
- **Recovery:** `http.ErrAbortHandler` اکنون همان‌طور که انتظار می‌رود در میان‌افزار recovery نادیده گرفته می‌شود ([#4336](https://github.com/gin-gonic/gin/pull/4336)).
- **ناهماهنگی نسخه در حالت debug:** رشته نسخه نادرستی که در حالت debug گزارش می‌شد، اصلاح شد ([#4403](https://github.com/gin-gonic/gin/pull/4403)).

### 🔧 به‌روزرسانی‌های ساخت، وابستگی‌ها و CI

- **حداقل Go 1.25:** حداقل نسخه پشتیبانی‌شده Go اکنون **1.25** است و گردش‌کارهای CI نیز بر همین اساس به‌روز شده‌اند ([#4550](https://github.com/gin-gonic/gin/pull/4550)).
- **ارتقای وابستگی BSON:** وابستگی اتصال BSON به `mongo-driver` v2 ارتقا یافت ([#4549](https://github.com/gin-gonic/gin/pull/4549)).

---

Gin 1.12.0 بازتاب تعهد جامعه ماست؛ مشارکت‌کنندگان، بازبین‌ها و کاربران. سپاسگزاریم که با هر نسخه Gin را بهتر می‌کنید.

آماده امتحان کردن Gin 1.12.0 هستید؟ [از GitHub ارتقا دهید](https://github.com/gin-gonic/gin/releases/tag/v1.12.0) و نظرتان را با ما در میان بگذارید!
