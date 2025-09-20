# 🏗️ RESIZR Architecture

## System Overview

RESIZR is a modular Go microservice for high-performance image upload, processing, and delivery. It follows Clean Architecture principles for maintainability and scalability.

---

## System Diagram

```
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│  HTTP Client  │──▶│ RESIZR Server │ ──▶│    Redis      │
│ (Frontend/API)│    │   (Go App)    │    │ (Metadata)    │
└───────────────┘    └───────────────┘    └───────────────┘
                              │
                              ▼
                     ┌───────────────┐
                     │  S3 Storage   │
                     │ (Images/Files)│
                     └───────────────┘
```

---

## Component Breakdown

### API Layer (api)
- **Handlers:** HTTP request/response processing
- **Middleware:** CORS, rate limiting, logging, authentication
- **Routes:** Endpoint definitions

### Service Layer (service)
- **Image Service:** Business logic for image operations
- **Health Service:** Health checks and monitoring
- **Processor Service:** Image processing and transformation

### Repository Layer (repository)
- **Redis/Badger Repository:** Metadata persistence and caching
- **Interfaces:** Data access abstraction

### Storage Layer (storage)
- **S3 Storage:** File storage operations (AWS S3, MinIO, compatible)
- **Interfaces:** File operation abstraction

### Models (models)
- **Data Structures:** Image metadata, requests, responses, validation

---

## Data Flow

### Upload Flow

1. **POST** `/api/v1/images`
2. Middleware: Request ID, CORS, rate limit, size check
3. Handler: Parse multipart, validate file
4. Service: Process upload, generate resolutions, upload to S3, store metadata in Redis
5. Response: Return UUID and processed resolutions

### Download Flow

1. **GET** `/api/v1/images/{id}/thumbnail` or custom resolution
2. Middleware: Request ID, CORS, rate limit
3. Handler: Validate request
4. Service: Retrieve metadata, stream image from S3
5. Response: Return image stream

---

## Storage Schema

### Redis Keys

- `image:metadata:{uuid}` – Image metadata (hash)
- `image:cache:{uuid}:{res}` – Pre-signed URL (TTL)

### S3 Structure

```
s3://bucket/
└── images/
    └── {uuid}/
        ├── original.jpg
        ├── thumbnail.jpg
        ├── 800x600.jpg
        └── 1920x1080.jpg
```
- Aliases map to the same file (no duplicates)

---

## Key Functionalities

- **API Key Authentication:** Optional, with read/write and read-only keys
- **Resolution Aliases:** Assign custom names to resolutions for easy access
- **Rate Limiting:** Configurable per endpoint
- **Caching:** Redis/Badger for metadata and pre-signed URLs
- **Health Checks:** Configurable, cost-optimized for production

---

See API Reference and Functional Guides for more details.
