---
title: "অ্যারের জন্য কালেকশন ফরম্যাট"
sidebar:
  order: 6
---

ফর্ম বাইন্ডিংয়ে `collection_format` স্ট্রাক্ট ট্যাগ দিয়ে স্লাইস/অ্যারে ফিল্ডের তালিকার মান Gin কীভাবে ভাগ করবে, তা নিয়ন্ত্রণ করতে পারেন।

সমর্থিত ফরম্যাট (v1.11+):

- multi (ডিফল্ট): একই কী একাধিকবার অথবা কমা দিয়ে আলাদা করা মান
- csv: কমা দিয়ে আলাদা করা মান
- ssv: স্পেস দিয়ে আলাদা করা মান
- tsv: ট্যাব দিয়ে আলাদা করা মান
- pipes: পাইপ চিহ্ন দিয়ে আলাদা করা মান

উদাহরণ:

```go
package main

import (
  "net/http"
  "github.com/gin-gonic/gin"
)

type Filters struct {
  Tags      []string `form:"tags" collection_format:"csv"`     // /search?tags=go,web,api
  Labels    []string `form:"labels" collection_format:"multi"` // /search?labels=bug&labels=helpwanted
  IdsSSV    []int    `form:"ids_ssv" collection_format:"ssv"`  // /search?ids_ssv=1 2 3
  IdsTSV    []int    `form:"ids_tsv" collection_format:"tsv"`  // /search?ids_tsv=1\t2\t3
  Levels    []int    `form:"levels" collection_format:"pipes"` // /search?levels=1|2|3
}

func main() {
  r := gin.Default()
  r.GET("/search", func(c *gin.Context) {
    var f Filters
    if err := c.ShouldBind(&f); err != nil {
      c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
      return
    }
    c.JSON(http.StatusOK, f)
  })
  r.Run(":8080")
}
```

কালেকশনের ডিফল্ট মান (v1.11+):

- মান না পাওয়া গেলে কী ব্যবহার হবে, তা `form` ট্যাগে `default` দিয়ে নির্ধারণ করুন।
- `multi` ও `csv`-এর ক্ষেত্রে ডিফল্ট মানগুলো সেমিকোলন দিয়ে আলাদা করুন: `default=1;2;3`।
- `ssv`, `tsv` ও `pipes`-এর ক্ষেত্রে ডিফল্ট মানে সংশ্লিষ্ট ফরম্যাটের নিজস্ব বিভাজক ব্যবহার করুন।

আরও দেখুন: "ফর্ম ফিল্ডের ডিফল্ট মান বাইন্ড করা" উদাহরণ।
