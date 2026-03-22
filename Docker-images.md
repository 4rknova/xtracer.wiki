# Run `xtracer` from Docker Hub

This page shows how to run the published `xtracer` image using plain Docker or Docker Compose.

## Image

- Versioned image: `docker.io/4rknova/xtracer:2.0` (or newer `X.Y`)
- Rolling tag: `docker.io/4rknova/xtracer:latest`

## Prerequisites

- Docker Engine installed
- Optional: Docker Compose plugin (`docker compose`)
- Optional local scene folder if you want custom scenes mounted into the container

---

## Option 1: Run with Docker CLI

### Pull image

```bash
docker pull docker.io/4rknova/xtracer:latest
```

### Run container

```bash
docker run --name xtracer --rm -d \
  -p 8080:8080 \
  -v "$(pwd)/scene:/app/scene" \
  -e OMP_NUM_THREADS=4 \
  docker.io/4rknova/xtracer:latest \
  --host 0.0.0.0 --port 8080 --scene-dir /app/scene --web-root /app/web-client --verbose
```

### Verify

```bash
curl -fsS http://127.0.0.1:8080/api/health
```

Open UI: `http://127.0.0.1:8080`

### Stop

```bash
docker stop xtracer-web
```

---

## Option 2: Run with Docker Compose

Create `docker-compose.yml`:

```yaml
services:
  xtracer-web:
    image: docker.io/4rknova/xtracer:latest
    container_name: xtracer
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      OMP_NUM_THREADS: "4"
    command:
      - --host
      - 0.0.0.0
      - --port
      - "8080"
      - --scene-dir
      - /app/scene
      - --web-root
      - /app/web-client
      - --verbose
    volumes:
      - ./scene:/app/scene
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://127.0.0.1:8080/api/health"]
      interval: 20s
      timeout: 5s
      retries: 5
      start_period: 15s
```

Start:

```bash
docker compose up -d
```

Check status/logs:

```bash
docker compose ps
docker compose logs -f xtracer-web
```

Stop:

```bash
docker compose down
```

---

## Tag Guidance

- Use `latest` for the newest published release.
- Use pinned tags (`2.0`, `2.1`, etc.) for reproducible deployments.