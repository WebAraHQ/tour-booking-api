# Deployment guide

The API is a Node.js web service. It has no runtime dependencies and does not require credentials or secret environment variables.

## Environment and port

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | Port on which the HTTP server listens. |

Keep the container port at `3000` and map a different host port if needed. No API key or database password is used by this sample service. Do not add credentials or private customer data to the repository.

## Build and run the container

```bash
docker build -t tour-booking-api .
docker run --rm -p 3000:3000 -e PORT=3000 tour-booking-api
```

To serve it on host port `3100`, map `3100:3000` and keep `PORT=3000` inside the container:

```bash
docker run --rm -p 3100:3000 -e PORT=3000 tour-booking-api
```

## Health check

The Docker image runs a health check every 30 seconds against `/health`. It uses Node's built-in `fetch`, so the image does not need `curl` installed. A healthy response is HTTP 200 with:

```json
{"status":"ok"}
```

You can also check it from the host at `http://localhost:3000/health` or `http://localhost:3100/health` when using the alternate mapping above. The app keeps demo bookings in memory; they are cleared when the process restarts.
