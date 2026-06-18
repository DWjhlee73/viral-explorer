# Viral Explorer (바이럴 탐색기) - 아키텍처 문서

## 1. 개요

Viral Explorer는 YouTube, Instagram, TikTok, 웹페이지의 콘텐츠(리뷰, 댓글)를 수집 및 분석하고, 분석된 데이터를 기반으로 AI에 질의할 수 있는 MSA(Microservice Architecture) 기반 서비스입니다.

주요 기능:
- 멀티 플랫폼 콘텐츠 수집 및 분석 (YouTube, Instagram, TikTok, 웹)
- 자연어 처리 기반 요약, 키워드 추출, 감성 분석
- 분석 결과 기반 AI Q&A 대화
- 관리자용 프롬프트 관리 및 사용자 관리

---

## 2. 서비스 구성

| 서비스 | 포트 | 설명 |
|---|---|---|
| **gateway** | 8000 | API 라우팅, JWT 검증, Rate Limiting |
| **auth-service** | 8001 | 회원가입 / 로그인 / 토큰갱신 |
| **video-analysis-service** | 8002 | YouTube / TikTok 영상 분석 |
| **post-analysis-service** | 8003 | Instagram / 웹 게시글 분석 |
| **ai-query-service** | 8004 | AI Q&A, 대화 이력 관리 |
| **admin-service** | 8005 | 프롬프트 관리, 사용자 관리 |

---

## 3. 통신 패턴

### 동기 REST 통신

- 모든 서비스 간 통신은 **동기 REST API** 방식으로 이루어집니다.
- 클라이언트의 모든 요청은 **Gateway**를 경유하며, prefix 기반으로 적절한 서비스로 라우팅됩니다.
- Docker 내부 네트워크를 통해 서비스 간 직접 통신이 가능합니다.

### Gateway Prefix 라우팅 규칙

| Prefix | 대상 서비스 |
|---|---|
| `/api/auth/**` | auth-service |
| `/api/videos/**` | video-analysis-service |
| `/api/posts/**` | post-analysis-service |
| `/api/ai/**` | ai-query-service |
| `/api/admin/**` | admin-service |

### 서비스 통신 다이어그램

```
                          +-----------+
                          |  Client   |
                          +-----+-----+
                                |
                                v
                       +--------+--------+
                       |    Gateway      |
                       |   (Port 8000)   |
                       +--------+--------+
                                |
          +----------+----------+----------+----------+
          |          |          |          |          |
          v          v          v          v          v
     +----+----+ +--+---+ +---+---+ +---+---+ +---+---+
     |  auth   | | video| | post  | |  ai   | | admin |
     | service | | anal.| | anal. | | query | |service|
     | (8001)  | |(8002)| |(8003) | |(8004) | |(8005) |
     +----+----+ +--+---+ +---+---+ +---+---+ +---+---+
          |          |          |          |          |
          +----------+----------+----------+----------+
                                |
                         +------+------+
                         |   MongoDB   |
                         +-------------+
```

### 서비스 간 내부 통신

```
  ai-query-service ----> video-analysis-service  (분석 데이터 조회)
  ai-query-service ----> post-analysis-service   (분석 데이터 조회)
  ai-query-service ----> admin-service           (프롬프트 조회: /internal/prompts/:key)
  admin-service    ----> video-analysis-service   (분석 데이터 조회: /internal/analyses/:id)
  admin-service    ----> post-analysis-service    (분석 데이터 조회: /internal/analyses/:id)
```

---

## 4. 인증 흐름

### JWT 토큰 구조

| 토큰 | 만료 시간 | 용도 |
|---|---|---|
| **Access Token** | 15분 | API 요청 인증 |
| **Refresh Token** | 7일 | Access Token 갱신 |

### 인증 흐름

