# 🏗️ DLiGHT AI Technical Blueprint v1

**Status:** APPROVED ✅  
**Date:** June 20, 2026  
**Version:** 1.0  

## Executive Summary

DLiGHT AI is a production-ready SaaS platform for AI-powered video generation with subscription-based credits. Users subscribe to plans (Starter $19, Professional $49, Enterprise $99) and consume credits based on video duration (5-60 seconds).

---

## Quick Links

- 📋 [System Architecture](#1-system-architecture)
- 🗄️ [Database Design](#2-database-design)
- 🔌 [API Design](#3-api-design)
- 🔐 [Authentication](#4-authentication-design)
- 💳 [Payments & Subscriptions](#5-payment--subscription-design)
- 🎥 [Video Generation](#6-video-generation-workflow)
- 🚀 [Deployment](#7-deployment-architecture)
- 🛡️ [Security](#8-security-design)
- ⚠️ [Risks & Scaling](#9-risks--scaling-concerns)
- 🗺️ [Roadmap](#10-development-roadmap)

---

## 1. System Architecture

### High-Level Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     CLIENT LAYER                             │
├─────────────────────────────────────────────────────────────┤
│  React Frontend (TypeScript + Tailwind CSS)                  │
│  - Video Editor                                              │
│  - Dashboard                                                 │
│  - Payment UI                                                │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTPS/REST
┌──────────────────────▼──────────────────────────────────────┐
│               API GATEWAY LAYER                              │
├──────────────────────────────────────────────────────────────┤
│  Express.js (Node.js + TypeScript)                           │
│  - Rate Limiting                                             │
│  - Request Validation                                        │
│  - JWT Authentication                                        │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
   ┌────▼─────┐  ┌────▼─────┐  ┌────▼─────┐
   │ Auth Svc │  │Video Svc │  │Payment Svc│
   │          │  │          │  │           │
   └────┬─────┘  └────┬─────┘  └────┬──────┘
        │             │             │
        └─────────────┼─────────────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
   ┌────▼─────┐  ┌────▼──────┐ ┌──▼────────┐
   │PostgreSQL│  │Supabase   │ │External   │
   │Database  │  │Storage    │ │Services   │
   └──────────┘  └───────────┘ └───────────┘
```

### Service Components

| Component | Responsibility | Tech |
|-----------|-----------------|------|
| **Frontend** | UI/UX, state management | React + TypeScript + Tailwind |
| **API Gateway** | Request routing, auth, rate limiting | Express.js |
| **Auth Service** | JWT generation, user sessions | Node.js + jsonwebtoken |
| **Video Service** | Video generation orchestration | Node.js + BullMQ |
| **Payment Service** | Subscription management | Node.js + Flutterwave |
| **Storage Service** | Video uploads/downloads | Supabase Storage |
| **Database** | Persistent data | PostgreSQL 15+ |
| **Message Queue** | Async job processing | BullMQ (Redis) |

---

## 2. Database Design

### Schema Tables

```sql
-- Core Tables
users                    -- User accounts
subscriptions           -- Active subscriptions
plans                   -- Subscription plans
credits                 -- Credit balances
credit_transactions     -- Credit audit trail
video_jobs              -- Video generation jobs
api_keys                -- API authentication
webhooks                -- User webhooks
audit_logs              -- Activity logging
```

### Key Constraints

- **Users**: Email/username unique; soft delete via status
- **Subscriptions**: Only 1 active subscription per user
- **Credits**: Balance never negative; tracked by transaction
- **Video Jobs**: Duration must be 5, 10, 30, or 60 seconds
- **Audit Logs**: All user actions recorded for compliance

### Indexes for Performance

```sql
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_subscriptions_user_id ON subscriptions(user_id);
CREATE INDEX idx_video_jobs_user_id ON video_jobs(user_id);
CREATE INDEX idx_video_jobs_status ON video_jobs(status);
CREATE INDEX idx_video_jobs_created_at ON video_jobs(created_at);
```

---

## 3. API Design

### Authentication Endpoints

```
POST   /api/auth/register          - User registration
POST   /api/auth/login             - User login (returns JWT)
POST   /api/auth/refresh           - Refresh JWT token
POST   /api/auth/logout            - Logout & invalidate token
POST   /api/auth/2fa/enable        - Enable 2FA
POST   /api/auth/password/reset    - Password reset
```

### Video Generation Endpoints

```
POST   /api/videos/generate        - Submit video generation job
GET    /api/videos/{jobId}         - Get job status & details
GET    /api/videos                 - List user's videos
DELETE /api/videos/{jobId}         - Cancel job
POST   /api/videos/{jobId}/download- Get download URL
```

### Subscription Endpoints

```
GET    /api/subscriptions/plans    - List available plans
GET    /api/subscriptions/current  - Get current subscription
POST   /api/subscriptions/upgrade  - Upgrade plan
POST   /api/subscriptions/cancel   - Cancel subscription
```

### Payment Endpoints

```
POST   /api/payments/initialize    - Start payment process
POST   /api/payments/webhook       - Flutterwave webhook
GET    /api/payments/status/{ref}  - Check payment status
```

### Rate Limiting

- **Free tier**: 10 requests/minute
- **Starter plan**: 30 requests/minute
- **Professional plan**: 100 requests/minute
- **Enterprise plan**: 500 requests/minute

---

## 4. Authentication Design

### JWT Token Strategy

**Access Token:**
- Expiry: 1 hour
- Storage: Memory (frontend)
- Algorithm: HS256

**Refresh Token:**
- Expiry: 7 days
- Storage: httpOnly cookie
- Used to obtain new access tokens

### 2FA Implementation

1. User enables 2FA in settings
2. Server generates TOTP secret (QR code)
3. User scans with authenticator app
4. Backup codes generated and displayed
5. On login: 2FA code verification required

### Session Management

```javascript
// Security Headers
helmet() - Security headers
CORS - Cross-origin control
Rate Limiting - Per-user limits
token validation - JWT verification
```

---

## 5. Payment & Subscription Design

### Subscription Plans

| Plan | Cost | Credits | Features |
|------|------|---------|----------|
| **Starter** | $19/month | 150 | Basic generation, 5min max videos |
| **Professional** | $49/month | 500 | Priority processing, API access |
| **Enterprise** | $99/month | 1200 | White-label, webhook support |

### Credit System

**Cost per Duration:**
```
5 seconds   = 5 credits
10 seconds  = 10 credits
30 seconds  = 30 credits
60 seconds  = 60 credits
```

**Renewal Rules:**
- Monthly on billing cycle date
- Unused credits expire after 30 days
- No rollover to next month
- Auto-refund if job fails

### Flutterwave Integration

**Flow:**
1. User selects plan
2. Initialize payment with Flutterwave
3. Redirect to checkout
4. User completes payment
5. Webhook received & verified
6. Create subscription & grant credits

---

## 6. Video Generation Workflow

### Provider Abstraction

Supported providers:
- Kling
- Veo
- Runway
- Luma
- MiniMax

**Routing Logic:**
```
User Request
    ↓
Validate & Debit Credits
    ↓
Create Job Record
    ↓
Queue Job (BullMQ)
    ↓
Background Worker Routes to Provider
    ↓
Provider Processes Video
    ↓
Webhook Callback Updates Status
    ↓
Upload to Supabase Storage
    ↓
Notify User
```

### Job Status Lifecycle

```
pending → processing → completed
              ↓
            failed → (retry 3x) → canceled
```

**Retry Logic:**
- Max retries: 3
- Backoff: 1min, 5min, 15min
- Only transient errors retry

---

## 7. Deployment Architecture

### Stack

```
GitHub (Source Control)
    ↓
GitHub Actions (CI/CD)
    ├─ Test Suite
    ├─ Build Dist
    ├─ Lint & TypeScript Check
    ↓
Render.com
    ├─ Frontend (React SPA)
    ├─ Backend (Express API)
    ├─ PostgreSQL (Managed)
    └─ Redis (for BullMQ)
```

### Environment Variables

See `.env.example` file for complete list including:
- Database credentials
- JWT secrets
- API provider keys
- Flutterwave keys
- Supabase credentials
- Redis URL

---

## 8. Security Design

### Layers

1. HTTPS/TLS Encryption
2. Request Validation (Schema, Size, Type)
3. JWT Authentication
4. RBAC Authorization
5. Rate Limiting
6. SQL Injection Prevention (Parameterized Queries)
7. XSS Prevention (CSP Headers)
8. CSRF Protection (Token-based)
9. Data Encryption at Rest (sensitive fields)

### API Security Headers

```
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Content-Security-Policy: default-src 'self'
Referrer-Policy: strict-origin-when-cross-origin
```

### Password Requirements

- Minimum 12 characters
- Uppercase, lowercase, numbers, special characters
- Bcrypt hashing (salt rounds: 12)
- Rate limit: 5 attempts per 15 minutes

### Webhook Signature Verification

```javascript
HMAC-SHA256 verification on all incoming webhooks
Secret stored securely
Timestamp validation to prevent replay attacks
```

---

## 9. Risks & Scaling Concerns

### High-Risk Items

| Risk | Severity | Mitigation |
|------|----------|------------|
| Provider Outage | HIGH | Failover to secondary provider |
| Payment Fraud | HIGH | Flutterwave 3D Secure + IP verification |
| Video Privacy | HIGH | HTTPS, 30-day expiration, user-only access |
| Token Hijacking | HIGH | Short-lived tokens, refresh rotation |
| Credit Double-Spending | HIGH | DB transactions, row-level locking |
| Data Leak | HIGH | Encryption at rest, GDPR compliance |

### Scaling Solutions

**Database Performance:**
- Connection pooling (max 20)
- Strategic indexing
- Query optimization (EXPLAIN ANALYZE)
- Redis caching layer (future)
- Database sharding by user_id (scale-out)

**Queue Backlog:**
- Concurrent workers (max 10)
- Priority queue (enterprise users first)
- Horizontal scaling on Render
- Queue depth monitoring

**Storage:**
- 30-day video retention
- Archive to S3 Glacier
- CDN distribution (Cloudflare)

### Performance Targets

| Metric | Target |
|--------|--------|
| API Response Time (p99) | <200ms |
| Video Processing (avg) | <5 minutes |
| Database Query (p99) | <50ms |
| Uptime | 99.9% |
| Queue Latency | <2 minutes |

---

## 10. Development Roadmap

### Phase 1: Foundation (Weeks 1-4)
- [ ] Project setup & monorepo scaffolding
- [ ] PostgreSQL schema creation
- [ ] JWT authentication (register/login)
- [ ] User profile management
- [ ] Render deployment pipeline

**Deliverable:** Functional auth system

### Phase 2: Video Generation (Weeks 5-8)
- [ ] API: POST /api/videos/generate
- [ ] Provider abstraction layer
- [ ] Kling provider integration
- [ ] Credit debit/refund system
- [ ] BullMQ job queue

**Deliverable:** Users can generate videos

### Phase 3: Payments (Weeks 9-12)
- [ ] Flutterwave integration
- [ ] Subscription plans CRUD
- [ ] Credit renewal automation
- [ ] Payment webhooks
- [ ] Invoice generation

**Deliverable:** Paid subscriptions working

### Phase 4: Frontend (Weeks 13-16)
- [ ] React dashboard
- [ ] Video editor UI
- [ ] Job status polling
- [ ] Video gallery
- [ ] Account settings

**Deliverable:** Complete user interface

### Phase 5: Multi-Provider (Weeks 17-20)
- [ ] Veo provider integration
- [ ] Runway provider integration
- [ ] Luma provider integration
- [ ] MiniMax provider integration
- [ ] Provider selection logic

**Deliverable:** Multi-provider support

### Phase 6: Polish (Weeks 21-24)
- [ ] Performance optimization
- [ ] Security hardening
- [ ] Unit/integration tests (>80% coverage)
- [ ] Documentation
- [ ] Monitoring & alerting

**Deliverable:** Production-ready application

### Phase 7: Advanced (Post-Launch)
- [ ] 2FA enablement
- [ ] API keys & webhooks
- [ ] White-label (Enterprise)
- [ ] Analytics dashboard
- [ ] Mobile app (PWA/Native)

---

## Success Criteria

### MVP Validation
- ✅ Users can register and log in
- ✅ Users can subscribe to plans
- ✅ Users can generate videos
- ✅ Credit system works correctly
- ✅ Videos stored and retrievable
- ✅ System handles 100 concurrent users

### Production Readiness
- ✅ 99.9% uptime
- ✅ <200ms API response time (p99)
- ✅ <5min video generation (avg)
- ✅ >80% test coverage
- ✅ Security audit passed
- ✅ GDPR compliance

### Business Metrics
- ✅ 1,000+ signups (month 1)
- ✅ 20% conversion to paid
- ✅ <5% churn rate
- ✅ LTV:CAC ratio > 3:1

---

## Infrastructure Costs (Monthly)

| Component | Cost |
|-----------|------|
| Render (Backend + Frontend) | $25-50 |
| PostgreSQL (Managed) | $15-30 |
| Redis/BullMQ | $5-10 |
| Supabase Storage | $5-20 |
| AI Provider APIs | $500-2000 |
| Domain/SSL | $15 |
| Monitoring | $20-50 |
| **Total** | **~$585-2,175** |

---

## Approval Sign-Off

- [ ] Stakeholders approve architecture
- [ ] Database schema approved
- [ ] API design approved
- [ ] Security review completed
- [ ] Cost estimates accepted
- [ ] Timeline realistic
- [ ] Risk mitigation acceptable
- [ ] Technology stack approved

**Once approved, Phase 1 implementation begins immediately.**

---

**Blueprint Version:** 1.0  
**Last Updated:** June 20, 2026  
**Status:** READY FOR IMPLEMENTATION ✅
