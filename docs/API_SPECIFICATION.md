# DLiGHT AI - API Specification v1

## Base URL

```
https://api.dlight-ai.com/api
```

## Authentication

All endpoints (except `/auth/register` and `/auth/login`) require JWT token in header:

```
Authorization: Bearer <access_token>
```

---

## 1. Authentication Endpoints

### POST /auth/register

Register a new user account.

**Request:**
```json
{
  "email": "user@example.com",
  "username": "username",
  "password": "SecurePassword123!",
  "full_name": "John Doe"
}
```

**Response (201 Created):**
```json
{
  "id": "user_123",
  "email": "user@example.com",
  "username": "username",
  "created_at": "2026-06-20T10:00:00Z"
}
```

**Errors:**
- `400` - Invalid email or password format
- `409` - Email or username already exists

---

### POST /auth/login

Authenticate user and receive tokens.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!"
}
```

**Response (200 OK):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "refresh_token": "ref_token_xyz...",
  "expires_in": 3600,
  "user": {
    "id": "user_123",
    "email": "user@example.com",
    "username": "username",
    "plan": "professional"
  }
}
```

**Errors:**
- `401` - Invalid credentials
- `429` - Too many failed attempts

---

### POST /auth/refresh

Refresh access token using refresh token.

**Request:**
```json
{
  "refresh_token": "ref_token_xyz..."
}
```

