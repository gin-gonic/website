---
title: "الإعلان عن Gin 1.13.0: دعم HTTP QUERY، إعدادات افتراضية أكثر أماناً، إصلاحات الأخطاء والمزيد"
linkTitle: "إعلان إصدار Gin 1.13.0"
lastUpdated: 2026-12-26
---

## وصل Gin v1.13.0

يسعدنا الإعلان عن إصدار Gin v1.13.0. يضيف هذا الإصدار دعم طريقة HTTP الجديدة `QUERY`، ويطبق مهلة خادم أكثر أماناً بشكل افتراضي، ويصلح قائمة طويلة من الأخطاء، منها عدة حالات panic في التوجيه والربط.

### قبل الترقية

يمكن ترقية معظم التطبيقات دون تغيير في الكود، لكن يرجى التحقق أولاً من هذه النقاط الأربع:

- **الحد الأدنى Go 1.26:** يتطلب Gin الآن Go **1.26** أو أعلى.
- **مهلة افتراضية لقراءة الترويسات:** الخوادم التي تبدأ باستخدام `Run` أو `RunTLS` أو `RunUnix` أو `RunFd` أو `RunListener` تتيح الآن 10 ثوانٍ لقراءة ترويسات الطلب. استخدم `Engine.ReadHeaderTimeout` لتغيير الحد. القيمة صفر تُبقي المهلة الافتراضية، لذا استخدم `http.Server` خاصاً بك إذا احتجت إلى تعطيلها.
- **`Any` تشمل `QUERY`:** تسجل `RouterGroup.Any` الآن طريقة `QUERY` أيضاً. إذا كنت تسجل `QUERY` بشكل منفصل على المسار نفسه، فسيحدث panic عند بدء التشغيل بسبب تكرار المسار.
- **حالات panic المستردة في `c.Errors`:** يضيف معالج الاسترداد الافتراضي الآن حالة panic المستردة إلى `c.Errors`. ستبدأ البرمجيات الوسيطة التي تسجل `c.Errors` أو تبلغ عنها برؤية هذه الإدخالات.

### الميزات الرئيسية