1. 사용자가 `/api/auth/login`으로 로그인 요청
2. auth-service가 자격 증명을 검증하고 Access Token + Refresh Token 발급
3. 클라이언트는 이후 요청마다 `Authorization: Bearer <accessToken>` 헤더를 포함
4. **Gateway에서 JWT 검증** 수행
5. 검증 성공 시, Gateway가 다음 헤더를 추가하여 내부 서비스로 전달:
   - `x-user-id`: 사용자 ID
   - `x-user-role`: 사용자 역할 (user / admin)
6. 내부 서비스는 해당 헤더를 신뢰하고 인가 처리 수행
7. Access Token 만료 시, 클라이언트가 `/api/auth/refresh`로 갱신 요청

```
Client                Gateway              auth-service
  |                      |                      |
  |-- Login ------------>|--------------------->|
  |                      |<---- tokens ---------|
  |<---- tokens ---------|                      |
  |                      |                      |
  |-- Request + JWT ---->|                      |
  |                      |-- JWT 검증            |
  |                      |-- x-user-id 추가 -->  downstream service
  |                      |                      |
  |-- Refresh Token ---->|--------------------->|
  |                      |<---- new tokens -----|
  |<---- new tokens -----|                      |
```

---

## 5. 데이터베이스 설계

각 서비스는 **독립된 MongoDB 데이터베이스**를 사용하여 서비스 간 데이터 격리를 보장합니다.

### viral_auth

**users** 컬렉션

| 필드 | 타입 | 설명 |
|---|---|---|
| email | String | 이메일 (unique) |
| passwordHash | String | 암호화된 비밀번호 |
| nickname | String | 닉네임 |
| role | String | 역할 (user / admin) |
| refreshToken | String | 리프레시 토큰 |
| createdAt | Date | 생성일 |
| updatedAt | Date | 수정일 |

### viral_video

**video_analyses** 컬렉션

| 필드 | 타입 | 설명 |
|---|---|---|
| userId | ObjectId | 요청 사용자 ID |
| sourceUrl | String | 원본 URL |
| platform | String | 플랫폼 (youtube / tiktok) |
| title | String | 영상 제목 |
| channelName | String | 채널명 |
| transcript | String | 자막/스크립트 |
| summary | String | AI 요약 |
| keywords | [String] | 추출된 키워드 |
| sentiment | Object | 감성 분석 결과 |
| status | String | 분석 상태 (pending / completed / failed) |
| createdAt | Date | 생성일 |
| updatedAt | Date | 수정일 |

### viral_post

**post_analyses** 컬렉션

| 필드 | 타입 | 설명 |
|---|---|---|
| userId | ObjectId | 요청 사용자 ID |
| sourceUrl | String | 원본 URL |
| platform | String | 플랫폼 (instagram / web) |
| title | String | 게시글 제목 |
| author | String | 작성자 |
| content | String | 본문 내용 |
| summary | String | AI 요약 |
| keywords | [String] | 추출된 키워드 |
| sentiment | Object | 감성 분석 결과 |
| status | String | 분석 상태 (pending / completed / failed) |
| createdAt | Date | 생성일 |
| updatedAt | Date | 수정일 |

### viral_ai

**conversations** 컬렉션

| 필드 | 타입 | 설명 |
|---|---|---|
| userId | ObjectId | 사용자 ID |
| analysisId | ObjectId | 연결된 분석 ID |
| analysisType | String | 분석 유형 (video / post) |
| messages | Array | 대화 메시지 목록 `[{ role, content, timestamp }]` |
| createdAt | Date | 생성일 |
| updatedAt | Date | 수정일 |

**analysis_cache** 컬렉션

| 필드 | 타입 | 설명 |
|---|---|---|
| analysisId | ObjectId | 분석 ID |
| analysisType | String | 분석 유형 |
| cachedData | Object | 캐싱된 분석 데이터 |
| expiresAt | Date | 만료일 |

### viral_admin

**prompts** 컬렉션

