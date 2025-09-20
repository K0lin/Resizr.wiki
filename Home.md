---

# 🖼️ RESIZR Wiki Home

Welcome to the RESIZR project wiki!  
RESIZR is a high-performance, production-ready Go microservice for image upload, processing, and delivery. It is designed for modern cloud-native deployments and provides robust RESTful APIs for image management, automatic multi-resolution processing, and flexible storage options.

---

## 🚀 Features

- **Multi-Resolution Processing:** Automatic thumbnail and custom resolution generation.
- **High-Performance:** Streaming uploads/downloads, connection pooling, optimized image processing.
- **Production Ready:** Rate limiting, health checks, structured logging, error handling.
- **Cloud Native:** Docker and Kubernetes support.
- **Flexible Storage:** AWS S3, MinIO, and S3-compatible backends.
- **Smart Caching:** Multi-level caching with Redis and pre-signed URLs.
- **Authentication:** Optional API key-based authentication with read/write and read-only keys.

---

## 🏗️ Architecture

- **API Layer:** Handles HTTP requests, routing, and middleware (CORS, rate limiting, logging).
- **Service Layer:** Business logic for image operations, health checks, and processing.
- **Repository Layer:** Metadata persistence and caching (Redis/BadgerDB).
- **Storage Layer:** S3-compatible file storage operations.
- **Models:** Data structures for images, requests, responses, and validation.

### Data Flow

- **Upload:**  
  1. POST `/api/v1/images`  
  2. Middleware (request ID, CORS, rate limit, size check)  
  3. Handler parses and validates file  
  4. Service processes image, generates resolutions, uploads to S3, stores metadata in Redis  
  5. Returns UUID and processed resolutions

- **Download:**  
  1. GET `/api/v1/images/{id}/thumbnail` or custom resolution  
  2. Middleware (request ID, CORS, rate limit)  
  3. Handler validates request  
  4. Service retrieves metadata, streams image from S3  
  5. Returns image stream

---

## 🌐 API Overview

**Base URL:** `/api/v1`

| Method | Endpoint | Description | Rate Limit |
|--------|----------|-------------|------------|
| POST   | /images  | Upload image with optional resolutions | 10/min |
| GET    | /images/{id}/info | Get image metadata | 50/min |
| GET    | /images/{id}/original | Download original image | 100/min |
| GET    | /images/{id}/thumbnail | Download thumbnail | 100/min |
| GET    | /images/{id}/{resolution} | Download custom resolution or alias | 100/min |
| GET    | /images/{id}/{resolution}/presigned-url | Generate presigned URL | 50/min |
| GET    | /health | Health check | Unlimited |

**Authentication Endpoints (No Auth Required):**
- GET `/auth/generate-key` – Generate new API key
- GET `/auth/status` – Get authentication status

---

## 🏷️ Resolution Aliases

- Assign custom names to resolutions during upload (e.g., `800x600:small`)
- Access images by alias or dimensions (e.g., `/images/{id}/small` or `/images/{id}/800x600`)
- Aliases map to the same physical file, no duplicate storage

---

## ⚙️ Configuration

All settings are managed via environment variables.  
See `.env.example` for a full list of options, including server, logging, cache, S3, image processing, rate limiting, health checks, CORS, and authentication.

---

## 🐳 Deployment

- **Docker:**  
  Build and run with Docker for easy deployment.
- **Docker Compose:**  
  Use `docker-compose` for local development with Redis and MinIO.

---

## 🛠️ Development

- **Go 1.25+**
- **Redis** and **MinIO** (Docker recommended)
- **Make** (optional for convenience)

---

## 🤝 Contributing

See CONTRIBUTING.md for guidelines.

---

## 📄 License

Licensed under the Apache-2.0 License. See LICENSE for details.

---
