# 🖼️ RESIZR Wiki Home

Welcome to the RESIZR project wiki!

RESIZR is a high-performance, production-ready Go microservice for image upload, processing, and delivery. It provides RESTful APIs for image management, automatic multi-resolution processing, and flexible storage options.

---

## 🚀 Features

- Multi-resolution image processing
- Streaming uploads/downloads
- Rate limiting, health checks, structured logging
- Docker & Kubernetes support
- AWS S3, MinIO, and S3-compatible storage
- Redis/Badger caching and pre-signed URLs
- API key authentication (optional)

---

## 🏗️ Architecture

- API Layer: HTTP requests, routing, middleware
- Service Layer: Business logic for images, health, processing
- Repository Layer: Metadata persistence (Redis/BadgerDB)
- Storage Layer: S3-compatible file storage
- Models: Data structures for images, requests, responses

---

## 🌐 API Overview

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST   | /images  | Upload image with resolutions |
| GET    | /images/{id}/info | Get image metadata |
| GET    | /images/{id}/original | Download original image |
| GET    | /images/{id}/thumbnail | Download thumbnail |
| GET    | /images/{id}/{resolution} | Download custom resolution or alias |
| GET    | /images/{id}/{resolution}/presigned-url | Generate presigned URL |
| GET    | /health | Health check |

See [API Reference](API-Reference) for details.

---

## 🏷️ Resolution Aliases

- Assign custom names to resolutions during upload (e.g., `800x600:small`)
- Access images by alias or dimensions (e.g., `/images/{id}/small`)
- Aliases map to the same file, no duplicates

See [Resolution Aliases](Functional-Guides#resolution-aliases) for more.

---

## ⚙️ Configuration & Deployment

- All settings via environment variables
- Docker/Docker Compose support
- Production health check optimization

See [Deployment & Configuration](Deployment-&-Configuration).

---

## 🤝 Contributing

See [Contributing](Contributing) for guidelines.

---

## 📄 License

Licensed under the Apache-2.0 License. See [License](License).