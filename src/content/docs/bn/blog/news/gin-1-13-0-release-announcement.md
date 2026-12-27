---
title: "Gin 1.13.0 প্রকাশের ঘোষণা: HTTP QUERY সমর্থন, আরও নিরাপদ ডিফল্ট, বাগ ফিক্স ও আরও অনেক কিছু"
linkTitle: "Gin 1.13.0 রিলিজের ঘোষণা"
lastUpdated: 2026-12-26
---

## Gin v1.13.0 এসে গেছে

আমরা আনন্দের সঙ্গে Gin v1.13.0 প্রকাশের ঘোষণা দিচ্ছি। এই রিলিজে নতুন HTTP `QUERY` মেথডের সমর্থন যোগ হয়েছে, ডিফল্টভাবে আরও নিরাপদ সার্ভার টাইমআউট প্রয়োগ করা হয়েছে এবং অনেকগুলো বাগ ঠিক করা হয়েছে, যার মধ্যে রাউটিং ও বাইন্ডিংয়ের কয়েকটি প্যানিকও আছে।

### ⚠️ আপগ্রেড করার আগে

বেশির ভাগ অ্যাপ্লিকেশন কোড পরিবর্তন ছাড়াই আপগ্রেড করা যাবে, তবে আগে এই চারটি বিষয় দেখে নিন:

- **ন্যূনতম Go 1.26:** Gin-এর জন্য এখন Go **1.26** বা তার পরের সংস্করণ প্রয়োজন।
- **হেডার পড়ার ডিফল্ট টাইমআউট:** `Run`, `RunTLS`, `RunUnix`, `RunFd` বা `RunListener` দিয়ে চালু করা সার্ভার এখন রিকোয়েস্ট হেডার পড়ার জন্য 10 সেকেন্ড সময় দেয়। সীমাটি বদলাতে `Engine.ReadHeaderTimeout` সেট করুন। শূন্য দিলে ডিফল্ট মানই থাকে, তাই এটি বন্ধ করতে হলে নিজের `http.Server` ব্যবহার করুন।
- **`Any`-তে `QUERY` অন্তর্ভুক্ত:** `RouterGroup.Any` এখন `QUERY` মেথডও রেজিস্টার করে। আপনি একই পাথে আগে থেকেই আলাদাভাবে `QUERY` রেজিস্টার করে থাকলে ডুপ্লিকেট রাউটের কারণে Gin চালু হওয়ার সময় প্যানিক করবে।
- **`c.Errors`-এ রিকভার করা প্যানিক:** ডিফল্ট রিকভারি হ্যান্ডলার এখন রিকভার করা প্যানিক `c.Errors`-এ যোগ করে। যেসব মিডলওয়্যার `c.Errors` লগ বা রিপোর্ট করে, সেগুলো এখন এসব এন্ট্রি দেখতে পাবে।

### 🌟 প্রধান ফিচার

