# 🧭 Travel Scheduler & Recommender - 인프라 재구축
이 저장소는 팀 프로젝트 원본을 Fork하여 인프라를 재구축한 것입니다.
> AI 기반 여행 일정 추천 및 관리 · 공유 플랫폼

![Thumbnail](docs/Thumbnail.png)

## 📌 프로젝트 개요

> **여행 준비, SLAY와 함께면 충분해요.** 

4인 캡스톤디자인 프로젝트로 만든 여행 일정 웹서비스를
**Docker · GitHub Actions(OIDC) · AWS ECR · EC2**로 다시 배포한 개인 프로젝트입니다

- 서비스 개발(4인 팀): 2025.1.13 ~ 2025.5.30
- 인프라 재구축(개인): 2026.11.4 ~ 2026.12.9



---

## 🪄 주요 기능 한눈에 보기

> 복잡한 앱 전전은 그만,  
> **더 간편하게, 더 똑똑하게, 더 즐겁게**  
> **SLAY**와 함께 가뿐한 여행을 시작하세요.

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

## 🗂️ 데이터 모델 (PostgreSQL · Prisma)

총 **13개 모델**로 구성됩니다.

| 도메인 | 모델 |
| --- | --- |
| 사용자/인증 | `User` (+ `ProviderType`) |
| 일정 | `Trip`, `Day`, `DayPlace`, `Place`, `TripPlace` (+ `TripVisibility`·`CompanionType`·`ThemeType`·`PlaceType`) |
| 경비 | `Expense` (+ `ExpenseType`) |
| 협업 | `Friendship`(+`FriendshipStatus`), `TripInvitation`(+`InvitationStatus`) |
| 소셜/기록 | `Post`, `Like`, `Comment` |
| 준비 | `Checklist` |

## 🔌 API 개요 (8개 라우트군)

| 라우트 | 책임 |
| --- | --- |
| `authRoutes` | 소셜 로그인(Google/Naver/Kakao), 토큰 갱신·로그아웃, 닉네임 |
| `tripRoutes` | 여행 생성/조회/수정/삭제, 내 여행·최근 여행 |
| `scheduleRoutes` | 일자·장소 추가·재정렬·시간 배정, 경비 생성/정산 |
| `checklistRoutes` | 준비물 체크리스트 CRUD |
| `friendshipRoutes` | 친구 관계·동행 초대 |
| `postRoutes` | 여행 기록 게시글·상세 |
| `feedbackRoutes` | AI 일정 피드백 |
| `openAIChat` | AI 장소 검색·여행 정보·세션 |

> API 문서는 Swagger(`swagger-ui-express`)로 제공됩니다.

---

## 🧩 기술적 포인트
- **모노레포 구성**: npm workspaces로 frontend·backend 통합 관리, `concurrently`로 동시 실행
- **계층형 백엔드**: routes → controller → service 구조, Prisma ORM으로 PostgreSQL 접근
- **외부 API 5종 오케스트레이션**: OpenAI · Kakao Map · Google Maps(Street View) · OpenWeather · 기상청
- **배포**: AWS EC2 + Nginx 리버스 프록시
- **인증**: OAuth 2.0 3종 + JWT(Access/Refresh) + Passport 전략 분리


### ✔️ 핵심 기능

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

## 🎥 시연 영상

> 아래 링크를 통해 SLAY의 실제 사용 과정을 확인할 수 있습니다.