| 필드 | 타입 | 설명 |
|---|---|---|
| key | String | 프롬프트 식별 키 (unique) |
| name | String | 프롬프트 이름 |
| template | String | 프롬프트 템플릿 |
| version | Number | 버전 |
| isActive | Boolean | 활성 여부 |
| createdAt | Date | 생성일 |
| updatedAt | Date | 수정일 |

**prompt_history** 컬렉션

| 필드 | 타입 | 설명 |
|---|---|---|
| promptId | ObjectId | 프롬프트 ID |
| template | String | 이전 템플릿 |
| version | Number | 이전 버전 |
| changedBy | ObjectId | 변경한 관리자 ID |
| changedAt | Date | 변경일 |

---

## 6. API 엔드포인트

### Auth Service (`/api/auth`)

| Method | Endpoint | 설명 | 인증 |
|---|---|---|---|
| POST | `/api/auth/signup` | 회원가입 | X |
| POST | `/api/auth/login` | 로그인 | X |
| POST | `/api/auth/refresh` | 토큰 갱신 | X |
| POST | `/api/auth/logout` | 로그아웃 | O |
| GET | `/api/auth/me` | 내 정보 조회 | O |

### Video Analysis Service (`/api/videos`)

| Method | Endpoint | 설명 | 인증 |
|---|---|---|---|
| POST | `/api/videos/analyze` | 영상 분석 요청 | O |
| GET | `/api/videos` | 분석 목록 조회 | O |
| GET | `/api/videos/:id` | 분석 상세 조회 | O |
| DELETE | `/api/videos/:id` | 분석 삭제 | O |

### Post Analysis Service (`/api/posts`)

| Method | Endpoint | 설명 | 인증 |
|---|---|---|---|
| POST | `/api/posts/analyze` | 게시글 분석 요청 | O |
| GET | `/api/posts` | 분석 목록 조회 | O |
| GET | `/api/posts/:id` | 분석 상세 조회 | O |
| DELETE | `/api/posts/:id` | 분석 삭제 | O |

### AI Query Service (`/api/ai`)

| Method | Endpoint | 설명 | 인증 |
|---|---|---|---|
| POST | `/api/ai/query` | AI 질의 | O |
| GET | `/api/ai/conversations` | 대화 목록 조회 | O |
| GET | `/api/ai/conversations/:id` | 대화 상세 조회 | O |
| DELETE | `/api/ai/conversations/:id` | 대화 삭제 | O |

### Admin Service (`/api/admin`)

| Method | Endpoint | 설명 | 인증 |
|---|---|---|---|
| GET | `/api/admin/prompts` | 프롬프트 목록 조회 | O (admin) |
| POST | `/api/admin/prompts` | 프롬프트 생성 | O (admin) |
| GET | `/api/admin/prompts/:id` | 프롬프트 상세 조회 | O (admin) |
| PUT | `/api/admin/prompts/:id` | 프롬프트 수정 | O (admin) |
| DELETE | `/api/admin/prompts/:id` | 프롬프트 삭제 | O (admin) |
| GET | `/api/admin/prompts/:id/history` | 프롬프트 변경 이력 | O (admin) |
| GET | `/api/admin/users` | 사용자 목록 조회 | O (admin) |
| PUT | `/api/admin/users/:id` | 사용자 정보 수정 | O (admin) |
| GET | `/api/admin/stats` | 통계 조회 | O (admin) |

### Internal API (서비스 간 내부 통신)

| Method | Endpoint | 대상 서비스 | 설명 |
|---|---|---|---|
| GET | `/internal/prompts/:key` | admin-service | 프롬프트 조회 (key 기반) |
| GET | `/internal/analyses/:id` | video/post-analysis-service | 분석 데이터 조회 |

> Internal API는 Gateway를 경유하지 않으며, Docker 내부 네트워크에서만 접근 가능합니다.

---

## 7. 기술 스택