- **HTTP QUERY মেথড:** Gin এখন RFC 10008-এ সংজ্ঞায়িত `QUERY` মেথড সমর্থন করে, যা দিয়ে ক্লায়েন্ট রিকোয়েস্ট বডিতে কোয়েরি প্যারামিটার পাঠাতে পারে ([#4806](https://github.com/gin-gonic/gin/pull/4806), [#4830](https://github.com/gin-gonic/gin/pull/4830), [#4878](https://github.com/gin-gonic/gin/pull/4878))। ফর্ম বাইন্ডিং ও `PostForm` urlencoded `QUERY` বডি ঠিক `POST`-এর মতোই পড়ে ([#4997](https://github.com/gin-gonic/gin/pull/4997)):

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

- **রিকোয়েস্ট স্কিম হেল্পার:** `c.Scheme()` `http` বা `https` রিটার্ন করে, Gin রিভার্স প্রক্সির পেছনে চললেও ([#4655](https://github.com/gin-gonic/gin/pull/4655))। রিকোয়েস্টটি বিশ্বস্ত প্রক্সি বা Unix সকেট থেকে এলেই কেবল ফরওয়ার্ড করা হেডার ব্যবহৃত হয় ([#5024](https://github.com/gin-gonic/gin/pull/5024))। Gin ডিফল্টভাবে সব প্রক্সিকে বিশ্বাস করে, তাই এই ফলাফলের ওপর নির্ভর করার আগে `SetTrustedProxies` কনফিগার করুন।

- **PDF রেন্ডারিং:** `c.PDF()` সঠিক কনটেন্ট টাইপসহ PDF ডেটা লেখে ([#4491](https://github.com/gin-gonic/gin/pull/4491))।

### 🚀 পারফরম্যান্স ও উন্নয়ন

- **আরও হালকা লগার:** ডিফল্ট লগার `fmt.Sprintf` ছাড়াই প্রতিটি লাইন তৈরি করে ([#4925](https://github.com/gin-gonic/gin/pull/4925)) এবং `io.WriteString` দিয়ে তা লেখে ([#4652](https://github.com/gin-gonic/gin/pull/4652))।
- **আধুনিক Go রীতি:** কোডবেসে এখন Go 1.26-এর ভাষা ও লাইব্রেরির ফিচার ব্যবহার করা হয় ([#5015](https://github.com/gin-gonic/gin/pull/5015))।

### 🐛 বাগ ফিক্স

**সার্ভার ও রাউটিং**

- **ধীরগতির হেডার থেকে সুরক্ষা:** ডিফল্ট `ReadHeaderTimeout` Slowloris ধরনের আক্রমণ থেকে সুরক্ষা দিতে সাহায্য করে ([#4800](https://github.com/gin-gonic/gin/pull/4800), [#4950](https://github.com/gin-gonic/gin/pull/4950))।
- **রাউটার প্যানিক:** রাউটারের skipped-nodes স্ট্যাক ওভারফ্লো হওয়ার কারণে ঘটা প্যানিক ঠিক করা হয়েছে ([#4819](https://github.com/gin-gonic/gin/pull/4819), [#4852](https://github.com/gin-gonic/gin/pull/4852))।
- **বিশ্বস্ত প্রক্সি:** `::ffff:192.0.2.1`-এর মতো IPv4-mapped ঠিকানা দিলে এখন শুধু সেই হোস্টকেই বিশ্বাস করা হয় ([#5000](https://github.com/gin-gonic/gin/pull/5000))।

**বাইন্ডিং**

- **নিজেকে নির্দেশ করা স্ট্রাক্ট:** যে স্ট্রাক্ট নিজেকেই নির্দেশ করে, সেটি বাইন্ড করলে আর স্ট্যাক ওভারফ্লো হয় না ([#4916](https://github.com/gin-gonic/gin/pull/4916))।
- **কালেকশনের ডিফল্ট মান:** সেমিকোলন দিয়ে আলাদা করা ডিফল্ট মান এখন স্লাইস ও অ্যারের পয়েন্টারেও কাজ করে ([#4837](https://github.com/gin-gonic/gin/pull/4837))।
- **BSON ভ্যালিডেশন:** BSON বাইন্ডিংয়ে এখন স্ট্রাক্ট ট্যাগের ভ্যালিডেশন চলে ([#4985](https://github.com/gin-gonic/gin/pull/4985))।
- **অনুপস্থিত মান ও বডি:** ম্যাপ বাইন্ডিংয়ে মানের খালি স্লাইস ([#4984](https://github.com/gin-gonic/gin/pull/4984)) এবং `ShouldBindBodyWith`-এ nil রিকোয়েস্ট বডি ([#4841](https://github.com/gin-gonic/gin/pull/4841)) নিয়ে সমস্যা ঠিক করা হয়েছে।

**কনটেক্সট ও রেন্ডারিং**

- **আরও পূর্ণাঙ্গ কনটেক্সট কপি:** `Copy()`-তে এখন `Errors`, `Accepted` ও SameSite মোড অন্তর্ভুক্ত থাকে ([#4695](https://github.com/gin-gonic/gin/pull/4695), [#4961](https://github.com/gin-gonic/gin/pull/4961)) এবং এটি লক নিয়ে `Keys` পড়ে ([#4854](https://github.com/gin-gonic/gin/pull/4854))।
- **ফাইল আপলোড:** `SaveUploadedFile` এখন আর বিদ্যমান ডিরেক্টরির পারমিশন বদলায় না ([#4702](https://github.com/gin-gonic/gin/pull/4702))।
- **ফাইল ডাউনলোড:** ASCII নয় এমন `FileAttachment` নামের স্পেস এখন `%20` হিসেবে এনকোড হয় ([#4951](https://github.com/gin-gonic/gin/pull/4951))।
- **AsciiJSON-এ ইমোজি:** `AsciiJSON` এখন ইমোজি এবং U+FFFF-এর ওপরের অন্যান্য ক্যারেক্টার সঠিকভাবে এস্কেপ করে ([#4693](https://github.com/gin-gonic/gin/pull/4693))।
- **অসমর্থিত রেসপন্স রাইটার:** মূল রাইটার সমর্থন না করলেও `Hijack` ও `CloseNotify` আর প্যানিক করে না ([#4645](https://github.com/gin-gonic/gin/pull/4645))।

### 🔧 বিল্ড, ডিপেন্ডেন্সি ও CI আপডেট

- **নিরাপত্তা আপডেট:** পরিচিত দুর্বলতা দূর করতে `golang.org/x/crypto` আপডেট করা হয়েছে ([#4832](https://github.com/gin-gonic/gin/pull/4832)) এবং `golang.org/x/net` v0.64.0-তে ([#4980](https://github.com/gin-gonic/gin/pull/4980)) আপডেট করা হয়েছে।
- **অন্যান্য ডিপেন্ডেন্সি:** `quic-go` v0.60.0-তে ([#4713](https://github.com/gin-gonic/gin/pull/4713)) এবং `validator` v10.30.3-তে ([#4707](https://github.com/gin-gonic/gin/pull/4707)) আপডেট করা হয়েছে।

উল্লেখযোগ্য সব পরিবর্তন দেখতে [চেঞ্জলগ](https://github.com/gin-gonic/gin/blob/v1.13.0/CHANGELOG.md) দেখুন।

---

যাঁরা ইস্যু জানিয়েছেন, পরিবর্তন রিভিউ করেছেন এবং এই রিলিজে কোড দিয়ে অবদান রেখেছেন, তাঁদের সবাইকে ধন্যবাদ।

Gin 1.13.0 ব্যবহার করে দেখতে প্রস্তুত? `go get github.com/gin-gonic/gin@v1.13.0` চালান, অথবা [GitHub-এ রিলিজটি](https://github.com/gin-gonic/gin/releases/tag/v1.13.0) দেখুন এবং আপনার মতামত আমাদের জানান!
