---
title: "Gin 1.13.0 발표: HTTP QUERY 지원, 더 안전한 기본값, 버그 수정 등"
linkTitle: "Gin 1.13.0 릴리스 공지"
lastUpdated: 2026-12-26
---

## Gin v1.13.0 출시

Gin v1.13.0 출시를 알려드립니다. 이번 릴리스는 새로운 HTTP `QUERY` 메서드를 지원하고, 더 안전한 서버 타임아웃을 기본으로 적용하며, 라우팅과 바인딩의 여러 panic을 포함한 많은 버그를 수정했습니다.

### 업그레이드 전 확인 사항

대부분의 애플리케이션은 코드 변경 없이 업그레이드할 수 있지만, 먼저 다음 네 가지를 확인하세요.

- **Go 1.26 이상 필요:** 이제 Gin에는 Go **1.26** 이상이 필요합니다.
- **기본 헤더 읽기 타임아웃:** `Run`, `RunTLS`, `RunUnix`, `RunFd`, `RunListener`로 시작한 서버는 이제 요청 헤더를 읽는 시간을 10초로 제한합니다. `Engine.ReadHeaderTimeout`으로 제한을 변경할 수 있습니다. 0으로 설정해도 기본값이 유지되므로, 비활성화하려면 직접 만든 `http.Server`를 사용하세요.
- **`Any`에 `QUERY` 포함:** `RouterGroup.Any`는 이제 `QUERY` 메서드도 등록합니다. 같은 경로에 `QUERY`를 따로 등록했다면 라우트 중복으로 인해 시작 시 panic이 발생합니다.
- **`c.Errors`에 복구된 panic 기록:** 기본 복구 핸들러는 이제 복구된 panic을 `c.Errors`에 추가합니다. `c.Errors`를 기록하거나 보고하는 미들웨어에 이러한 항목이 나타나기 시작합니다.

### 주요 기능

