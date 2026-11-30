FROM node:24-bookworm-slim

# Prisma 실행에 필요한 OpenSSL 설치
RUN apt-get update && apt-get install -y openssl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# 루트 Workspace 설정과 Lock 파일 복사
COPY package.json package-lock.json ./

# Workspace 인식을 위해 각 프로젝트의 package.json 복사
COPY backend/package.json ./backend/package.json
COPY frontend/package.json ./frontend/package.json

# 백엔드와 루트 의존성 설치
RUN npm ci --workspace=backend --include-workspace-root

# 백엔드 소스 코드 복사
COPY backend ./backend

WORKDIR /app/backend

# Prisma Client 생성
RUN npx prisma generate

EXPOSE 8080

CMD ["npm", "start"]
