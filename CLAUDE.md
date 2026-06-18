# Viral Explorer

## Project Overview
바이럴 탐색기 - YouTube/Instagram/TikTok/웹페이지 콘텐츠 분석 및 AI 질의 서비스.
MSA 아키텍처, 모노레포 구성.

## Architecture
- 6개 서비스: gateway(8000), auth(8001), video-analysis(8002), post-analysis(8003), ai-query(8004), admin(8005)
- 서비스 간 동기 REST 통신
- MongoDB (서비스별 DB 분리: viral_auth, viral_video, viral_post, viral_ai, viral_admin)
- 상세 아키텍처: docs/architecture.md

## Tech Stack
- TypeScript + Express.js (모든 서비스)
- MongoDB + Mongoose
- OpenAI API (LLM)
- zod (validation)
- Docker + Docker Compose

## Project Structure
- gateway/ - API Gateway (JWT 검증, 라우팅)
- services/{name}/ - 각 마이크로서비스
- packages/common/ - 공유 타입, 에러 클래스
- docs/ - 아키텍처 문서, 배포 가이드

## Conventions
- 각 서비스는 독립적 package.json, Dockerfile 보유
- 서비스 내부 구조: src/{routes, controllers, services, models, config, clients}
- 서비스 간 통신은 Docker 내부 네트워크 (http://{service-name}:{port})
- Gateway에서 JWT 검증 후 x-user-id, x-user-role 헤더로 전달
- Admin API는 role 체크 필수

## Development
- 전체 실행: docker compose up -d
- 특정 서비스만 재빌드: docker compose up -d --build {service-name}
- CI: .github/workflows/ci.yml (path filter로 변경된 서비스만 빌드)
