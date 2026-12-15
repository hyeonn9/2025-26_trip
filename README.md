# 🧭 Travel Scheduler & Recommender
![Thumbnail](docs/Thumbnail.png)
> 4인 캡스톤으로 서비스를 개발하고, 이후 배포 인프라를 다시 구축했습니다. 
> 이 저장소는 팀 프로젝트 원본을 Fork하여 진행한 것입니다.

## 한눈에 보기

| | **서비스 개발** | **인프라 재구축** |
|---|---|---|
| 시기 | 2025.1 ~ 2025.5.30 (약 4개월) | 2026.11.4 ~ 2026.12.9 (약 5주) |
| 인원 | 4인 팀 | 개인 |
| 내 역할 | Backend API · DB 설계/구축, EC2 배포 | 설계 · 구축 · CI 자동화 / 수동배포 · 트러블슈팅 |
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
| 김기환 | Fullstack | [gihwan1112](https://github.com/gihwan1112) |
| 강연수 | UX / UI / Frontend | [mamemomif](https://github.com/mamemomif) |

---

## 인프라 재구축 (2026, 개인)

> 기존 EC2 환경에서 직접 실행하던 서비스를 Docker 기반으로 재구성하고, 반복적인 Docker 이미지 빌드 및 ECR 업로드 과정을 자동화했습니다.

### 핵심 요약

- **컨테이너 구성**: **Frontend와 Backend를 각각 실행·관리하던 기존 방식의 번거로움을 개선하기 위해** Docker Compose를 도입했습니다. 두 서비스를 별도 컨테이너로 분리하고 하나의 설정으로 실행 및 관리하도록 구성했습니다.
- **HTTPS**: **사용자와 서버 간 통신의 데이터 노출 위험을 줄이기 위해** Host Nginx에 Let's Encrypt 인증서를 적용했습니다. HTTP 요청은 HTTPS로 리다이렉트하도록 구성했습니다.
- **CI 자동화**: **Docker 이미지 빌드 및 ECR 업로드를 수동으로 반복하던 과정을 없애고자** GitHub Actions로 자동화했습니다. 코드 Push 시 지정된 경로의 변경을 감지해 이미지를 빌드하고 ECR에 업로드하도록 구성했습니다.
- **AWS 인증 및 권한 관리**: GitHub Actions의 OIDC 인증을 통해 **장기 Access Key 없이 임시 자격 증명을 발급받도록** 구성했습니다. Frontend·Backend 이미지 Push용 Role과 EC2 이미지 Pull용 Role을 분리하고, GitHub Actions용 Trust Policy에는 저장소와 main 브랜치 조건을 적용했습니다.
- **현재 운영 범위**: 이미지 빌드 및 ECR 업로드까지 자동화했으며, EC2에서 이미지를 Pull하고 컨테이너를 재시작하는 과정은 수동으로 진행합니다.

### 서비스 구조
![재구축구조도](docs/Archi1.png)

- 외부 요청: EC2 Host Nginx가 443번 포트에서 HTTPS 요청을 수신하고 SSL/TLS를 종료합니다.
- Frontend 연결: Host Nginx가 127.0.0.1:8081로 요청을 전달하며, 해당 포트는 Frontend 컨테이너의 80번 포트와 연결됩니다.
- Backend 연결: Frontend Nginx가 API 요청을 Docker Compose 내부 네트워크의 Backend 서비스(backend:8080)로 전달합니다.
- DB 연결: Backend는 Prisma를 통해 외부 Supabase PostgreSQL에 연결합니다.
- 접근 제어: Backend 컨테이너는 호스트에 별도 포트를 공개하지 않아 **외부에서 직접 접근할 수 없도록** 구성했습니다.

### 배포 파이프라인
![배포구조도](docs/Archi2.png)

1. **Workflow 실행:** GitHub `main` 브랜치에 Push된 변경사항을 감지합니다. Frontend와 Backend Workflow는 각각 지정된 경로 및 공통 package 파일의 변경을 기준으로 독립적으로 실행됩니다.
2. **AWS 인증:** GitHub Actions가 OIDC 토큰을 발급하고, AWS STS가 IAM Role의 Trust Policy 조건을 검증한 뒤 임시 자격 증명을 발급합니다.
3. **이미지 빌드 및 업로드:** ECR에 로그인한 후 Docker 이미지를 빌드하고, 커밋 SHA 및 `latest` 태그로 저장소에 Push합니다.
4. **EC2 배포:** EC2에서 ECR 이미지를 Pull한 뒤 `docker compose up -d`를 실행해 컨테이너를 갱신합니다. 현재 이 단계는 수동으로 진행합니다.

### 트러블슈팅 기록

#### 1. Docker 이미지 빌드 중 ENOSPC 오류 | [Notion](https://app.notion.com/p/1-Docker-ENOSPC-41e39897470080e7a661db52890f9743)

- **현상:** Docker 이미지 빌드 과정에서 디스크 공간 부족으로 ENOSPC 오류가 발생했습니다.
- **원인 확인:** `df -h`를 통해 **EC2 루트 파일시스템의 사용량을 확인하고, EBS 볼륨 용량 부족을 원인**으로 판단했습니다.
- **해결:** EBS 볼륨을 8GB에서 15GB로 확장한 뒤 `growpart`와 `resize2fs`를 사용해 파티션 및 파일시스템 크기를 확장했습니다.
- **결과:** 추가 디스크 공간을 확보해 Docker 이미지 빌드를 진행할 수 있도록 환경을 개선했습니다.

#### 2. GitHub Actions OIDC 인증 오류 | [Notion](https://app.notion.com/p/1-CI-Actions-OIDC-42f398974700806fa125c6edce38b06f)

- **현상:** GitHub Actions에서 AWS IAM Role을 사용하려 할 때 AssumeRoleWithWebIdentity 단계에서 권한 오류가 발생했습니다.
- **원인 확인:** IAM Role의 **Trust Policy에 설정된 `sub` 조건과 실제 GitHub OIDC 토큰의 Subject 형식이 일치하지 않는** 것을 확인했습니다.
- **해결:** GitHub 저장소의 Owner ID 및 Repository ID를 확인하고, 변경된 Subject 형식에 맞게 Trust Policy 조건을 수정했습니다.
- **결과:** GitHub Actions에서 OIDC를 통한 임시 자격 증명 발급 및 ECR 접근이 정상적으로 이루어졌습니다.

#### 3. GitHub Actions 빌드 후 Frontend 환경변수 누락 | [Notion](https://app.notion.com/p/2-CD-frontend-api-430398974700803db268ea191dba3802)

- **현상:** EC2에서 직접 빌드했을 때 정상적으로 동작하던 카카오맵 및 날씨 API가 GitHub Actions를 통한 이미지 배포 후 정상적으로 동작하지 않았습니다.
- **원인 확인:** **Frontend `.env` 파일이 `.gitignore`에 의해 GitHub 저장소에서 제외**되어 Actions의 빌드 환경에 존재하지 않았고, 그 결과 빌드된 JavaScript에 환경변수가 `undefined`로 포함된 것을 확인했습니다.
- **해결:** GitHub Secrets에 환경변수를 등록하고 Docker Build Args와 Dockerfile의 `ARG` 및 `ENV`를 통해 React 빌드 시점에 값을 전달하도록 수정했습니다.
- **결과:** 배포된 Frontend에서 환경변수가 정상적으로 적용되는 것을 확인했습니다.
 
### 한계와 개선 계획
 
| 한계 | 개선 계획 |
|---|---|
| EC2 반영 수동 | Actions 마지막 단계에 SSM Run Command 추가 |
| 단일 EC2 | ALB + EC2 2대, 헬스 체크 |
| 디스크 사용률 등 OS 지표 모니터링·알림 없음 | CloudWatch Agent + SNS 임계치 알림 |
| 프론트 API 키가 JS 번들에 포함 | 카카오 REST·날씨 호출은 백엔드 프록시로 이전, 카카오 JS 키는 도메인 제한 |
| 도메인 특정 창에서 새로고침 시 json이 노출 | API 요청에 /api 접두사를 적용하고, Frontend Nginx 설정에서 /api/ 요청만 Backend로 프록시하도록 경로 분리 |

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