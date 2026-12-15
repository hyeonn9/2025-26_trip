# 🧭 Travel Scheduler & Recommender
![Thumbnail](docs/Thumbnail.png)
> 4인 캡스톤으로 서비스를 개발하고, 이후 배포 인프라를 다시 구축했습니다. 
> 이 저장소는 팀 프로젝트 원본을 Fork하여 진행한 것입니다.

## 한눈에 보기

| | **서비스 개발** | **인프라 재구축** |
|---|---|---|
| 시기 | 2025.1 ~ 2025.5.30 (약 4개월) | 2026.11.4 ~ 2026.12.9 (약 5주) |
| 인원 | 4인 팀 | 개인 |
| 내 역할 | Backend API · DB 설계/구축, EC2 배포 | 설계 · 구축 · CI/CD · 트러블슈팅 |
| 핵심 | Node.js/Express, Prisma, 소셜 로그인 + JWT, 외부 API 5종 | Docker, GitHub Actions(OIDC), AWS ECR, HTTPS |
| 기록 | [서비스 개발 노션](https://app.notion.com/p/18f23cf10993800fb257e761be862c2f) | [인프라 재구축 노션](https://app.notion.com/p/3c539897470080e8860ef5e10dbaf71d) |
 
---
## 서비스 개발 (2025, 4인 프로젝트)
여행 일정을 만들고 친구와 공유하며, AI에게 추천과 동선 피드백을 받을 수 있는 웹 서비스 ([시연 영상](https://youtu.be/KaoIwXgxQhs))

| 핵심 기능 | 설명 |
|---|---|
| AI 추천·피드백 | 여행지 추천 챗봇, 완성된 일정의 동선·방향성 점검 |
| 일정 구성 | 드래그 앤 드롭으로 일자·장소 편집 |
| 지도·날씨 통합 | Kakao Map, 날씨 정보, Street View 미리보기 |
| 지출 관리 | 항목별 지출 입력과 정산 |
| 기록·공유 | 여행 기록 게시, 친구 초대와 공동 편집 |

### 서비스 구조
![개발구조도](docs/architecture.png)

### 팀

| 이름 | 역할 | GitHub |
|---|---|---|
| 구정현 | Backend / DB / EC2 배포 | [hyeonn9](https://github.com/hyeonn9) |
| 오현석 | Backend | [reallies](https://github.com/reallies) |
| 김기환 | Fullstack (프론트–백엔드 연동) | [gihwan1112](https://github.com/gihwan1112) |
| 강연수 | UX / UI / Frontend | [mamemomif](https://github.com/mamemomif) |

---

## 인프라 재구축 (2026, 개인)

서비스를 **Docker · GitHub Actions(OIDC) · AWS ECR · EC2**로 다시 배포했습니다. 설계부터 CI/CD, 트러블슈팅까지 혼자 진행했습니다.

### 핵심 요약

- **컨테이너 구성**: Docker Compose로 Frontend(Nginx + React 빌드)와 Backend(Node.js/Express + Prisma)를 분리, DB는 외부 Supabase(PostgreSQL)
- **HTTPS**: OAuth 콜백을 위해 DuckDNS + Let's Encrypt(Certbot) 적용, Host Nginx에서 TLS 종료
- **장기 Access Key 없이 이미지 푸시**: GitHub Actions가 OIDC로 임시 자격증명을 받아 ECR에 이미지를 push (커밋 SHA 태그 + `latest`)
- **권한 분리**: Frontend / Backend push Role과 EC2 pull Role을 분리하고, Trust Policy를 특정 저장소의 `main` 브랜치로 제한
- **한계도 명시**: EC2 반영은 수동이며 롤백 검증은 하지 않았습니다. ([한계와 개선 계획](#한계와-개선-계획))

### 서비스 구조
![재구축구조도](docs/Archi1.png)
- Frontend 컨테이너는 `127.0.0.1:8081`에만 바인딩하고, Backend는 Compose 내부 네트워크로만 통신
- Security Group 인바운드: 22(My IP), 80(0.0.0.0/0, 인증서 발급 + HTTPS 리다이렉트), 443(0.0.0.0/0)

### 배포 파이프라인
![배포구조도](docs/Archi2.png)
 
1. `main`에 push → 해당 경로의 워크플로 실행 (`backend.yml`, `frontend.yml`)
2. GitHub OIDC 토큰으로 AWS STS에서 임시 자격증명 발급 (Trust Policy 검사)
3. ECR 로그인 후 이미지 빌드 → ECR에 push
4. EC2에서 수동 반영: `docker compose pull && docker compose up -d`

### 트러블슈팅 기록
 
| 문제 | 원인 → 해결 | 상세 |
|---|---|---|
| 빌드 중 `ENOSPC` | EBS 루트 볼륨 부족 → 8GB에서 15GB로 확장 후 `growpart`, `resize2fs` | [Notion](https://app.notion.com/p/1-Docker-ENOSPC-41e39897470080e7a661db52890f9743) |
| OIDC `sub` 불일치로 Role 거부 | 저장소 이름 변경 후 `sub`가 불변 ID 포함 형식으로 바뀜 → GitHub API로 ID 조회 후 Trust Policy 수정 | [Notion](https://app.notion.com/p/1-CI-Actions-OIDC-42f398974700806fa125c6edce38b06f) |
| 배포 후 카카오맵·날씨 미작동 | Actions 빌드에는 `.env`가 없어 환경변수가 `undefined` → Secrets + `--build-arg` + Dockerfile `ARG`/`ENV` | [Notion](https://app.notion.com/p/2-CD-frontend-api-430398974700803db268ea191dba3802) |
 
### 한계와 개선 계획
 
| 한계 | 개선 계획 |
|---|---|
| 프론트 API 키가 JS 번들에 포함 (Secrets는 저장·전달만 보호) | 카카오 REST·날씨 호출은 백엔드 프록시로 이전, 카카오 JS 키는 도메인 제한 |
| EC2 반영 수동 (배포 이력이 한곳에 남지 않음) | Actions 마지막 단계에 SSM Run Command 추가 |
| 단일 EC2 | ALB + EC2 2대, 헬스 체크 |
| 디스크 사용률 등 OS 지표 모니터링·알림 없음 | CloudWatch Agent + SNS 임계치 알림 |
| 롤백 절차 미검증 (SHA 태그는 남아 있음) | 이전 SHA 이미지로 롤백 테스트 |
 
---

## 기술 스택

| 구분 | 기술 |
|---|---|
| Part 1. 서비스 | Node.js, Express, Prisma, PostgreSQL (외부 DB: Supabase), React |
| Part 2. 인프라 | AWS EC2 · ECR · IAM · STS, Docker, Docker Compose, Nginx, Let's Encrypt(Certbot), GitHub Actions(OIDC) |

---


<details>
<summary>로컬 실행 방법</summary>
 
```bash
git clone https://github.com/hyeonn9/2025-26_trip
cd 2025-26_trip
# backend/.env, frontend/.env 를 먼저 생성
npm install
npm run build
npm run dev
```
 
- Frontend `localhost:3000`, Backend `localhost:8080`
- DB는 Supabase를 사용합니다.
 
</details>

---