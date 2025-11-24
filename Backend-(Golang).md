# Backend (Golang)

This section documents how to build, test and run the Golang server.

Typical folder layout
- cmd/server: main entrypoint
- internal/: application logic
- pkg/: reusable packages
- api/: OpenAPI or handlers
- scripts/: helper scripts

Build & Run
```bash
# from repository root or backend folder
cd server
go build -o bin/google-meet-clone ./cmd/server
./bin/google-meet-clone
```

Environment variables
- PORT: server listen port (default: 8080)
- JWT_SECRET: token secret if using JWT
- DATABASE_URL: optional DB connection string
- TURN_URL / TURN_USER / TURN_PASS: optional TURN credentials

Signaling
- The backend exposes endpoints or a WebSocket for exchanging SDP/ICE messages.
- Look at the signaling handler in cmd/server or internal/signaling for exact routes.

Testing
```bash
# run unit tests
go test ./...
```

Linting & Formatting
```bash
gofmt -w .
go vet ./...
golangci-lint run
```

Logging
- Structured logs are used (check config). Adjust log level via environment or flags.
