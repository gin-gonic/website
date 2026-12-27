---
title: "রাউট গ্রুপ করা"
sidebar:
  order: 8
---

রাউট গ্রুপ দিয়ে আপনি সম্পর্কিত রাউটগুলোকে একটি অভিন্ন URL প্রিফিক্সের অধীনে সাজাতে পারেন। এটি যেসব কাজে উপযোগী:

- **API ভার্সনিং** -- v1-এর সব এন্ডপয়েন্ট `/v1`-এর অধীনে এবং v2-এর এন্ডপয়েন্ট `/v2`-এর অধীনে রাখা।
- **অভিন্ন মিডলওয়্যার** -- প্রতিটি রাউটে আলাদাভাবে মিডলওয়্যার যুক্ত না করে একসঙ্গে পুরো রাউট সেটে অথেনটিকেশন, লগিং বা রেট লিমিটিং প্রয়োগ করা।
- **কোড সাজানো** -- সোর্স কোডে সম্পর্কিত হ্যান্ডলারগুলো দৃশ্যত একসঙ্গে রাখা।

### সাধারণ গ্রুপিং

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func loginEndpoint(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"action": "login"})
}

func submitEndpoint(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"action": "submit"})
}

func readEndpoint(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"action": "read"})
}

func main() {
	router := gin.Default()

	// Simple group: v1
	{
		v1 := router.Group("/v1")
		v1.POST("/login", loginEndpoint)
		v1.POST("/submit", submitEndpoint)
		v1.POST("/read", readEndpoint)
	}

	// Simple group: v2
	{
		v2 := router.Group("/v2")
		v2.POST("/login", loginEndpoint)
		v2.POST("/submit", submitEndpoint)
		v2.POST("/read", readEndpoint)
	}

	router.Run(":8080")
}
```

### গ্রুপে মিডলওয়্যার প্রয়োগ

আপনি `router.Group()`-এ মিডলওয়্যার দিতে পারেন, অথবা কোনো গ্রুপে `Use()` কল করতে পারেন। ওই গ্রুপের প্রতিটি রাউটে হ্যান্ডলারের আগে মিডলওয়্যারটি চলবে।

```go
// AuthRequired is a placeholder for your auth middleware.
func AuthRequired() gin.HandlerFunc {
	return func(c *gin.Context) {
		// ... check token, session, etc.
		c.Next()
	}
}

func main() {
	router := gin.Default()

	// Public routes -- no auth required
	public := router.Group("/api")
	{
		public.GET("/health", healthCheck)
	}

	// Private routes -- auth middleware applied to the whole group
	private := router.Group("/api")
	private.Use(AuthRequired())
	{
		private.GET("/profile", getProfile)
		private.POST("/settings", updateSettings)
	}

	router.Run(":8080")
}
```

### নেস্টেড গ্রুপ

একটি গ্রুপের ভেতরে আরেকটি গ্রুপ রেখে গভীরতর URL কাঠামো তৈরি করা যায়, আর মিডলওয়্যারও যথাযথ পরিসরে সীমাবদ্ধ থাকে।

```go
func main() {
	router := gin.Default()

	// /api
	api := router.Group("/api")
	{
		// /api/v1
		v1 := api.Group("/v1")
		{
			// /api/v1/users
			users := v1.Group("/users")
			users.GET("/", listUsers)
			users.GET("/:id", getUser)

			// /api/v1/posts
			posts := v1.Group("/posts")
			posts.GET("/", listPosts)
			posts.GET("/:id", getPost)
		}
	}

	router.Run(":8080")
}
```

প্রতিটি স্তর তার প্যারেন্টের প্রিফিক্স পায়, তাই চূড়ান্ত রাউটগুলো হয় `/api/v1/users/`, `/api/v1/users/:id` ইত্যাদি।
