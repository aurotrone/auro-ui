# Telemetry

Auro UI ships no telemetry of its own: no analytics, no install counting, no hosted-demo events. Nothing in this template contacts an external metrics service.

The CopilotKit runtime this template builds on may send its own sampled, anonymous telemetry; see the CopilotKit docs for what it sends and how to disable it (for example with `DO_NOT_TRACK=1` or `COPILOTKIT_TELEMETRY_DISABLED=1`).

## Rate limiting

The app's own request path (`/api/copilotkit`) includes an optional in-memory rate limiter, off by default, controlled by `RATE_LIMIT_ENABLED`, `RATE_LIMIT_WINDOW_MS`, and `RATE_LIMIT_MAX`. It stores IP counts in process memory only.