- **HTTP QUERY 메서드:** RFC 10008에 정의된 `QUERY` 메서드를 지원합니다. 클라이언트는 쿼리 매개변수를 요청 본문에 담아 보낼 수 있습니다([#4806](https://github.com/gin-gonic/gin/pull/4806), [#4830](https://github.com/gin-gonic/gin/pull/4830), [#4878](https://github.com/gin-gonic/gin/pull/4878)). 폼 바인딩과 `PostForm`은 `POST`와 동일하게 `QUERY`의 urlencoded 본문을 읽습니다([#4997](https://github.com/gin-gonic/gin/pull/4997)).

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

- **요청 스킴 확인:** `c.Scheme()`은 `http` 또는 `https`를 반환하며, 리버스 프록시 뒤에서도 사용할 수 있습니다([#4655](https://github.com/gin-gonic/gin/pull/4655)). 전달된 헤더는 신뢰할 수 있는 프록시나 Unix 소켓에서 온 요청에만 사용됩니다([#5024](https://github.com/gin-gonic/gin/pull/5024)). Gin은 기본적으로 모든 프록시를 신뢰하므로, 결과를 활용하기 전에 `SetTrustedProxies`를 설정하세요.

- **PDF 렌더링:** `c.PDF()`는 올바른 콘텐츠 타입으로 PDF 데이터를 작성합니다([#4491](https://github.com/gin-gonic/gin/pull/4491)).

### 성능 및 개선 사항

- **더 가벼워진 로거:** 기본 로거가 `fmt.Sprintf` 없이 각 줄을 구성하고([#4925](https://github.com/gin-gonic/gin/pull/4925)) `io.WriteString`으로 기록합니다([#4652](https://github.com/gin-gonic/gin/pull/4652)).
- **최신 Go 관용구:** 코드베이스에 Go 1.26의 언어 및 라이브러리 기능을 적용했습니다([#5015](https://github.com/gin-gonic/gin/pull/5015)).

### 버그 수정

**서버와 라우팅**

- **느린 헤더 전송 방어:** 기본 `ReadHeaderTimeout`은 Slowloris 유형의 공격을 막는 데 도움이 됩니다([#4800](https://github.com/gin-gonic/gin/pull/4800), [#4950](https://github.com/gin-gonic/gin/pull/4950)).
- **라우터 panic:** 라우터의 skipped-nodes 스택 오버플로로 발생하던 panic을 수정했습니다([#4819](https://github.com/gin-gonic/gin/pull/4819), [#4852](https://github.com/gin-gonic/gin/pull/4852)).
- **신뢰할 수 있는 프록시:** `::ffff:192.0.2.1`과 같은 IPv4 매핑 주소는 이제 해당 호스트만 신뢰합니다([#5000](https://github.com/gin-gonic/gin/pull/5000)).

**바인딩**

- **자기 참조 구조체:** 자신을 참조하는 구조체를 바인딩해도 더 이상 스택 오버플로가 발생하지 않습니다([#4916](https://github.com/gin-gonic/gin/pull/4916)).
- **컬렉션 기본값:** 슬라이스와 배열에 대한 포인터에서도 세미콜론으로 구분된 기본값을 사용할 수 있습니다([#4837](https://github.com/gin-gonic/gin/pull/4837)).
- **BSON 유효성 검사:** BSON 바인딩이 이제 구조체 태그 유효성 검사를 실행합니다([#4985](https://github.com/gin-gonic/gin/pull/4985)).
- **누락된 값과 본문:** 맵 바인딩의 빈 값 슬라이스([#4984](https://github.com/gin-gonic/gin/pull/4984))와 `ShouldBindBodyWith`의 nil 요청 본문([#4841](https://github.com/gin-gonic/gin/pull/4841)) 관련 문제를 수정했습니다.

**Context와 렌더링**

- **더 완전한 Context 복사:** `Copy()`에 이제 `Errors`, `Accepted`, SameSite 모드가 포함되며([#4695](https://github.com/gin-gonic/gin/pull/4695), [#4961](https://github.com/gin-gonic/gin/pull/4961)), 잠금 상태에서 `Keys`를 읽습니다([#4854](https://github.com/gin-gonic/gin/pull/4854)).
- **파일 업로드:** `SaveUploadedFile`이 더 이상 기존 디렉터리의 권한을 변경하지 않습니다([#4702](https://github.com/gin-gonic/gin/pull/4702)).
- **파일 다운로드:** ASCII가 아닌 `FileAttachment` 파일 이름의 공백이 이제 `%20`으로 인코딩됩니다([#4951](https://github.com/gin-gonic/gin/pull/4951)).
- **AsciiJSON의 이모지:** `AsciiJSON`이 이모지를 비롯해 U+FFFF를 넘는 문자를 올바르게 이스케이프합니다([#4693](https://github.com/gin-gonic/gin/pull/4693)).
- **지원하지 않는 ResponseWriter:** 기반 writer가 지원하지 않아도 `Hijack`과 `CloseNotify`에서 더 이상 panic이 발생하지 않습니다([#4645](https://github.com/gin-gonic/gin/pull/4645)).

### 빌드, 의존성 및 CI 업데이트

- **보안 업데이트:** 알려진 취약점을 해결하기 위해 `golang.org/x/crypto`를 업데이트하고([#4832](https://github.com/gin-gonic/gin/pull/4832)), `golang.org/x/net`을 v0.64.0으로 업데이트했습니다([#4980](https://github.com/gin-gonic/gin/pull/4980)).
- **기타 의존성:** `quic-go`를 v0.60.0([#4713](https://github.com/gin-gonic/gin/pull/4713))으로, `validator`를 v10.30.3([#4707](https://github.com/gin-gonic/gin/pull/4707))으로 업데이트했습니다.

주요 변경 사항 전체는 [변경 로그](https://github.com/gin-gonic/gin/blob/v1.13.0/CHANGELOG.md)를 참고하세요.

---

문제를 보고하고, 변경 사항을 검토하고, 코드를 기여해 주신 모든 분께 감사드립니다.

Gin 1.13.0을 사용해 볼 준비가 되셨나요? `go get github.com/gin-gonic/gin@v1.13.0`을 실행하거나 [GitHub 릴리스 페이지](https://github.com/gin-gonic/gin/releases/tag/v1.13.0)를 확인하고 의견을 알려주세요!
