# 🐳 Deployment & Configuration

This guide covers how to deploy RESIZR and configure its environment for development and production.

---

## Deployment Options

### Docker

Build and run RESIZR using Docker:

```bash
docker build -t resizr .
docker run -p 8080:8080 --env-file .env resizr
```

### Docker Compose

Recommended for local development with dependencies (Redis, MinIO):

```yaml
version: '3'
services:
  resizr:
    image: k0lin/resizr:dev
    ports:
      - "8080:8080"
    environment:
      - CACHE_TYPE=badger
      - CACHE_DIRECTORY=/data/badger
      - S3_ENDPOINT=
      - S3_ACCESS_KEY=
      - S3_SECRET_KEY=
      - S3_BUCKET=
      - RESIZE_MODE=smart_fit
      - RATE_LIMIT_UPLOAD=100
      - RATE_LIMIT_DOWNLOAD=100
      - RATE_LIMIT_INFO=50
      - S3_HEALTHCHECKS_DISABLE=false
      - S3_HEALTHCHECKS_INTERVAL=30
      - HEALTHCHECK_INTERVAL=30
    volumes:
      - ./badger-data:/data/badger
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
  minio:
    image: minio/minio
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      - MINIO_ROOT_USER=minioadmin
      - MINIO_ROOT_PASSWORD=minioadmin
    command: server /data --console-address ":9001"
```

---

## Environment Configuration

Copy the example file and edit as needed:

```bash
cp env.example .env
```

### Key Environment Variables

- **Server**
  - `PORT`: HTTP server port (default: 8080)
  - `GIN_MODE`: Gin mode (`release`, `debug`, `test`)
- **Logging**
  - `LOG_LEVEL`: Log level (`info`, `debug`, `warn`, `error`)
  - `LOG_FORMAT`: Log format (`json`, `console`)
- **Cache**
  - `CACHE_TYPE`: `redis` or `badger`
  - `CACHE_DIRECTORY`: Directory for BadgerDB
  - `CACHE_TTL`: Default cache TTL (seconds)
- **Redis**
  - `REDIS_URL`, `REDIS_PASSWORD`, `REDIS_DB`, `REDIS_POOL_SIZE`, `REDIS_TIMEOUT`
- **S3 Storage**
  - `S3_ENDPOINT`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_BUCKET`, `S3_REGION`, `S3_USE_SSL`, `S3_URL_EXPIRE`
- **Image Processing**
  - `MAX_FILE_SIZE`, `IMAGE_QUALITY`, `GENERATE_DEFAULT_RESOLUTIONS`, `RESIZE_MODE`, `IMAGE_MAX_WIDTH`, `IMAGE_MAX_HEIGHT`
- **Rate Limiting**
  - `RATE_LIMIT_UPLOAD`, `RATE_LIMIT_DOWNLOAD`, `RATE_LIMIT_INFO`
- **Health Checks**
  - `S3_HEALTHCHECKS_DISABLE`, `S3_HEALTHCHECKS_INTERVAL`, `HEALTHCHECK_INTERVAL`
- **CORS**
  - `CORS_ENABLED`, `CORS_ALLOW_ALL_ORIGINS`, `CORS_ALLOWED_ORIGINS`, `CORS_ALLOW_CREDENTIALS`
- **Authentication**
  - `AUTH_ENABLED`, `AUTH_KEY_HEADER`, `AUTH_READWRITE_KEYS`, `AUTH_READONLY_KEYS`

See `.env.example` for a full list and descriptions.

---

## Production Tips

- Adjust health check intervals to reduce S3 API costs.
- Use strong API keys and restrict access as needed.
- Monitor logs and health endpoints for service status.
- Use Docker Compose for easy scaling and dependency management.

---

For more details, see Architecture and API Reference.