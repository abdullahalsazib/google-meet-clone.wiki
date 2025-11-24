# Frontend (Next.js + TypeScript)

This project uses Next.js for server-side rendering and TypeScript for type safety.

Scripts
```bash
# install deps
yarn install
# or
npm install

# development
yarn dev
# or
npm run dev

# build and start
yarn build
yarn start
# or
npm run build
npm start
```

Environment variables (examples)
- NEXT_PUBLIC_API_URL: backend base URL (e.g., http://localhost:8080)
- NEXT_PUBLIC_STUN_SERVERS: comma-separated STUN/TURN servers
- NEXT_PUBLIC_SENTRY_DSN: optional Sentry DSN

Important files
- pages/: Next.js pages and routing
- components/: React components
- lib/webrtc.ts: core WebRTC helpers (createPeerConnection, manage tracks)
- hooks/: React hooks for devices and signaling

Development tips
- Use https for camera/microphone in some browsers. Next.js dev server supports localhost http for many cases, but for testing on mobile use ngrok or a local HTTPS tunnel.
- Use browser devtools (Application -> Permissions) to manage microphone/camera permissions.