- **طريقة HTTP QUERY:** يدعم Gin الآن طريقة `QUERY` المعرّفة في RFC 10008، والتي تتيح للعملاء إرسال معاملات الاستعلام في جسم الطلب ([#4806](https://github.com/gin-gonic/gin/pull/4806)، [#4830](https://github.com/gin-gonic/gin/pull/4830)، [#4878](https://github.com/gin-gonic/gin/pull/4878)). يقرأ ربط النماذج و`PostForm` أجسام urlencoded في طلبات `QUERY` كما في `POST` ([#4997](https://github.com/gin-gonic/gin/pull/4997)):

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

- **مخطط الطلب:** تُرجع `c.Scheme()` القيمة `http` أو `https`، حتى عند تشغيل Gin خلف وكيل عكسي ([#4655](https://github.com/gin-gonic/gin/pull/4655)). لا تُستخدم الترويسات المُعاد توجيهها إلا عندما يأتي الطلب من وكيل موثوق أو مقبس Unix ([#5024](https://github.com/gin-gonic/gin/pull/5024)). يثق Gin بجميع الوكلاء افتراضياً، لذا اضبط `SetTrustedProxies` قبل الاعتماد على النتيجة.

- **عرض PDF:** تكتب `c.PDF()` بيانات PDF بنوع المحتوى الصحيح ([#4491](https://github.com/gin-gonic/gin/pull/4491)).

### الأداء والتحسينات

- **مسجل أخف:** ينشئ المسجل الافتراضي كل سطر دون `fmt.Sprintf` ([#4925](https://github.com/gin-gonic/gin/pull/4925)) ويكتبه باستخدام `io.WriteString` ([#4652](https://github.com/gin-gonic/gin/pull/4652)).
- **أساليب Go الحديثة:** تستخدم قاعدة الكود الآن ميزات اللغة والمكتبة في Go 1.26 ([#5015](https://github.com/gin-gonic/gin/pull/5015)).

### إصلاحات الأخطاء

**الخادم والتوجيه**

- **الحماية من الترويسات البطيئة:** تساعد `ReadHeaderTimeout` الافتراضية على الحماية من هجمات Slowloris ([#4800](https://github.com/gin-gonic/gin/pull/4800)، [#4950](https://github.com/gin-gonic/gin/pull/4950)).
- **حالات panic في الموجّه:** إصلاح حالات panic الناتجة عن تجاوز سعة مكدس skipped-nodes في الموجّه ([#4819](https://github.com/gin-gonic/gin/pull/4819)، [#4852](https://github.com/gin-gonic/gin/pull/4852)).
- **الوكلاء الموثوقون:** عنوان IPv4 المعيّن مثل `::ffff:192.0.2.1` يمنح الثقة الآن لذلك المضيف فقط ([#5000](https://github.com/gin-gonic/gin/pull/5000)).

**الربط**

- **البنى ذاتية المرجع:** لم يعد ربط بنية تشير إلى نفسها يسبب تجاوز سعة المكدس ([#4916](https://github.com/gin-gonic/gin/pull/4916)).
- **القيم الافتراضية للمجموعات:** تعمل الآن القيم الافتراضية المفصولة بفاصلة منقوطة مع المؤشرات إلى الشرائح والمصفوفات ([#4837](https://github.com/gin-gonic/gin/pull/4837)).
- **التحقق من BSON:** ينفذ ربط BSON الآن التحقق من وسوم البنية ([#4985](https://github.com/gin-gonic/gin/pull/4985)).
- **القيم والأجسام المفقودة:** إصلاح مشكلات شرائح القيم الفارغة في ربط الخرائط ([#4984](https://github.com/gin-gonic/gin/pull/4984)) وأجسام الطلبات ذات القيمة nil في `ShouldBindBodyWith` ([#4841](https://github.com/gin-gonic/gin/pull/4841)).

**السياق والعرض**

- **نسخ أكمل للسياق:** تشمل `Copy()` الآن `Errors` و`Accepted` ووضع SameSite ([#4695](https://github.com/gin-gonic/gin/pull/4695)، [#4961](https://github.com/gin-gonic/gin/pull/4961))، وتقرأ `Keys` تحت القفل ([#4854](https://github.com/gin-gonic/gin/pull/4854)).
- **رفع الملفات:** لم تعد `SaveUploadedFile` تغيّر أذونات المجلدات الموجودة ([#4702](https://github.com/gin-gonic/gin/pull/4702)).
- **تنزيل الملفات:** تُرمَّز المسافات في أسماء `FileAttachment` غير ASCII الآن بالصيغة `%20` ([#4951](https://github.com/gin-gonic/gin/pull/4951)).
- **الرموز التعبيرية في AsciiJSON:** تهرّب `AsciiJSON` الآن الرموز التعبيرية والمحارف الأخرى التي تتجاوز U+FFFF بشكل صحيح ([#4693](https://github.com/gin-gonic/gin/pull/4693)).
- **كاتبات الاستجابة غير الداعمة:** لم تعد `Hijack` و`CloseNotify` تسببان panic عندما لا يدعمهما الكاتب الأساسي ([#4645](https://github.com/gin-gonic/gin/pull/4645)).

### تحديثات البناء والاعتماديات وCI

- **تحديثات أمنية:** تحديث `golang.org/x/crypto` لإصلاح ثغرات معروفة ([#4832](https://github.com/gin-gonic/gin/pull/4832)) وتحديث `golang.org/x/net` إلى v0.64.0 ([#4980](https://github.com/gin-gonic/gin/pull/4980)).
- **اعتماديات أخرى:** تحديث `quic-go` إلى v0.60.0 ([#4713](https://github.com/gin-gonic/gin/pull/4713)) و`validator` إلى v10.30.3 ([#4707](https://github.com/gin-gonic/gin/pull/4707)).

للاطلاع على جميع التغييرات البارزة، راجع [سجل التغييرات](https://github.com/gin-gonic/gin/blob/v1.13.0/CHANGELOG.md).

---

شكراً لكل من أبلغ عن مشكلات وراجع التغييرات وساهم بالكود في هذا الإصدار.

هل أنت مستعد لتجربة Gin 1.13.0؟ نفّذ `go get github.com/gin-gonic/gin@v1.13.0`، أو اطلع على [الإصدار على GitHub](https://github.com/gin-gonic/gin/releases/tag/v1.13.0)، وأخبرنا برأيك!
