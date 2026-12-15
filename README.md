# 🧭 Travel Scheduler & Recommender
> AI 기반 여행 일정 추천 및 관리 · 공유 플랫폼

![Thumbnail](docs/Thumbnail.png)
4인 캡스톤으로 서비스를 개발하고(Part 1), 이후 배포 인프라를 혼자 다시 구축했습니다(Part 2).
이 저장소는 팀 프로젝트 원본을 Fork해 Part 2를 진행한 것입니다.

## 프로젝트 개요

> **여행 준비, SLAY와 함께면 충분해요.** 

| | **Part 1. 서비스 개발** | **Part 2. 인프라 재구축** |
|---|---|---|
| 시기 | 2025.1 ~ 2025.5.30 (약 4개월) | 2026.11.4 ~ 2026.12.9 (약 5주) |
| 인원 | 4인 팀 | 개인 |
| 내 역할 | Backend API · DB 설계/구축, EC2 배포 | 설계 · 구축 · CI/CD · 트러블슈팅 |
| 핵심 | Node.js/Express, Prisma, 소셜 로그인 + JWT, 외부 API 5종 | Docker, GitHub Actions(OIDC), AWS ECR, HTTPS |
| 기록 | [서비스 개발 노션](https://app.notion.com/p/18f23cf10993800fb257e761be862c2f) | [인프라 재구축 노션](https://app.notion.com/p/3c539897470080e8860ef5e10dbaf71d) |
 
---

---

## 핵심 요약

- **컨테이너 구성**: Docker Compose로 Frontend(Nginx + React 빌드)와 Backend(Node.js/Express + Prisma)를 분리, DB는 외부 Supabase(PostgreSQL)
- **HTTPS**: OAuth 콜백을 위해 DuckDNS + Let's Encrypt(Certbot) 적용, Host Nginx에서 TLS 종료
- **장기 Access Key 없이 이미지 푸시**: GitHub Actions가 OIDC로 임시 자격증명을 받아 ECR에 이미지를 push (커밋 SHA 태그 + `latest`)
- **권한 분리**: Frontend / Backend push Role과 EC2 pull Role을 분리하고, Trust Policy를 특정 저장소의 `main` 브랜치로 제한
- **한계도 명시**: EC2 반영은 수동이며 롤백 검증은 하지 않았습니다. ([한계와 개선 계획](#한계와-개선-계획))






## ✨ 기능 상세 (Features in Depth)

### 🧠 AI 여행지 추천 & 일정 피드백
- OpenAI 기반 대화형 챗봇으로 **여행지·장소 추천**과 **여행 정보 질의응답**을 제공합니다. (`/openai/search-places`, `/openai/travel-info`, 세션 관리 `/reset-session`)
- 완성된 일정에 대해 **AI가 동선·방향성을 점검하는 피드백**을 제공합니다. (`feedbackRoutes`, `FeedbackModal`)

### 📆 드래그 앤 드롭 일정 편성
- `Trip → Day → DayPlace → Place` 4단 구조로 여행 일정을 관리합니다.
- `@hello-pangea/dnd` 기반으로 **일자(Day) 재정렬**, **장소(Place) 재정렬**, **방문 시간 배정**을 드래그만으로 처리합니다. (`reorderDay`, `reorderPlace`, time 설정 API)

### 🗺️ 지도 · 거리뷰 · 날씨 통합
- Kakao Map으로 일정 내 장소를 지도에 시각화하고, **Google Street View**로 방문 전 장소를 미리 봅니다. (`KakaoMap`, `DetailKakaoMap`, `RecordKakaoMap`)
- OpenWeather·기상청 API를 연동해 여행지의 **기상 정보**를 함께 노출합니다. (`WeatherBox`)

### 👥 친구 & 동행 초대 (협업)
- 친구 **요청 / 수락 / 거절 / 검색** 기능과, 특정 여행에 친구를 **동행으로 초대**해 **일정을 공동 편집**하는 협업 기능을 제공합니다. (`friendshipRoutes`: `/request`, `/accept`, `/invite`, `/invite/accept` 등)
- `Friendship`, `TripInvitation` 모델과 `FriendshipStatus`·`InvitationStatus` 상태값으로 관계·초대 흐름을 관리합니다.

### 💸 경비 입력 & 1/N 정산
- 항목별 지출을 입력하고(`/schedule/expense/create`), 여행별 지출 내역 조회와 **자동 정산(`/settle`)**을 지원합니다. (`SettleUpModal`, `ExpenseType` enum)

### 📝 여행 기록 갤러리 (소셜)
- 여행 일정을 **게시글로 공유**하고, 다른 사용자의 기록에 **좋아요·댓글**을 남길 수 있습니다. (`postRoutes`, `Post`·`Like`·`Comment` 모델)

### ✅ 준비물 체크리스트
- 여행별 준비물 체크리스트를 생성·수정·삭제합니다. (`checklistRoutes` CRUD)

### 🔐 소셜 로그인 & 인증
- **Google · Naver · Kakao** 3종 OAuth 2.0 소셜 로그인(Passport)과 JWT 액세스/리프레시 토큰 기반 인증, 닉네임 설정·중복 확인을 제공합니다. (`authRoutes`, `ProviderType` enum)

---

## 🧩 기술적 포인트
- **모노레포 구성**: npm workspaces로 frontend·backend 통합 관리, `concurrently`로 동시 실행
- **계층형 백엔드**: routes → controller → service 구조, Prisma ORM으로 PostgreSQL 접근
- **외부 API 5종 오케스트레이션**: OpenAI · Kakao Map · Google Maps(Street View) · OpenWeather · 기상청
- **배포**: AWS EC2 + Nginx 리버스 프록시
- **인증**: OAuth 2.0 3종 + JWT(Access/Refresh) + Passport 전략 분리


###  핵심 기능

| 기능                  | 설명                |
| ------------------- | ----------------- |
| 🧠 **AI 추천·피드백**    | 여행 전반 동선 및 방향성 점검 |
| 📆 **일정 구성**        | 드래그 앤 드롭으로 간편 편집  |
| 🗺️ **지도·날씨 통합**    | 위치·기상 정보 한눈에 확인   |
| 👁️ **Street View** | 방문 전 장소 미리보기 지원   |
| 💸 **지출 관리**        | 항목별 지출 입력 및 정산    |
| 📝 **기록 저장**        | 여행 일정 및 후기 저장 공유  |

---

## 🖼️ 주요 화면

| 🏠 홈 화면 | 💬 AI 챗봇 |
|------------------|------------------|
| <img src="docs/Home.png" width="500"/> | <img src="docs/ChatBot.png" width="500"/> |

| 📆 일정 생성 및 편집 | 🔍 장소 미리보기 |
|----------------------|-------------------------------|
| <img src="docs/Schedule.png" width="500"/> | <img src="docs/streetview.png" width="500"/> |

| 🤖 AI 피드백 | 📋 나의 전체 일정 보기 |
|------------------|-------------------------|
| <img src="docs/feedback.png" width="500"/> | <img src="docs/MySchedule.png" width="500"/> |

| 💰 지출 입력 및 정산 | 🏛️ 여행 기록 모아보기 |
|----------------------|-------------------------------|
| <img src="docs/Expenses.png" width="500"/> | <img src="docs/Gallery.png" width="500"/> |

| 📖 여행 기록 - 게시글 | ✏️ 여행 기록 - 일정 보기 |
|--------------------|---------------------------|
| <img src="docs/GalleryDetail1.png" width="500"/> | <img src="docs/GalleryDetail2.png" width="500"/> |

---


## 🛠️ 기술 스택

| 구분 | 기술 스택 |
|------|-----------|
| 💻 **Frontend** | ![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black) |
| ⚙️ **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white) ![VSCode](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white) |
| 🗄️ **Database** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white) |
| 🌐 **API & 연동** | ![KakaoMap](https://img.shields.io/badge/Kakao_Map-FFCD00?style=for-the-badge&logo=kakao&logoColor=black) ![OpenWeather](https://img.shields.io/badge/OpenWeather-007396?style=for-the-badge&logo=openweather&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white) ![Google Maps](https://img.shields.io/badge/Google_Maps-FF6F00?style=for-the-badge&logo=googlemaps&logoColor=white) ![기상청 API](https://img.shields.io/badge/%EA%B8%B0%EC%83%81%EC%B2%AD_API-007ACC?style=for-the-badge&logoColor=white) |
| 🔐 **Authentication** | ![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white) ![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0-26A69A?style=for-the-badge&logo=oauth&logoColor=white) |
| ⚡ **Deployment** | ![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-269539?style=for-the-badge&logo=nginx&logoColor=white) |
| 🤝 **Collaboration** | ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) ![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white) ![KakaoTalk](https://img.shields.io/badge/KakaoTalk-FFCD00?style=for-the-badge&logo=kakaotalk&logoColor=black) ![Discord](https://img.shields.io/badge/Discord-7289DA?style=for-the-badge&logo=discord&logoColor=white) ![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white) |

---

## 서비스 구조

> SLAY의 전체 시스템 구조와 주요 구성 요소는 아래와 같습니다.

![구조도](docs/architecture.png)

---


## 👥 팀 소개

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/reallies.png" width="100" /><br>
      <b>오현석</b><br>
      <sub>Backend</sub><br>
    </td>
    <td align="center">
      <img src="https://github.com/mamemomif.png" width="100" /><br>
      <b>강연수</b><br>
      <sub>UX / UI / Frontend</sub><br>
    </td>
    <td align="center">
      <img src="https://github.com/hyeonn9.png" width="100" /><br>
      <b>구정현</b><br>
      <sub>Backend / DB / EC2 배포</sub><br>
    </td>
    <td align="center">
      <img src="https://github.com/gihwan1112.png" width="100" /><br>
      <b>김기환</b><br>
      <sub>Fullstack</sub><br>
    </td>
  </tr>
</table>