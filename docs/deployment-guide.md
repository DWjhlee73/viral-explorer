# 독립 빌드/배포 가이드

## 로컬 개발

### 전체 실행

```bash
docker compose up -d
```

모든 서비스와 인프라(MongoDB 등)를 백그라운드로 실행합니다.

### 특정 서비스만 재빌드/재시작

```bash
docker compose up -d --build {service-name}
```

예시:

```bash
docker compose up -d --build auth-service
docker compose up -d --build video-analysis-service
```

변경한 서비스만 재빌드하고 재시작합니다. 나머지 서비스는 영향을 받지 않습니다.

### 로그 확인

```bash
docker compose logs -f {service-name}
```

예시:

```bash
docker compose logs -f gateway
docker compose logs -f auth-service
```

`-f` 플래그로 실시간 로그 스트리밍이 가능합니다.

---

## 독립 빌드 전략

### 서비스별 독립 구성

각 서비스는 독립적인 `package.json`과 `Dockerfile`을 보유합니다.

```
services/auth-service/
  ├── package.json
  ├── package-lock.json
  ├── Dockerfile
  └── src/
```

이 구조 덕분에 서비스별로 독립적인 빌드, 테스트, 배포가 가능합니다.

### Docker 레이어 캐싱

Dockerfile에서 레이어 캐싱을 최대한 활용하려면, 의존성 설치와 소스 코드 복사를 분리해야 합니다.

```dockerfile
FROM node:20-alpine

WORKDIR /app

# 1단계: package.json만 먼저 복사
COPY package.json package-lock.json ./

# 2단계: 의존성 설치 (package.json이 변경되지 않으면 캐시 사용)
RUN npm ci

# 3단계: 소스 코드 복사 (소스 변경 시에도 npm ci 캐시 유지)
COPY . .

RUN npm run build

CMD ["node", "dist/index.js"]
```

**핵심 원리:**
- `package.json`이 변경되지 않으면 `npm ci` 레이어가 캐시에서 재사용됩니다.
- 소스 코드만 변경된 경우 의존성 설치를 건너뛰어 빌드 시간이 크게 단축됩니다.

### 변경된 서비스만 빌드

```bash
docker compose build auth-service
docker compose build video-analysis-service
```

전체 빌드 대신 변경된 서비스만 빌드하면 시간과 리소스를 절약할 수 있습니다.

---

## CI/CD (GitHub Actions)

### 서비스별 워크플로우 분리

`.github/workflows/ci.yml`에서 `dorny/paths-filter`를 사용하여 변경된 파일 경로를 감지하고, 변경된 서비스만 빌드합니다.

### Path Filter로 변경된 서비스만 트리거

각 서비스는 자신의 디렉토리와 `packages/common/` 변경을 감시합니다.
`packages/common`이 변경되면 이에 의존하는 모든 서비스의 빌드가 트리거됩니다.

```yaml
filters: |
  gateway:
    - 'gateway/**'
    - 'packages/common/**'
  auth:
    - 'services/auth-service/**'
    - 'packages/common/**'
  video:
    - 'services/video-analysis-service/**'
    - 'packages/common/**'
```

### 예시 워크플로우 (build + push to registry + deploy)

```yaml
name: Deploy Service

on:
  push:
    branches: [main]

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      auth: ${{ steps.changes.outputs.auth }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v3
        id: changes
        with:
          filters: |
            auth:
              - 'services/auth-service/**'
              - 'packages/common/**'

  build-and-deploy-auth:
    needs: detect-changes
    if: needs.detect-changes.outputs.auth == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # Build
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: services/auth-service/package-lock.json
      - run: cd services/auth-service && npm ci && npm run build

      # Push to Registry
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          context: services/auth-service
          push: true
          tags: ghcr.io/${{ github.repository }}/auth-service:${{ github.sha }}

      # Deploy (예시: SSH로 서버에 배포)
      - name: Deploy
        run: |
          echo "Deploying auth-service..."
          # ssh user@server "docker pull ghcr.io/repo/auth-service:${{ github.sha }} && docker compose up -d auth-service"
```

### packages/common 변경 시 의존 서비스 전체 트리거

각 서비스의 path filter에 `packages/common/**`을 포함시키면, common 패키지 변경 시 해당 서비스의 빌드가 자동으로 트리거됩니다.

```yaml
auth:
  - 'services/auth-service/**'
  - 'packages/common/**'    # common 변경 시에도 auth 빌드 트리거
```

모든 서비스가 `packages/common/**`을 감시하므로, common 변경 시 전체 서비스가 재빌드됩니다.

---

## 배포

### 개별 서비스 배포

```bash
docker compose up -d --build {service-name}
```

변경된 서비스만 재빌드하고 재시작합니다. 나머지 서비스는 중단 없이 계속 실행됩니다.

```bash
# auth-service만 배포 (나머지 무중단)
docker compose up -d --build auth-service

# 여러 서비스 동시 배포
docker compose up -d --build auth-service video-analysis-service
```

### 전체 배포

```bash
docker compose up -d --build
```

모든 서비스를 재빌드하고 재시작합니다.

### 프로덕션 팁

#### docker-compose.prod.yml 오버라이드

개발/프로덕션 환경을 분리하려면 오버라이드 파일을 사용합니다.

```bash
# 프로덕션 환경 실행
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

`docker-compose.prod.yml` 예시:

```yaml
services:
  auth-service:
    restart: always
    environment:
      - NODE_ENV=production
    deploy:
      resources:
        limits:
          memory: 512M
```

#### 이미지 레지스트리 사용

프로덕션에서는 빌드된 이미지를 레지스트리(GHCR, Docker Hub, ECR 등)에 푸시하고, 서버에서는 이미지를 풀받아 실행하는 방식을 권장합니다.

```bash
# 빌드 및 푸시
docker build -t ghcr.io/your-org/auth-service:v1.0.0 services/auth-service/
docker push ghcr.io/your-org/auth-service:v1.0.0

# 서버에서 풀 및 실행
docker pull ghcr.io/your-org/auth-service:v1.0.0
docker compose up -d auth-service
```

이렇게 하면 서버에서 빌드할 필요 없이 검증된 이미지를 바로 배포할 수 있습니다.
