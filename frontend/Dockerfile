# React 빌드 환경
FROM node:24-bookworm-slim AS build

WORKDIR /app

# 루트 Workspace 설정 및 Lock 파일
COPY package.json package-lock.json ./

# Workspace 인식을 위한 package.json
COPY frontend/package.json ./frontend/package.json
COPY backend/package.json ./backend/package.json

# 프론트엔드 및 루트 의존성 설치
RUN npm ci --workspace=frontend --include-workspace-root

# 프론트엔드 소스 복사
COPY frontend ./frontend

WORKDIR /app/frontend

# GitHub Actions에서 전달받은 환경변수
ARG REACT_APP_KAKAO_JAVASCRIPT_KEY
ARG REACT_APP_KAKAO_REST_API_KEY
ARG REACT_APP_WEATHER_API_KEY

# React 빌드 시 환경변수 사용
ENV REACT_APP_KAKAO_JAVASCRIPT_KEY=$REACT_APP_KAKAO_JAVASCRIPT_KEY
ENV REACT_APP_KAKAO_REST_API_KEY=$REACT_APP_KAKAO_REST_API_KEY
ENV REACT_APP_WEATHER_API_KEY=$REACT_APP_WEATHER_API_KEY

# React 빌드
RUN npm run build

# Nginx 실행 환경
FROM nginx:alpine

# React 빌드 결과물을 Nginx로 복사
COPY --from=build /app/frontend/build /usr/share/nginx/html

# 기존의 default.conf 파일을 새로운 nginx.conf 파일로 덮어쓰기
COPY frontend/nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
