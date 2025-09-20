# ⚙️ Functional Guides

This section explains key features and advanced usage patterns in RESIZR, including API keys, resolution aliases, rate limiting, caching, and error handling.

---

## API Keys

RESIZR supports optional API key authentication with two permission levels:

- **Read-Write Keys:** Can upload, delete, and read images.
- **Read-Only Keys:** Can only read/download images and metadata.

### Enabling Authentication

1. Set `AUTH_ENABLED=true` in your environment.
2. Add your keys to `AUTH_READWRITE_KEYS` and `AUTH_READONLY_KEYS` (comma-separated).
3. Optionally set `AUTH_KEY_HEADER` (default: `X-API-Key`).

### Using API Keys

Include your API key in requests:
```bash
curl -H "X-API-Key: your_api_key" http://localhost:8080/api/v1/images/{id}/thumbnail
```

---

## Resolution Aliases

Aliases allow you to assign custom names to image resolutions for easier access.

### Uploading with Aliases

```bash
curl -X POST http://localhost:8080/api/v1/images \
  -F "image=@photo.jpg" \
  -F "resolutions=100x100:thumb,800x600:small,1920x1080:large"
```

### Downloading by Alias

```bash
curl http://localhost:8080/api/v1/images/{id}/small -o small.jpg
```

- Aliases are mapped to the same file as their dimensions (no duplicate storage).
- Aliases must be alphanumeric, underscores, or hyphens (1-50 chars).

---

## Rate Limiting

RESIZR enforces per-endpoint rate limits (configurable via environment):

- **Upload:** `RATE_LIMIT_UPLOAD` (default: 10/min/IP)
- **Download:** `RATE_LIMIT_DOWNLOAD` (default: 100/min/IP)
- **Info:** `RATE_LIMIT_INFO` (default: 50/min/IP)

Requests exceeding limits receive a `429 Too Many Requests` error.

---

## Caching

- **Metadata:** Stored in Redis or BadgerDB.
- **Pre-signed URLs:** Cached for fast access and reduced S3 calls.
- **Cache TTL:** Configurable via `CACHE_TTL`.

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

Common error types:
- `ValidationError`
- `NotFoundError`
- `ProcessingError`
- `StorageError`

---

For more details, see API Reference and Architecture.