# ProFlow — SaaS Engineering Case Study

> **Source code is private** because ProFlow is an active production SaaS product.
> Live product: [proflow.pro](https://www.proflow.pro/)

## Problem

Freelancers manage proposals, deliveries, client communication, and payments across separate tools — spreadsheets, chat apps, banking interfaces, and document folders. This fragmentation increases manual work, reduces project visibility, and makes it hard to track the full commercial lifecycle from proposal to payment.

## Product

ProFlow is a SaaS platform that centralizes the freelance workflow: project management, proposal generation, client management, payment tracking, and AI-assisted features for pricing and proposal writing. The product is live and in active production.

## Architecture

```
┌─────────────────────────────────────────────────┐
│                 Frontend (Vue.js)                 │
│    Project management · Proposals · Clients       │
└──────────────────────┬──────────────────────────┘
                       │ HTTP / WebSocket
┌──────────────────────┴──────────────────────────┐
│            Backend (Django REST Framework)         │
│    REST API · Auth · Payments · AI · Real-time     │
└──────┬──────────┬──────────┬──────────┬─────────┘
       │          │          │          │
┌──────┴───┐ ┌───┴────┐ ┌───┴────┐ ┌───┴────────┐
│PostgreSQL│ │ Redis  │ │ Celery │ │  Channels  │
│  (data)  │ │(cache) │ │(async) │ │(WebSocket) │
└──────────┘ └────────┘ └────────┘ └────────────┘
```

| Layer | Technology |
|---|---|
| Frontend | Vue.js |
| API | Django REST Framework |
| Real-time | Django Channels (WebSockets) |
| Database | PostgreSQL |
| Cache/Queue | Redis |
| Async Workers | Celery |
| Deployment | Railway (backend) + Vercel (frontend) |

## Integrations

| Integration | Purpose |
|---|---|
| OpenAI | AI-assisted proposal generation and pricing suggestions |
| Mercado Pago | Payment processing and webhook notifications |
| OAuth (Google, GitHub) | Social authentication |

No API keys, credentials, or configuration values are disclosed in this case study.

## Engineering Challenges

### Authentication
JWT-based authentication with access and refresh token rotation. OAuth integration with Google and GitHub for social login. Token refresh handled transparently on the frontend.

### Payments
Payment webhooks with idempotency keys to prevent duplicate processing. Payment status reconciliation between the payment provider and internal order state.

### Asynchronous Jobs
Celery workers handle background tasks: email notifications, payment status checks, AI proposal generation. Redis serves as both the Celery broker and the application cache.

### Real-time Behavior
Django Channels with WebSocket protocol for live updates: project status changes, payment notifications, and proposal updates pushed to connected clients without polling.

### AI Integration
OpenAI integration for proposal generation: the system provides context about the project and client, and the AI suggests proposal text and pricing. AI is used as an assistive tool, not an autonomous decision-maker.

### Deployment
Separate deployment pipelines for backend (Railway) and frontend (Vercel). Environment-specific configuration via environment variables. No secrets in the repository.

## Testing

The backend has automated tests covering:
- AI engine logic
- Payment processing and webhooks
- Security and authentication
- State machine transitions
- Signal handlers
- Consent mode handling
- Rate limiting / resilient throttles

Test counts are not disclosed to avoid misrepresentation. The test suite is run locally and in CI.

## Deployment Architecture

| Component | Platform |
|---|---|
| Backend API | Railway |
| Celery workers | Railway |
| Database | Railway (PostgreSQL) |
| Redis | Railway |
| Frontend | Vercel |

No private deployment identifiers, URLs, or configuration values are disclosed.

## Production

ProFlow is a live, private-source SaaS product. It is actively maintained and serves real users.

Customer counts, revenue figures, and user metrics are not disclosed in this case study.

## What I Learned / Engineering Decisions

- **JWT rotation over single tokens:** Refresh token rotation provides better security than long-lived tokens, at the cost of slightly more complex auth flow.
- **WebSocket for real-time:** Django Channels provides real-time updates without client-side polling, but requires Redis as a channel layer — adding infrastructure complexity.
- **Webhook idempotency:** Payment webhooks can be retried by the provider. Idempotency keys prevent duplicate processing and are essential for payment reliability.
- **Separate frontend/backend deployment:** Vercel + Railway split allows independent scaling and deployment of frontend and backend, but requires CORS configuration and API URL management.
- **AI as assistive tool:** Using AI for proposal generation rather than autonomous decision-making keeps the human in the loop and avoids reliability concerns.

## Source Availability

Source code is **private** because ProFlow is an active commercial product.

Live product: [https://www.proflow.pro/](https://www.proflow.pro/)

## License

This case study document is provided for portfolio purposes. The ProFlow product and its source code are not open source.
