---
title: "কনটেক্সট ও বাতিলকরণ"
sidebar:
  order: 11
---

প্রতিটি Gin হ্যান্ডলার একটি `*gin.Context` পায়। এটি Go-এর স্ট্যান্ডার্ড `context.Context`-এর সঙ্গে রিকোয়েস্ট ও রেসপন্সের সহায়ক ফাংশনগুলোকে একত্র করে। টাইমআউট, বাতিলকরণ ও রিসোর্স মুক্ত করার কাজ ঠিকভাবে সামলায় এমন প্রোডাকশন অ্যাপ্লিকেশন তৈরি করতে হলে ভেতরের কনটেক্সটটি সঠিকভাবে ব্যবহার করতে জানা জরুরি।

## রিকোয়েস্ট কনটেক্সট অ্যাক্সেস করা

বর্তমান রিকোয়েস্টের স্ট্যান্ডার্ড `context.Context` পাওয়া যায় `c.Request.Context()`-এর মাধ্যমে। পরবর্তী যেকোনো কলে আপনার এই কনটেক্সটটিই পাস করা উচিত -- যেমন ডেটাবেস কোয়েরি, HTTP রিকোয়েস্ট বা অন্যান্য I/O অপারেশন।

```go
package main

import (
	"log"
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	r.GET("/api/data", func(c *gin.Context) {
		ctx := c.Request.Context()

		// Pass ctx to any downstream function that accepts context.Context.
		log.Println("request context deadline:", ctx.Done())

		c.JSON(http.StatusOK, gin.H{"status": "ok"})
	})

	r.Run(":8080")
}
```

## রিকোয়েস্ট টাইমআউট

মিডলওয়্যার ব্যবহার করে আপনি আলাদা আলাদা রিকোয়েস্টে টাইমআউট প্রয়োগ করতে পারেন। টাইমআউটের সময় শেষ হলে কনটেক্সট বাতিল হয় এবং কনটেক্সট বাতিলকরণ মেনে চলে এমন যেকোনো পরবর্তী কল সঙ্গে সঙ্গে ফিরে আসে।

```go
package main

import (
	"context"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
)

// TimeoutMiddleware wraps each request with a context deadline.
func TimeoutMiddleware(timeout time.Duration) gin.HandlerFunc {
	return func(c *gin.Context) {
		ctx, cancel := context.WithTimeout(c.Request.Context(), timeout)
		defer cancel()

		// Replace the request with one that carries the new context.
		c.Request = c.Request.WithContext(ctx)
		c.Next()
	}
}

func main() {
	r := gin.Default()
	r.Use(TimeoutMiddleware(5 * time.Second))

	r.GET("/api/slow", func(c *gin.Context) {
		ctx := c.Request.Context()

		// Simulate work that respects the context deadline.
		select {
		case <-time.After(10 * time.Second):
			c.JSON(http.StatusOK, gin.H{"result": "done"})
		case <-ctx.Done():
			c.JSON(http.StatusGatewayTimeout, gin.H{
				"error": "request timed out",
			})
		}
	})

	r.Run(":8080")
}
```

## ডেটাবেস কোয়েরিতে কনটেক্সট পাস করা

Go-এর ডেটাবেস ড্রাইভারগুলো প্রথম আর্গুমেন্ট হিসেবে একটি `context.Context` নেয়। সব সময় রিকোয়েস্ট কনটেক্সট পাস করুন, যাতে ক্লায়েন্ট সংযোগ বিচ্ছিন্ন করলে বা রিকোয়েস্টের টাইমআউট হলে কোয়েরি স্বয়ংক্রিয়ভাবে বাতিল হয়।

```go
package main

import (
	"database/sql"
	"net/http"

	"github.com/gin-gonic/gin"
	_ "github.com/lib/pq"
)

func main() {
	db, err := sql.Open("postgres", "postgres://localhost/mydb?sslmode=disable")
	if err != nil {
		panic(err)
	}

	r := gin.Default()

	r.GET("/api/users/:id", func(c *gin.Context) {
		ctx := c.Request.Context()
		id := c.Param("id")

		var name string
		err := db.QueryRowContext(ctx, "SELECT name FROM users WHERE id = $1", id).Scan(&name)
		if err != nil {
			c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
			return
		}

		c.JSON(http.StatusOK, gin.H{"id": id, "name": name})
	})

	r.Run(":8080")
}
```

## বহির্গামী HTTP কলে কনটেক্সট পাস করা

আপনার হ্যান্ডলার বাহ্যিক সার্ভিস কল করলে রিকোয়েস্ট কনটেক্সট পাস করুন, যাতে আগত রিকোয়েস্ট বাতিল হলে বহির্গামী কলগুলোও একসঙ্গে বাতিল হয়।

```go
package main

import (
	"io"
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	r.GET("/api/proxy", func(c *gin.Context) {
		ctx := c.Request.Context()

		req, err := http.NewRequestWithContext(ctx, http.MethodGet, "https://httpbin.org/delay/3", nil)
		if err != nil {
			c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
			return
		}

		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			c.JSON(http.StatusBadGateway, gin.H{"error": err.Error()})
			return
		}
		defer resp.Body.Close()

		body, _ := io.ReadAll(resp.Body)
		c.Data(resp.StatusCode, resp.Header.Get("Content-Type"), body)
	})

	r.Run(":8080")
}
```

## ক্লায়েন্টের সংযোগ বিচ্ছিন্ন হওয়া সামলানো

