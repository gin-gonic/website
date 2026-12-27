---
title: "রানটাইমে কাস্টম JSON কোডেক"
sidebar:
  order: 2
---

Gin কম্পাইল ট্যাগ ছাড়াই কাস্টম JSON সিরিয়ালাইজেশন ও ডিসিরিয়ালাইজেশন লজিক সাপোর্ট করে।

1. `json.Core` ইন্টারফেস ইমপ্লিমেন্ট করে এমন একটি কাস্টম স্ট্রাক্ট নির্ধারণ করুন।
2. ইঞ্জিন চালু হওয়ার আগে কাস্টম স্ট্রাক্টটি ব্যবহার করে `json.API`-তে মান অ্যাসাইন করুন।

```go
package main

import (
  "io"

  "github.com/gin-gonic/gin"
  "github.com/gin-gonic/gin/codec/json"
  jsoniter "github.com/json-iterator/go"
)

var customConfig = jsoniter.Config{
  EscapeHTML:             true,
  SortMapKeys:            true,
  ValidateJsonRawMessage: true,
}.Froze()

type customJsonApi struct{}

func (j customJsonApi) Marshal(v any) ([]byte, error) {
  return customConfig.Marshal(v)
}

func (j customJsonApi) Unmarshal(data []byte, v any) error {
  return customConfig.Unmarshal(data, v)
}

func (j customJsonApi) MarshalIndent(v any, prefix, indent string) ([]byte, error) {
  return customConfig.MarshalIndent(v, prefix, indent)
}

func (j customJsonApi) NewEncoder(writer io.Writer) json.Encoder {
  return customConfig.NewEncoder(writer)
}

func (j customJsonApi) NewDecoder(reader io.Reader) json.Decoder {
  return customConfig.NewDecoder(reader)
}

func main() {
  // Replace the default json api
  json.API = customJsonApi{}

  // Start your gin engine
  router := gin.Default()
  router.Run(":8080")
}
```