🔗 [시연 영상 보러 가기](https://youtu.be/KaoIwXgxQhs)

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

## 🧱 프로젝트 구조

> SLAY의 전체 시스템 구조와 주요 구성 요소는 아래와 같습니다.

![구조도](docs/architecture.png)

---

## 📦 프로젝트 실행 방법

> SLAY 프로젝트를 로컬에서 실행해보고 싶다면 아래 절차에 따라 진행하세요.

### 🧑‍💻 실행 환경

- 개발 툴: **VSCode**
- Node.js 18+  
- npm 9+  
- PostgreSQL (Supabase 사용 시 자동 연결)  
- 프론트엔드: `localhost:3000`  
- 백엔드: `localhost:8080`

### 🗂️ 디렉토리 구조

```bash
/SLAY
├── backend
│ ├── .env
│ ├── ...
├── frontend
│ ├── .env
│ ├── ...
├── package.json
```

### 🔐 환경 변수 설정
#### 📁 `/backend/.env`
```c
//프론트엔드 URL (CORS 설정용)
FRONTEND_URL=${APP_DOMAIN:-http://localhost}:3000 "개발: localhost:3000, 배포: https://your-app.com"

//데이터베이스 (Supabase 사용 시)
DATABASE_URL="supabase에서 생성"
DIRECT_URL="supabase에서 생성"

//JWT & 세션 (인증 관련)
SESSION_SECRET=your-api-key
JWT_SECRET=your-api-key
JWT_REFRESH_SECRET=your-api-key

//구글 로그인 (OAuth)
GOOGLE_CLIENT_ID=your-api-key
GOOGLE_CLIENT_SECRET=your-api-key

//네이버 로그인 (OAuth)
NAVER_CLIENT_ID=your-api-key
NAVER_CLIENT_SECRET=your-api-key

//카카오 로그인 (OAuth)
KAKAO_CLIENT_ID=your-api-key

//OpenAI API
OPENAI_API_KEY=your-api-key

//날씨 API (외부 서비스)
WEATHER_API_KEY=your-api-key
WEATHER_API_KEY2=your-api-key

//구글 맵스 API
GOOGLE_MAPS_API_KEY=your-api-key
```

#### 📁 `/frontend/.env`
```c
//백엔드 API URL
REACT_APP_API_URL=${API_DOMAIN:-http://localhost}:8080 "개발: localhost:8080, 배포: https://api.your-app.com"

//카카오맵 REST API 키
REACT_APP_KAKAO_REST_API_KEY=your-api-key

//카카오맵 JavaScript 키
REACT_APP_KAKAO_JAVASCRIPT_KEY=your-api-key

//날씨 API
REACT_APP_WEATHER_API_KEY=your-api-key
```

### 🚀 실행 절차

#### 1. 레포지토리 클론
```bash
git clone https://github.com/SLAY
cd SLAY
```

#### 2. 백엔드 실행
```bash
cd backend

# 패키지 설치
npm install

# Prisma 설정
npx prisma generate

# 서버 실행
npm start
```

#### 3. 프론트엔드 실행
```bash
cd frontend
npm install
```

#### 4. 개발 서버 실행
```bash
# 루트 디렉토리에서
cd ..
npm install # 또는 npm i
npm run build
npm run dev  # 또는 npm start
```

### 💡 참고 사항
- 백엔드: localhost:8080, 프론트엔드: localhost:3000에서 실행됩니다.
- .env 파일은 /backend, /frontend 디렉토리에 각각 생성해야 합니다.
- Supabase를 사용하는 경우 DATABASE_URL과 DIRECT_URL은 Supabase 콘솔에서 복사해 입력합니다.

---

## 👥 팀 소개

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/reallies.png" width="100" /><br>
      <b>👑 오현석</b><br>
      <sub>Backend Developer</sub><br>
      <a href="https://github.com/reallies">GitHub</a><br>
    </td>
    <td align="center">
      <img src="https://github.com/mamemomif.png" width="100" /><br>
      <b>강연수</b><br>
      <sub>UX / UI / Frontend</sub><br>
      <a href="https://github.com/mamemomif">GitHub</a><br>
    </td>
    <td align="center">
      <img src="https://github.com/hyeonn9.png" width="100" /><br>
      <b>구정현</b><br>
      <sub>Backend / DB / EC2 배포</sub><br>
      <a href="https://github.com/hyeonn9">GitHub</a><br>
      <code>1319ono@gmail.com</code>
    </td>
    <td align="center">
      <img src="https://github.com/gihwan1112.png" width="100" /><br>
      <b>김기환</b><br>
      <sub>Fu</sub><br>
      <a href="https://github.com/gihwan1112">GitHub</a><br>
    </td>
  </tr>
</table>

---

> 👏 **"여행을 준비하는 모든 순간, SLAY가 함께합니다."**
