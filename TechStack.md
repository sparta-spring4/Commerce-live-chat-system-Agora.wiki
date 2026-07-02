# 기술 스택

## Backend

- Java 21
- Spring Boot
- Spring Security
- JPA
- QueryDSL
- WebSocket/STOMP

## Frontend

- React 19, Vite
- React Router
- React Bootstrap
- Axios
- `@stomp/stompjs`(+ SockJS)

## Database / Infra

- MySQL(운영, AWS RDS) / H2(로컬·테스트)
- Redis
- Docker, Docker Compose
- AWS(EC2, RDS, S3)
- GitHub Actions(CI/CD)

## 배포 환경

- 운영 환경은 AWS EC2 1대에서 `backend` / `frontend` / `redis` / `migrate` 컨테이너를 Docker Compose로 실행합니다. MySQL은 컨테이너가 아니라 별도 AWS RDS를 사용합니다.
- `frontend` 컨테이너의 Nginx가 정적 파일을 서빙하면서 `/api`, `/ws`, `/uploads`를 내부 `backend:8080`으로 리버스 프록시합니다.
- 업로드 이미지는 `STORAGE_TYPE` 환경변수로 저장소를 전환합니다. 운영은 `STORAGE_TYPE=s3`(AWS S3), 로컬 실행은 `STORAGE_TYPE=local`(디스크 `uploads` 디렉터리)을 사용합니다.
- 운영 프로파일은 `docker`이며 `ddl-auto: validate`로 동작하고, 스키마 마이그레이션은 애플리케이션이 아니라 별도 `migrate` 컨테이너(Flyway)가 담당합니다.
- `dev` 브랜치에 push되면 GitHub Actions CD([`.github/workflows/deploy.yml`](https://github.com/sparta-spring4/Commerce-live-chat-system-Agora/blob/dev/.github/workflows/deploy.yml))가 EC2에 SSH 접속해 `git fetch` + `reset --hard`로 최신 코드를 반영한 뒤 `docker compose up -d --build`로 재빌드·재배포합니다.

## Payment

- PortOne
- PG 결제 사전 등록
- 결제 단건 조회 기반 검증
- PG 웹훅 수신

## Test / Documentation

- JUnit
- Spring Boot Test
- 동시성 테스트: ExecutorService, CyclicBarrier
- GitHub Wiki
- README
