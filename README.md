# Viral Explorer - 바이럴 탐색기

소셜 미디어 바이럴 콘텐츠를 수집, 분석하고 AI 기반 인사이트를 제공하는 마이크로서비스 플랫폼입니다.

## 기술 스택

- **Runtime**: Node.js + TypeScript
- **Database**: MongoDB 7
- **Architecture**: Microservices + API Gateway
- **AI**: OpenAI API
- **Infrastructure**: Docker / Docker Compose
- **Authentication**: JWT (Access + Refresh Token)

## 아키텍처

전체 시스템 아키텍처에 대한 상세 설명은 [docs/architecture.md](docs/architecture.md)를 참고하세요.

## 서비스 목록

| 서비스 | 포트 | 설명 |
|---|---|---|
| Gateway | 8000 | API Gateway, 라우팅 및 인증 프록시 |
| Auth Service | 8001 | 회원가입, 로그인, 토큰 관리 |
| Video Analysis Service | 8002 | 영상 콘텐츠 수집 및 분석 |
| Post Analysis Service | 8003 | 게시글 콘텐츠 수집 및 분석 |
| AI Query Service | 8004 | AI 기반 질의 및 인사이트 생성 |
| Admin Service | 8005 | 관리자 대시보드 및 시스템 관리 |

## 로컬 실행

### 사전 준비

- Docker 및 Docker Compose 설치
- OpenAI API 키 발급

### 실행 방법

1. 환경 변수 파일을 생성합니다.

```bash
cp .env.example .env
```

2. `.env` 파일을 열어 실제 값으로 수정합니다.

3. 전체 서비스를 실행합니다.

```bash
docker-compose up --build
```

4. 서비스 중지는 다음 명령어를 사용합니다.

```bash
docker-compose down
```

## 프로젝트 구조

```
viral-explorer/
├── gateway/                    # API Gateway (8000)
├── auth-service/               # 인증 서비스 (8001)
├── video-analysis-service/     # 영상 분석 서비스 (8002)
├── post-analysis-service/      # 게시글 분석 서비스 (8003)
├── ai-query-service/           # AI 질의 서비스 (8004)
├── admin-service/              # 관리자 서비스 (8005)
├── docs/                       # 문서
│   └── architecture.md
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```
