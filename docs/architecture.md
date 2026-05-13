# Architecture Deep Dive

This document describes the architecture of the Mancin Coffee & Wine platform based on the private source implementation.

## 1. System Context

The platform is designed for a business that sells wine, coffee products, spirits, and selected food products. The business needs a digital storefront, product catalog, cart/order flow, admin inventory tooling, customer contact handling, and a recommendation assistant.

The system is not a generic demo. It maps to real operational needs:

- customers browse products and place pickup/delivery orders;
- staff manage catalog, inventory, orders, and images;
- the business receives order/contact notifications immediately;
- the AI assistant helps users select wines or coffee products from the actual inventory.

## 2. High-Level Components

```mermaid
graph TD
    subgraph Client Layer
        Website[Public Website]
        Catalog[Catalog + Product Detail]
        Cart[Persistent Cart]
        AdminUI[Admin Panel]
        ChatUI[AI Assistant]
    end

    subgraph Application Layer
        NextPages[Next.js App Router Pages]
        RouteHandlers[Next.js Route Handlers]
        Auth[Admin Auth Utility]
        Notifications[Notification Utility]
    end

    subgraph Persistence Layer
        Prisma[Prisma Client]
        Postgres[(PostgreSQL)]
        Uploads[Filesystem Uploads]
    end

    subgraph External Integrations
        Groq[Groq API]
        Telegram[Telegram Bot]
        Resend[Resend Email]
    end

    Website --> NextPages
    Catalog --> RouteHandlers
    Cart --> RouteHandlers
    AdminUI --> Auth
    AdminUI --> RouteHandlers
    ChatUI --> RouteHandlers
    RouteHandlers --> Prisma
    Prisma --> Postgres
    RouteHandlers --> Uploads
    RouteHandlers --> Notifications
    Notifications --> Telegram
    Notifications --> Resend
    RouteHandlers --> Groq
```

## 3. Domain Model

The core domain is intentionally compact:

- `Product`: catalog item with wine/coffee-specific metadata and stock data;
- `Order`: customer purchase request with delivery/pickup mode;
- `OrderItem`: snapshot of purchased product data at the time of order;
- `Setting`: key-value store for application-level configuration.

The `OrderItem` stores product name and price as a snapshot. This is important because product prices/names can change later, but historical orders must remain auditable.

## 4. Product Catalog Architecture

The catalog is a client-side interactive section backed by the `/api/products` route.

Key characteristics:

- category filtering uses query params;
- pagination defaults to 24 products per page;
- API responses include `total`, `page`, `limit`, and `hasMore`;
- public catalog reads use cache-control headers;
- admin product mutations are protected by admin session verification.

The catalog UI groups product categories by business meaning rather than raw database category values:

- Wines: red, white, rosé, sparkling;
- Spirits and beverages;
- Coffee: pods, capsules, ground coffee, beans, herbal teas;
- Business supplies.

## 5. Cart and Order Flow

```mermaid
sequenceDiagram
    participant C as Customer
    participant UI as Cart UI
    participant API as /api/orders
    participant DB as PostgreSQL
    participant N as Notification Service

    C->>UI: Adds products to cart
    UI->>UI: Persist cart with Zustand
    C->>API: Submit order
    API->>DB: Fetch canonical products/prices
    API->>API: Validate customer/delivery/items
    API->>DB: Begin transaction
    API->>DB: Create order + order items
    API->>DB: Atomic stock decrement
    DB-->>API: Commit transaction
    API->>N: Send Telegram/email notification
    API-->>C: Order confirmation
```

The key design decision is to treat the browser cart as a convenience layer only. The API validates everything again:

- customer fields;
- delivery address/city;
- item array;
- product IDs;
- product availability;
- stock quantity;
- price and total.

This is the correct pattern for commerce systems because client-submitted prices are not trustworthy.

## 6. Admin Authentication

Admin authentication uses an httpOnly cookie containing a base64-encoded payload and HMAC signature.

The token format is conceptually:

```text
base64("admin:<timestamp>.<hmac_signature>")
```

The verifier checks:

- cookie presence;
- valid base64 decode;
- payload/signature separator;
- HMAC signature correctness;
- maximum age of 24 hours.

Admin-protected endpoints call the same `verifyAdminSession` utility. This centralizes authentication logic and prevents route-by-route divergence.

## 7. Upload System

The upload endpoint accepts product images and stores them under `public/uploads`.

Validation includes:

- admin session requirement;
- accepted MIME types: JPEG, PNG, WEBP, AVIF;
- maximum file size: 5MB;
- generated unique filename using timestamp + random suffix;
- dedicated upload directory creation.

For a single VPS deployment this is pragmatic. For multi-instance deployments, the roadmap should move uploads to S3-compatible object storage.

## 8. AI Assistant

The assistant is a hybrid of deterministic domain logic and LLM integration.

Flow:

1. The API checks rate limit by IP.
2. The request body is validated.
3. The current in-stock catalog is loaded through Prisma.
4. Results are cached for five minutes.
5. A catalog-aware prompt is sent to Groq if an API key is configured.
6. If Groq is unavailable, deterministic fallback recommendations are returned.

This architecture avoids a common AI product failure: hard dependency on a third-party model. The user still receives helpful answers even if the AI provider is unavailable.

## 9. Notification Architecture

Notifications are fire-and-forget after order creation/contact submission.

Supported channels:

- Telegram Bot API for immediate operational alerts;
- Resend email as optional backup/summary channel.

The notification utility sanitizes HTML-sensitive characters and uses `Promise.allSettled`, so notification failures do not block the core order flow.

## 10. Deployment

The platform is structured for a VPS-style deployment:

- Next.js standalone build;
- Bun execution of the standalone server;
- Caddy reverse proxy on the edge;
- PostgreSQL via Docker Compose;
- file uploads persisted on disk;
- environment variables for integrations.

```mermaid
graph TD
    Internet --> Caddy[Caddy Reverse Proxy]
    Caddy --> Next[Next.js Standalone Server]
    Next --> Postgres[(PostgreSQL Docker Service)]
    Next --> Uploads[public/uploads]
    Next --> Groq[Groq API]
    Next --> Telegram[Telegram API]
    Next --> Resend[Resend API]
```

## 11. Security Considerations

Implemented protections:

- admin routes protected by signed httpOnly cookie;
- upload endpoint protected by admin session;
- file type and size validation;
- server-side order price validation;
- stock decrement in database transaction;
- AI endpoint rate limiting;
- message length cap;
- notification payload HTML escaping.

Recommended future improvements:

- replace fallback/generated admin session secret with required env validation in production;
- move database credentials from compose literals to environment/secrets;
- use integer cents or Decimal for money values;
- add structured logging with request IDs;
- add CSRF protection for admin mutations;
- add object storage for uploads;
- add database migrations pipeline in CI/CD.

## 12. Scalability Notes

The current architecture is suitable for a small/medium local business and optimized for delivery speed. The most important future scaling boundaries are:

- local uploads: move to S3/R2/MinIO;
- in-memory AI rate limiting: move to Redis if multiple instances are deployed;
- local product cache: move to shared cache if horizontal scaling is needed;
- PostgreSQL compose service: migrate to managed Postgres or hardened VPS setup;
- notifications: introduce a queue if volume increases.
