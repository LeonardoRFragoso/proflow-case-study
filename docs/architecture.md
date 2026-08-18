# ProFlow — Architecture Overview

> This document describes the high-level architecture of ProFlow for portfolio purposes.
> No source code, credentials, or private implementation details are disclosed.

## System Diagram

```
                    ┌─────────────────────┐
                    │      Browser         │
                    │   (Vue.js SPA)       │
                    └──────────┬──────────┘
                               │
                    HTTPS / WSS│
                               │
          ┌────────────────────┴────────────────────┐
          │           Vercel (Frontend CDN)          │
          │      Vue.js static build + routing       │
          └────────────────────┬────────────────────┘
                               │
                    REST API   │   WebSocket
                               │
          ┌────────────────────┴────────────────────┐
          │         Railway (Backend)                │
          │    Django REST Framework + Channels      │
          │                                         │
          │  ┌─────────┐  ┌──────────┐  ┌────────┐ │
          │  │  Auth   │  │ Payments │  │   AI   │ │
          │  │ (JWT)   │  │ (Webhook)│  │(OpenAI)│ │
          │  └─────────┘  └──────────┘  └────────┘ │
          │  ┌─────────┐  ┌──────────┐  ┌────────┐ │
          │  │Projects │  │ Proposals│  │ Clients│ │
          │  └─────────┘  └──────────┘  └────────┘ │
          └──────┬───────────┬───────────┬─────────┘
                 │           │           │
          ┌──────┴────┐ ┌───┴─────┐ ┌───┴──────┐
          │PostgreSQL │ │  Redis  │ │  Celery  │
          │ (primary) │ │(cache + │ │ (workers)│
          │           │ │ channel │ │          │
          │           │ │  layer) │ │          │
          └───────────┘ └─────────┘ └──────────┘
```

## Component Responsibilities

| Component | Responsibility |
|---|---|
| Vue.js Frontend | SPA rendering, state management, WebSocket client |
| Django REST API | Business logic, REST endpoints, authentication |
| Django Channels | WebSocket consumers for real-time updates |
| PostgreSQL | Primary data store (projects, clients, proposals, payments) |
| Redis | Cache layer, Celery broker, Channels channel layer |
| Celery | Async task execution (emails, AI generation, payment checks) |

## External Integrations

| Service | Integration Point | Protocol |
|---|---|---|
| OpenAI | AI proposal generation | REST API |
| Mercado Pago | Payment processing | REST API + Webhooks |
| Google OAuth | Social authentication | OAuth 2.0 |
| GitHub OAuth | Social authentication | OAuth 2.0 |

## Data Flow Examples

### Proposal Creation
1. User creates proposal via Vue.js frontend
2. Frontend sends POST to Django REST API
3. API persists proposal to PostgreSQL
4. If AI assist requested: Celery task calls OpenAI API
5. AI suggestion returned via WebSocket (Channels)
6. User reviews and edits proposal

### Payment Webhook
1. Mercado Pago sends webhook to Django REST API
2. API validates webhook signature
3. API checks idempotency key in Redis
4. If not duplicate: updates payment status in PostgreSQL
5. WebSocket notification sent to connected clients via Channels
6. Celery task sends confirmation email
