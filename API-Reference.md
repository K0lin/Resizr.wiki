# 🌐 RESIZR API Reference

This section documents all RESTful API endpoints provided by RESIZR, including authentication, image upload/download, metadata, and health checks.

---

## Authentication

### Generate API Key
- **Endpoint:** `GET /api/v1/auth/generate-key`
- **Description:** Generates a new API key (for manual addition to config).
- **Auth Required:** No

### Get Authentication Status
- **Endpoint:** `GET /api/v1/auth/status`
- **Description:** Returns authentication status and enabled keys.
- **Auth Required:** No

---

## Image Upload

### Upload Image
- **Endpoint:** `POST /api/v1/images`
- **Description:** Uploads an image with optional custom resolutions and aliases.
- **Auth Required:** Read-Write API key (if enabled)
- **Request:**
  - `image` (file, required): The image file to upload.
  - `resolutions` (string, optional): Comma-separated list, e.g. `800x600,1200x900:medium`
- **Response:**
  ```json
  {
    "id": "uuid",
    "message": "Image uploaded successfully",
    "resolutions": ["original", "thumbnail", "800x600", "1200x900:medium"]
  }
  ```

---

## Image Download

### Download Original Image
- **Endpoint:** `GET /api/v1/images/{id}/original`
- **Description:** Downloads the original uploaded image.
- **Auth Required:** Read or Read-Write API key

### Download Thumbnail
- **Endpoint:** `GET /api/v1/images/{id}/thumbnail`
- **Description:** Downloads the 150x150 thumbnail.
- **Auth Required:** Read or Read-Write API key

### Download Custom Resolution or Alias
- **Endpoint:** `GET /api/v1/images/{id}/{resolution}`
- **Description:** Downloads a custom resolution or alias (e.g., `small`).
- **Auth Required:** Read or Read-Write API key

### Generate Presigned URL
- **Endpoint:**  
  - `GET /api/v1/images/{id}/original/presigned-url`
  - `GET /api/v1/images/{id}/thumbnail/presigned-url`
  - `GET /api/v1/images/{id}/{resolution}/presigned-url`
- **Description:** Returns a temporary URL for direct S3 access.
- **Auth Required:** Read or Read-Write API key

---

## Image Metadata

### Get Image Info
- **Endpoint:** `GET /api/v1/images/{id}/info`
- **Description:** Returns metadata for the image (filename, size, resolutions, etc.).
- **Auth Required:** Read or Read-Write API key
- **Response:**
  ```json
  {
    "id": "uuid",
    "filename": "photo.jpg",
    "mime_type": "image/jpeg",
    "size": 123456,
    "dimensions": { "width": 1920, "height": 1080 },
    "available_resolutions": ["original", "thumbnail", "800x600", "small"],
    "created_at": "2025-09-20T12:34:56Z"
  }
  ```

---

## Image Deletion

### Delete Image
- **Endpoint:** `DELETE /api/v1/images/{id}`
- **Description:** Deletes the image and all resolutions.
- **Auth Required:** Read-Write API key

### Delete Resolution
- **Endpoint:** `DELETE /api/v1/images/{id}/{resolution}`
- **Description:** Deletes a specific resolution or alias.
- **Auth Required:** Read-Write API key

---

## Health Check

### Service Health
- **Endpoint:** `GET /health`
- **Description:** Returns service health status and dependencies.
- **Auth Required:** No

---

## Rate Limiting

- **Upload:** 10 requests/minute per IP
- **Download:** 100 requests/minute per IP
- **Info:** 50 requests/minute per IP

---

## Error Handling

All endpoints return standardized error responses:
```json
{
  "error": "ErrorType",
  "message": "Detailed error message",
  "code": 400
}
```

---

See Functional Guides for more on API keys, aliases, and advanced usage.