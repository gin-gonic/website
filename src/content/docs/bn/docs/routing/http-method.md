---
title: "HTTP মেথড ব্যবহার করা"
sidebar:
  order: 1
---

Gin-এর মেথডগুলো সরাসরি HTTP ভার্বের সঙ্গে মেলে, তাই RESTful API তৈরি করা সহজ হয়। প্রতিটি মেথড এমন একটি রাউট রেজিস্টার করে, যা শুধু সংশ্লিষ্ট ধরনের HTTP রিকোয়েস্টে সাড়া দেয়:

| মেথড        | REST-এ সাধারণ ব্যবহার                |
| ----------- | ----------------------------------- |
| **GET**     | একটি রিসোর্স আনা                     |
| **POST**    | নতুন রিসোর্স তৈরি করা                 |
| **PUT**     | বিদ্যমান রিসোর্স প্রতিস্থাপন করা         |
| **PATCH**   | বিদ্যমান রিসোর্স আংশিক হালনাগাদ করা    |
| **DELETE**  | একটি রিসোর্স মুছে ফেলা                |
| **HEAD**    | GET-এর মতোই, তবে বডি ছাড়া           |
| **OPTIONS** | যোগাযোগের অপশনগুলো জানানো           |
| **QUERY**   | রিকোয়েস্ট বডিসহ নিরাপদ কোয়েরি (v1.13+) |

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func getting(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"method": "GET"})
}

func posting(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"method": "POST"})
}

func putting(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"method": "PUT"})
}

func deleting(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"method": "DELETE"})
}

func patching(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"method": "PATCH"})
}

func head(c *gin.Context) {
	c.Status(http.StatusOK)
}

func options(c *gin.Context) {
	c.Status(http.StatusOK)
}

func main() {
	// Creates a gin router with default middleware:
	// logger and recovery (crash-free) middleware
	router := gin.Default()

	router.GET("/someGet", getting)
	router.POST("/somePost", posting)
	router.PUT("/somePut", putting)
	router.DELETE("/someDelete", deleting)
	router.PATCH("/somePatch", patching)
	router.HEAD("/someHead", head)
	router.OPTIONS("/someOptions", options)

	// By default it serves on :8080 unless a
	// PORT environment variable was defined.
	router.Run()
	// router.Run(":3000") for a hard coded port
}
```

### curl দিয়ে টেস্টিং

সার্ভার চালু হলে প্রতিটি এন্ডপয়েন্ট পরীক্ষা করতে পারেন:

```sh
# GET request
curl -X GET http://localhost:8080/someGet

# POST request
curl -X POST http://localhost:8080/somePost

# PUT request
curl -X PUT http://localhost:8080/somePut

# DELETE request
curl -X DELETE http://localhost:8080/someDelete

# PATCH request
curl -X PATCH http://localhost:8080/somePatch

# HEAD request (returns headers only, no body)
curl -I http://localhost:8080/someHead

# OPTIONS request
curl -X OPTIONS http://localhost:8080/someOptions
```

## আরও দেখুন

- [পাথের প্যারামিটার](/bn/docs/routing/param-in-path/)
- [রাউট গ্রুপ করা](/bn/docs/routing/grouping-routes/)
- [কোয়েরি স্ট্রিং প্যারামিটার](/bn/docs/routing/querystring-param/)
- [QUERY মেথড ব্যবহার করা](/bn/docs/routing/query-method/)