ক্লায়েন্ট সংযোগ বন্ধ করলে (যেমন অন্য পেজে চলে গেলে বা রিকোয়েস্ট বাতিল করলে) রিকোয়েস্ট কনটেক্সট বাতিল হয়। দীর্ঘ সময় ধরে চলা হ্যান্ডলারে আপনি এটি শনাক্ত করে কাজ আগেভাগে থামাতে এবং রিসোর্স মুক্ত করতে পারেন।

```go
package main

import (
	"log"
	"time"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	r.GET("/api/stream", func(c *gin.Context) {
		ctx := c.Request.Context()

		for i := 0; ; i++ {
			select {
			case <-ctx.Done():
				log.Println("client disconnected, stopping work")
				return
			case <-time.After(1 * time.Second):
				c.SSEvent("message", gin.H{"count": i})
				c.Writer.Flush()
			}
		}
	})

	r.Run(":8080")
}
```

## সর্বোত্তম চর্চা

- **সব সময় রিকোয়েস্ট কনটেক্সট এগিয়ে দিন।** `context.Context` নেয় এমন প্রতিটি ফাংশনে `c.Request.Context()` পাস করুন -- ডেটাবেস কল, HTTP ক্লায়েন্ট, gRPC কল এবং যেকোনো I/O অপারেশনে। এতে বাতিলকরণ ও টাইমআউট পুরো কল চেইনে ছড়িয়ে পড়ে।

- **`*gin.Context` স্ট্রাক্টে সংরক্ষণ করবেন না বা এক গোরুটিন থেকে অন্য গোরুটিনে পাস করবেন না।** `gin.Context` HTTP রিকোয়েস্ট/রেসপন্সের জীবনচক্রের সঙ্গে যুক্ত এবং একযোগে ব্যবহারের জন্য নিরাপদ নয়। এর বদলে গোরুটিন চালু করার আগেই প্রয়োজনীয় মানগুলো (রিকোয়েস্ট কনটেক্সট, প্যারামিটার, হেডার) বের করে নিন।

- **মিডলওয়্যার স্তরে টাইমআউট সেট করুন।** টাইমআউট মিডলওয়্যার থাকলে সব রাউটের সময়সীমা এক জায়গা থেকে প্রয়োগ করা যায়, প্রতিটি হ্যান্ডলারে টাইমআউটের লজিক বারবার লিখতে হয় না।

- **`context.WithValue` কম ব্যবহার করুন।** Gin হ্যান্ডলারের ভেতরে `c.Set()` ও `c.Get()` ব্যবহার করাই ভালো। যেসব মান স্ট্যান্ডার্ড লাইব্রেরির ইন্টারফেসের মাধ্যমে এক প্যাকেজ থেকে অন্য প্যাকেজে পাঠাতে হয়, শুধু সেগুলোর জন্য `context.WithValue` রাখুন।

## সাধারণ ভুল

### গোরুটিনে `gin.Context` ব্যবহার করা

পারফরম্যান্সের জন্য `gin.Context` একাধিক রিকোয়েস্টে পুনরায় ব্যবহৃত হয়। গোরুটিন থেকে এটি অ্যাক্সেস করতে হলে আপনাকে **অবশ্যই** `c.Copy()` কল করে একটি রিড-অনলি কপি তৈরি করতে হবে। গোরুটিনে মূল `gin.Context` ব্যবহার করলে ডেটা রেস ও অপ্রত্যাশিত আচরণ দেখা দেয়।

```go
package main

import (
	"log"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	r.GET("/api/async", func(c *gin.Context) {
		// WRONG: using c directly in a goroutine.
		// go func() {
		//     log.Println(c.Request.URL.Path) // data race!
		// }()

		// CORRECT: copy the context first.
		cCopy := c.Copy()
		go func() {
			time.Sleep(2 * time.Second)
			log.Printf("async work done for %s\n", cCopy.Request.URL.Path)
		}()

		c.JSON(http.StatusOK, gin.H{"status": "processing"})
	})

	r.Run(":8080")
}
```

### কনটেক্সট বাতিলকরণ উপেক্ষা করা

আপনার হ্যান্ডলার `ctx.Done()` পরীক্ষা না করলে ক্লায়েন্ট সংযোগ বিচ্ছিন্ন করার পরেও সেটি চলতে থাকবে এবং CPU ও মেমোরি অপচয় করবে। সব সময় কনটেক্সট-সচেতন API (`QueryRowContext`, `NewRequestWithContext`, `ctx.Done()`-এর ওপর `select`) ব্যবহার করুন, যাতে কনটেক্সট বাতিল হওয়ামাত্র কাজ থেমে যায়।

### কনটেক্সট বাতিলের পরে রেসপন্স লেখা

কনটেক্সট একবার বাতিল হয়ে গেলে `c.Writer`-এ আর কিছু লিখবেন না। সংযোগ হয়তো আগেই বন্ধ হয়ে গেছে, তখন লেখার চেষ্টা কোনো বার্তা ছাড়াই ব্যর্থ হবে বা প্যানিক ঘটাবে। আপনার হ্যান্ডলার দীর্ঘ সময় ধরে কাজ করলে লেখার আগে `ctx.Err()` পরীক্ষা করুন।

```go
func handler(c *gin.Context) {
	ctx := c.Request.Context()

	result, err := doExpensiveWork(ctx)
	if err != nil {
		if ctx.Err() != nil {
			// Client is gone; do not write a response.
			return
		}
		c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
		return
	}

	c.JSON(http.StatusOK, gin.H{"result": result})
}
```
