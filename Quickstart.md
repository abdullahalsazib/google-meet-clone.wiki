# Quickstart

This page shows the fastest way to run the project locally.

Requirements:
- Node.js (>=16 recommended)
- Go (>=1.20 recommended)
- Docker and Docker Compose (optional, for containerized run)
- yarn or npm

Environment
- Copy .env.example to .env in the backend and frontend as needed and fill values.

Running locally (development)
1. Start the backend
```bash
# from repository root (adjust path if backend is in subfolder)
cd server            # or the actual backend folder
cp .env.example .env
go run ./cmd/server
```

2. Start the frontend
```bash
cd web               # or the actual frontend folder
cp .env.local.example .env.local
yarn install
yarn dev
# or
npm install
npm run dev
```

3. Open your browser
- Frontend default: http://localhost:3000
- Backend default: http://localhost:8080 (or configured port)

Docker (all-in-one)
```bash
docker compose up --build
# or
make docker-up
```

Notes:
- Ensure TURN/STUN servers and any required API keys are configured in environment files.
- For local testing of real-time media, use Chrome/Edge and allow camera/microphone.
