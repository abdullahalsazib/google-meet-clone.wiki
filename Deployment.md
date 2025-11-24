# Deployment

Containerized deployment (Docker)
- Dockerfiles exist for backend and frontend. Build images and push to registry.

Example docker-compose (simplified)
```yaml
version: "3.8"
services:
  backend:
    build: ./server
    ports: ["8080:8080"]
    environment:
      - PORT=8080
  frontend:
    build: ./web
    ports: ["3000:3000"]
    environment:
      - NEXT_PUBLIC_API_URL=http://backend:8080
```

Kubernetes
- Create Deployments and Services for backend and frontend.
- Use an Ingress for host and TLS termination.
- Store sensitive values in Secrets (TURN credentials, JWT secret).
- Use HorizontalPodAutoscaler for backend signaling if needed, and keep signaling exchange stateless or store ephemeral state in Redis.

Scaling notes
- WebRTC signaling itself is lightweight; the heavy lifting is media — use TURN or SFU to handle many participants.
- For multi-participant rooms, consider an SFU (e.g., Janus, Jitsi, mediasoup) to reduce peer connection fan-out.

CI/CD
- Use GitHub Actions or your CI to:
  - Run tests and linters
  - Build docker images
  - Publish images and update deployments