| 분류 | 기술 |
|---|---|
| **언어** | TypeScript |
| **프레임워크** | Express.js |
| **데이터베이스** | MongoDB + Mongoose |
| **AI** | OpenAI API |
| **유효성 검증** | zod |
| **웹 스크래핑** | cheerio, puppeteer |
| **영상 처리** | yt-dlp |
| **인증** | bcrypt + jsonwebtoken |
| **컨테이너** | Docker, Docker Compose |

---

## 8. 데이터 흐름 예시

### YouTube 영상 분석 후 AI 질의 흐름

```
[클라이언트] --> [Gateway] --> [video-analysis-service] --> [MongoDB]
                                     |
                                     +--> [OpenAI API]
```

**단계별 흐름:**

1. 클라이언트가 YouTube URL과 함께 `POST /api/videos/analyze` 요청
2. Gateway에서 JWT 검증 후, `x-user-id` / `x-user-role` 헤더를 추가하여 video-analysis-service로 전달
3. video-analysis-service가 분석 레코드를 `pending` 상태로 생성
4. yt-dlp를 사용하여 영상 메타데이터 및 자막(transcript) 추출
5. OpenAI API를 호출하여 요약, 키워드 추출, 감성 분석 수행
6. 분석 결과를 MongoDB(viral_video)에 저장하고 상태를 `completed`로 변경
7. 클라이언트에 분석 완료 응답 반환

```
[클라이언트] --> [Gateway] --> [ai-query-service] --> [admin-service]
                                     |                    |
                                     |              (프롬프트 조회)
                                     |
                                     +--> [video-analysis-service]
                                     |         (분석 데이터 조회)
                                     |
                                     +--> [OpenAI API]
                                     |     (AI 응답 생성)
                                     |
                                     +--> [MongoDB: viral_ai]
                                            (대화 이력 저장)
```

8. 클라이언트가 분석 ID와 질문을 포함하여 `POST /api/ai/query` 요청
9. ai-query-service가 admin-service에서 프롬프트 템플릿 조회 (`/internal/prompts/:key`)
10. video-analysis-service에서 분석 데이터 조회 (`/internal/analyses/:id`)
11. 프롬프트 + 분석 데이터 + 사용자 질문을 조합하여 OpenAI API 호출
12. AI 응답을 대화 이력에 저장 (viral_ai.conversations)
13. 클라이언트에 AI 응답 반환

---

## 9. 구현 순서

### Phase 1: 기반 구축
- 프로젝트 구조 설정 (모노레포 또는 멀티레포)
- Docker Compose 환경 구성
- Gateway 기본 라우팅 설정
- 공통 모듈 (에러 처리, 로깅, 응답 포맷)

### Phase 2: 인증 서비스
- auth-service 구현 (회원가입, 로그인, 토큰 갱신, 로그아웃)
- Gateway JWT 검증 미들웨어
- Rate Limiting 설정

### Phase 3: 영상 분석 서비스
- video-analysis-service 구현
- YouTube 자막 추출 (yt-dlp 연동)
- TikTok 콘텐츠 수집
- OpenAI API 연동 (요약, 키워드, 감성 분석)

### Phase 4: 게시글 분석 서비스
- post-analysis-service 구현
- Instagram 게시글 수집
- 웹페이지 스크래핑 (cheerio / puppeteer)
- 분석 파이프라인 구현

### Phase 5: AI 질의 서비스
- ai-query-service 구현
- 대화 이력 관리
- 프롬프트 기반 컨텍스트 구성
- Internal API 연동 (분석 데이터 + 프롬프트 조회)

### Phase 6: 관리자 서비스
- admin-service 구현
- 프롬프트 CRUD 및 버전 관리
- 사용자 관리
- 통계 API

### Phase 7: 안정화 및 배포
- 통합 테스트
- 에러 핸들링 고도화
- 로깅 및 모니터링
- 프로덕션 배포 (CI/CD 파이프라인)
