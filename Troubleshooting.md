# Troubleshooting

Common issues and fixes

Permission errors for camera/microphone
- Ensure the page is served over HTTPS (some browsers require secure contexts).
- Check browser permissions (lock icon > Site settings).

WebRTC ICE failures / no media
- Ensure STUN/TURN servers are configured correctly in environment.
- Check backend signaling logs to confirm ICE candidates are being exchanged.
- For NATed networks, a TURN server is often required.

CORS errors
- Configure backend CORS to allow the frontend origin during development and production.

Ports already in use
- Adjust PORT environment variables or kill the process occupying the port.

Slow or poor video quality
- Check bandwidth and device capability.
- Consider using an SFU for multi-party calls instead of full mesh.

How to collect useful debug info
- Frontend: open browser console, copy logs and network traces (WebRTC internals: chrome://webrtc-internals).
- Backend: enable debug logging and capture signaling messages.

If you can't resolve an issue, open an issue including:
- Exact steps to reproduce
- Browser + version
- Backend logs and frontend console logs (sanitized)