**Response (200 OK):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "expires_in": 3600
}
```

---

### POST /auth/logout

Invalidate refresh token.

**Response (200 OK):**
```json
{
  "message": "Logged out successfully"
}
```

---

### POST /auth/2fa/enable

Enable two-factor authentication.

**Response (200 OK):**
```json
{
  "qr_code": "data:image/png;base64,...",
  "secret": "JBSWY3DPEBLW64TMMQ...",
  "backup_codes": ["code1", "code2", ...]
}
```

---

### POST /auth/2fa/verify

Verify 2FA code and enable.

**Request:**
```json
{
  "code": "123456"
}
```

**Response (200 OK):**
```json
{
  "message": "2FA enabled successfully",
  "backup_codes": ["code1", "code2", ...]
}
```

---

### POST /auth/password/reset

Request password reset email.

**Request:**
```json
{
  "email": "user@example.com"
}
```

**Response (200 OK):**
```json
{
  "message": "Password reset email sent"
}
```

---

## 2. User Endpoints

### GET /users/profile

Get current user profile.

**Response (200 OK):**
```json
{
  "id": "user_123",
  "email": "user@example.com",
  "username": "username",
  "full_name": "John Doe",
  "profile_picture_url": "https://...",
  "plan": {
    "id": "plan_123",
    "name": "Professional",
    "monthly_credits": 500
  },
  "credits": {
    "balance": 450,
    "used": 50,
    "next_renewal": "2026-07-20T10:00:00Z"
  },
  "created_at": "2026-06-20T10:00:00Z"
}
```

---

### PATCH /users/profile

Update user profile.

**Request:**
```json
{
  "full_name": "Jane Doe",
  "profile_picture_url": "https://..."
}
```

**Response (200 OK):**
```json
{
  "message": "Profile updated",
  "user": { ... }
}
```

---

### GET /users/credits

Get credit balance.

**Response (200 OK):**
```json
{
  "balance": 450,
  "used": 50,
  "total_lifetime": 500,
  "next_renewal": "2026-07-20T10:00:00Z",
  "plan": "professional"
}
```

---

### GET /users/credits/history

Get credit transaction history.

**Query Parameters:**
- `page` (optional, default: 1)
- `limit` (optional, default: 20, max: 100)
- `type` (optional: purchase, usage, refund, bonus)

**Response (200 OK):**
```json
{
  "transactions": [
    {
      "id": "trans_123",
      "type": "usage",
      "amount": 10,
      "description": "10-second video generation",
      "job_id": "job_456",
      "created_at": "2026-06-20T10:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 45
  }
}
```

---

## 3. Video Generation Endpoints

### POST /videos/generate

Submit a video generation request.

**Request:**
```json
{
  "prompt": "A dog running through a field of sunflowers at sunset",
  "duration_seconds": 10,
  "image_url": "https://...",
  "style": "cinematic",
  "aspect_ratio": "16:9",
  "provider": "kling"
}
```

**Response (201 Created):**
```json
{
  "id": "job_abc123xyz",
  "status": "pending",
  "prompt": "A dog running through a field of sunflowers at sunset",
  "duration_seconds": 10,
  "provider": "kling",
  "credits_cost": 10,
  "credits_remaining": 440,
  "created_at": "2026-06-20T10:30:00Z",
  "estimated_completion": "2026-06-20T10:35:00Z"
}
```

**Errors:**
- `402` - Insufficient credits
- `429` - Rate limit exceeded

---

### GET /videos/{jobId}

Get video job status and details.

**Response (200 OK):**
```json
{
  "id": "job_abc123xyz",
  "status": "completed",
  "prompt": "A dog running through a field of sunflowers at sunset",
  "duration_seconds": 10,
  "provider": "kling",
  "video_url": "https://storage.supabase.io/...",
  "thumbnail_url": "https://storage.supabase.io/...",
  "credits_used": 10,
  "created_at": "2026-06-20T10:30:00Z",
  "started_at": "2026-06-20T10:31:00Z",
  "completed_at": "2026-06-20T10:32:45Z"
}
```

**Status Values:**
- `pending` - Waiting to be processed
- `processing` - Currently generating
- `completed` - Successfully generated
- `failed` - Generation failed
- `canceled` - User canceled

---

### GET /videos

List user's videos with pagination.

**Query Parameters:**
- `page` (optional, default: 1)
- `limit` (optional, default: 20, max: 100)
- `status` (optional: pending, processing, completed, failed)
- `provider` (optional: kling, veo, runway, luma, minimax)
- `sort` (optional: created_at, -created_at)

**Response (200 OK):**
```json
{
  "videos": [
    {
      "id": "job_abc123xyz",
      "status": "completed",
      "prompt": "...",
      "duration_seconds": 10,
      "provider": "kling",
      "thumbnail_url": "https://...",
      "created_at": "2026-06-20T10:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150
  }
}
```

---

### DELETE /videos/{jobId}

Cancel a video generation job.

**Response (200 OK):**
```json
{
  "message": "Job canceled",
  "credits_refunded": 10
}
```

---

### POST /videos/{jobId}/download

Get download URL for completed video.

**Response (200 OK):**
```json
{
  "download_url": "https://storage.supabase.io/...",
  "expires_in": 3600,
  "video_url": "https://storage.supabase.io/...",
  "file_size_bytes": 5242880
}
```

---

## 4. Subscription Endpoints

### GET /subscriptions/plans

List all available plans.

**Response (200 OK):**
```json
{
  "plans": [
    {
      "id": "plan_starter",
      "name": "Starter",
      "description": "Perfect for getting started",
      "price_usd": 19.00,
      "monthly_credits": 150,
      "features": {
        "max_video_length_seconds": 60,
        "api_access": false,
        "priority_processing": false
      }
    },
    {
      "id": "plan_pro",
      "name": "Professional",
      "price_usd": 49.00,
      "monthly_credits": 500,
      "features": {
        "max_video_length_seconds": 60,
        "api_access": true,
        "priority_processing": true
      }
    },
    {
      "id": "plan_enterprise",
      "name": "Enterprise",
      "price_usd": 99.00,
      "monthly_credits": 1200,
      "features": {
        "max_video_length_seconds": 60,
        "api_access": true,
        "priority_processing": true,
        "white_label": true
      }
    }
  ]
}
```

---

### GET /subscriptions/current

Get current subscription details.

**Response (200 OK):**
```json
{
  "id": "sub_123",
  "plan": {
    "id": "plan_pro",
    "name": "Professional",
    "price_usd": 49.00,
    "monthly_credits": 500
  },
  "status": "active",
  "billing_cycle_start": "2026-06-20T00:00:00Z",
  "billing_cycle_end": "2026-07-20T00:00:00Z",
  "next_billing_date": "2026-07-20T00:00:00Z",
  "auto_renew": true,
  "created_at": "2026-06-20T10:00:00Z"
}
```

---

### POST /subscriptions/upgrade

Upgrade to a different plan.

**Request:**
```json
{
  "plan_id": "plan_enterprise"
}
```

**Response (200 OK):**
```json
{
  "message": "Plan upgraded",
  "subscription": { ... },
  "credits_added": 700
}
```

---

### POST /subscriptions/downgrade

Downgrade to a different plan.

**Request:**
```json
{
  "plan_id": "plan_starter"
}
```

**Response (200 OK):**
```json
{
  "message": "Plan downgraded",
  "subscription": { ... },
  "effective_date": "2026-07-20T00:00:00Z"
}
```

---

### POST /subscriptions/cancel

Cancel subscription.

**Response (200 OK):**
```json
{
  "message": "Subscription canceled",
  "canceled_at": "2026-06-20T11:00:00Z",
  "access_until": "2026-07-20T00:00:00Z"
}
```

---

## 5. Payment Endpoints

### POST /payments/initialize

Initialize payment for subscription.

**Request:**
```json
{
  "plan_id": "plan_pro",
  "payment_method": "flutterwave"
}
```

**Response (200 OK):**
```json
{
  "checkout_url": "https://checkout.flutterwave.com/...",
  "reference": "ref_123456",
  "expires_in": 3600
}
```

---

### POST /payments/webhook

Flutterwave webhook endpoint (server-to-server).

**Headers:**
```
X-Webhook-Signature: <hmac_sha256>
```

**Request Body:**
```json
{
  "event": "charge.completed",
  "data": {
    "id": 12345,
    "tx_ref": "order_123456",
    "flw_ref": "FLW123456",
    "status": "successful",
    "amount": 49.00,
    "currency": "USD",
    "customer": {
      "email": "user@example.com"
    }
  }
}
```

**Response (200 OK):**
```json
{
  "message": "Webhook processed"
}
```

---

### GET /payments/status/{ref}

Check payment status.

**Response (200 OK):**
```json
{
  "reference": "ref_123456",
  "status": "successful",
  "amount": 49.00,
  "currency": "USD",
  "subscription_id": "sub_123",
  "created_at": "2026-06-20T10:00:00Z"
}
```

---

## 6. API Keys Endpoints

### POST /api-keys

Create API key.

**Request:**
```json
{
  "name": "My Integration",
  "scopes": ["video:read", "video:create"],
  "expires_in_days": 90
}
```

**Response (201 Created):**
```json
{
  "id": "key_123",
  "key": "sk_live_abc123xyz",
  "name": "My Integration",
  "created_at": "2026-06-20T10:00:00Z",
  "expires_at": "2026-09-18T10:00:00Z"
}
```

**Note:** Key is only shown once on creation.

---

### GET /api-keys

List API keys.

**Response (200 OK):**
```json
{
  "keys": [
    {
      "id": "key_123",
      "name": "My Integration",
      "key_preview": "sk_live_...xyz",
      "last_used_at": "2026-06-20T11:00:00Z",
      "created_at": "2026-06-20T10:00:00Z",
      "expires_at": "2026-09-18T10:00:00Z"
    }
  ]
}
```

---

### DELETE /api-keys/{keyId}

Revoke API key.

**Response (200 OK):**
```json
{
  "message": "API key revoked"
}
```

---

## Error Responses

### Standard Error Format

```json
{
  "status": 400,
  "error": "ERROR_CODE",
  "message": "Human-readable error message",
  "request_id": "req_xyz123",
  "timestamp": "2026-06-20T10:30:00Z"
}
```

### Common Error Codes

| Code | Status | Description |
|------|--------|-------------|
| `INVALID_REQUEST` | 400 | Invalid request parameters |
| `UNAUTHORIZED` | 401 | Invalid or expired token |
| `INSUFFICIENT_CREDITS` | 402 | Not enough credits |
| `FORBIDDEN` | 403 | Permission denied |
| `NOT_FOUND` | 404 | Resource not found |
| `CONFLICT` | 409 | Resource already exists |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Server error |

---

## Rate Limiting

All endpoints are rate-limited per user:

| Plan | Requests/Minute |
|------|----------|
| Free | 10 |
| Starter | 30 |
| Professional | 100 |
| Enterprise | 500+ |

**Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1687258800
```

---

## Pagination

Endpoints that return lists support pagination:

**Query Parameters:**
- `page` - Page number (default: 1)
- `limit` - Items per page (default: 20, max: 100)

**Response:**
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

---

**API Version:** 1.0  
**Last Updated:** June 20, 2026
