# Architecture

High-level overview:
- Frontend (Next.js + TypeScript)
  - UI for creating/joining meetings, device selection and call controls.
  - Uses WebRTC for peer media connections, signaling via backend.
- Backend (Golang)
  - Signaling server (WebSocket or HTTP) to coordinate peers.
  - Session/room management, token issuance, optional recording hooks.
- Media Relay
  - For multicasting or bridging, a TURN server is recommended.
- Deployment
  - Containerized services for frontend, backend; optional Kubernetes for scaling.

Sequence (join flow):
1. User requests to create or join a room on the frontend.
2. Frontend calls backend to register user and receive signaling credentials.
3. Frontend establishes WebSocket (or uses REST) to exchange SDP/ICE messages through backend.
4. Direct peer-to-peer connections are established via WebRTC. TURN is used if NAT prevents direct connection.

Recommendations:
- Use a managed TURN service (or coturn) for production.
- Keep signaling stateless where possible; store only room metadata in DB or in-memory store (Redis) if scaling.
