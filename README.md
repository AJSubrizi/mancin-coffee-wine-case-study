# Mancin Coffee & Wine — Case Study

> Full-stack commerce platform for a local wine, coffee, and specialty goods business.  
> Built with Next.js, TypeScript, Prisma, PostgreSQL, AI-assisted product guidance, admin inventory workflows, order management, and VPS deployment support.

[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB)](https://react.dev/)
[![Prisma](https://img.shields.io/badge/Prisma-6-2D3748)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791)](https://www.postgresql.org/)
[![Bun](https://img.shields.io/badge/Bun-runtime-black)](https://bun.sh/)

## Overview

Mancin Coffee & Wine is a production-oriented web platform for a hospitality/retail business that combines a public brand website, an online product catalog, cart/order flows, admin stock management, upload tooling, notifications, and an AI-powered assistant for wine and coffee recommendations.

The original source code is private because it belongs to an active client/business project. This public repository documents the architecture, product decisions, and technical implementation without exposing proprietary source code or credentials.

## Product Scope

The platform solves four concrete business problems:

| Area | Problem | Solution |
|---|---|---|
| Brand presence | The business needs a premium digital storefront for wine, coffee, and local products. | Responsive Next.js website with curated sections, SEO metadata, image optimization, and structured navigation. |
| Product sales | Customers need to browse products and place pickup/delivery orders. | Catalog with category filtering, stock visibility, persistent cart, order checkout, and delivery rules. |
| Operations | Staff need to manage products, images, inventory, and orders without touching the database. | Admin panel with authenticated product CRUD, image upload, stock updates, order status management, and password change flow. |
| Customer guidance | Wine/coffee selection is consultative and benefits from expert advice. | AI assistant backed by live catalog data, fallback logic, recommendation prompts, and rate limiting. |

## Screenshots

| Homepage | Catalog | Admin Panel |
|---|---|---|
| ![Mancin Coffee & Wine homepage](screenshots/homepage.png) | ![Mancin product catalog and cart experience](screenshots/catalog.png) | ![Mancin admin panel for product and order management](screenshots/admin-panel.png) |

## Architecture

```mermaid
graph TD
    Browser[Customer / Admin Browser]

    subgraph NextApp[Next.js Application]
        Pages[App Router Pages]
        API[Route Handlers]
        Catalog[Catalog UI]
        Cart[Zustand Cart Store]
        Admin[Admin Panel]
        Assistant[AI Assistant UI]
    end

    subgraph Data[Data Layer]
        Prisma[Prisma Client]
        Postgres[(PostgreSQL)]
        Uploads[Local Upload Storage]
    end

    subgraph External[External Services]
        Groq[Groq LLM API]
        Telegram[Telegram Bot API]
        Resend[Resend Email API]
    end

    subgraph Infra[Runtime / Infrastructure]
        Bun[Bun Runtime]
        Caddy[Caddy Reverse Proxy]
        VPS[VPS / Linux Host]
    end

    Browser --> Pages
    Pages --> Catalog
    Pages --> Admin
    Pages --> Assistant
    Catalog --> Cart
    Admin --> API
    Cart --> API
    Assistant --> API
    API --> Prisma
    Prisma --> Postgres
    API --> Uploads
    API --> Groq
    API --> Telegram
    API --> Resend
    Caddy --> Bun
    Bun --> NextApp
    VPS --> Caddy
```

## Tech Stack

| Layer | Technology | Why it was chosen |
|---|---|---|
| Framework | Next.js App Router | Unified frontend/backend surface, SEO-friendly pages, route handlers for APIs. |
| Language | TypeScript | Strong typing for product/order models and API boundaries. |
| Runtime | Bun | Fast local development and production start script. |
| UI | Tailwind CSS, shadcn/ui, Radix primitives | Accessible UI, consistent design system, fast iteration. |
| State | Zustand with persistence | Lightweight cart state persisted across sessions without Redux overhead. |
| ORM | Prisma | Type-safe PostgreSQL access, schema-first workflow, database indexes. |
| Database | PostgreSQL 16 | Reliable relational model for products, orders, and settings. |
| AI | Groq LLM API | Low-latency product recommendation assistant with catalog-aware prompts. |
| Notifications | Telegram Bot API, optional Resend email | Immediate operational alerts for new orders and contact messages. |
| Deployment | Caddy reverse proxy + standalone Next.js build | Simple VPS deployment with reverse proxy headers and production build output. |

## Key Features

### Public Website

- Premium landing page with wine/coffee brand positioning.
- Responsive navigation with desktop/mobile states.
- SEO support through Next.js metadata and sitemap generation.
- Cookie/privacy pages for compliance-oriented presentation.
- Image-heavy storefront optimized with `next/image`.

### Product Catalog

- Category groups for wines, spirits, beer, coffee, teas, and business supplies.
- Product detail modal with domain-specific fields: producer, region, vintage, grape, alcohol content, format, suggested pairing, and tasting notes.
- Stock badges: available, low stock, out of stock.
- Pagination and category filtering through API query params.
- Server-side cache headers for catalog reads.

### Cart and Orders

- Persistent cart powered by Zustand.
- Quantity clamping against available stock.
- Pickup and delivery modes.
- Delivery restrictions for supported cities.
- Server-side price validation: the API recalculates totals from database prices instead of trusting client-submitted prices.
- Transactional order creation with atomic stock decrement.
- Race-condition guard: stock update uses `quantity >= requestedQuantity` before decrementing.

### Admin Operations

- Admin session protected via httpOnly cookie.
- HMAC-signed session token with expiration.
- Product CRUD with dynamic fields based on category type.
- Image upload endpoint with MIME/type validation and 5MB size limit.
- Order list and order status management.
- Admin password change flow.

### AI Product Assistant

- Catalog-aware assistant using live in-stock product data.
- Product cache with TTL to avoid database overuse.
- Rate limiting per IP to protect the AI endpoint.
- Maximum message length guard.
- Groq LLM integration with deterministic fallback recommendations if the API key is unavailable.
- Domain-specific fallback logic for lunch, dinner, digestifs, coffee, delivery, and general product selection.

### Notifications

- Telegram notifications for new contact messages and orders.
- Automatic handling of Telegram group-to-supergroup migration.
- Optional email notifications through Resend.
- HTML escaping for notification payloads.

## Database Model

```mermaid
erDiagram
    Product ||--o{ OrderItem : contains
    Order ||--o{ OrderItem : includes
    Setting {
        string key PK
        string value
    }
    Product {
        int id PK
        string name
        string description
        float price
        string category
        string image
        int quantity
        boolean inStock
        string producer
        string alcoholContent
        string region
        string vintage
        string grape
        string format
        string suggestedPairing
        string note
        datetime createdAt
        datetime updatedAt
    }
    Order {
        int id PK
        string customerName
        string customerSurname
        string customerPhone
        string deliveryType
        string deliveryAddress
        string deliveryCity
        string paymentMethod
        float deliveryFee
        string status
        float total
        datetime createdAt
    }
    OrderItem {
        int id PK
        int orderId FK
        int productId FK
        string productName
        float productPrice
        int quantity
    }
```

## API Surface

| Endpoint | Method | Purpose | Protection |
|---|---:|---|---|
| `/api/products` | `GET` | Public catalog with pagination/category filtering. | Public |
| `/api/products` | `POST` | Create product. | Admin cookie |
| `/api/products/:id` | `PUT/DELETE` | Update/delete product. | Admin cookie |
| `/api/orders` | `GET` | List orders. | Admin cookie |
| `/api/orders` | `POST` | Create customer order. | Public with validation |
| `/api/orders/:id` | `PATCH` | Update order status. | Admin cookie |
| `/api/upload` | `POST` | Upload product image. | Admin cookie |
| `/api/contact` | `POST` | Submit contact request. | Public with validation |
| `/api/chat` | `POST` | AI recommendation assistant. | Public with rate limiting |
| `/api/admin/login` | `POST` | Admin login. | Password-based |
| `/api/admin/logout` | `POST` | Clear admin session cookie. | Admin cookie |
| `/api/admin/change-password` | `POST` | Rotate admin password. | Admin cookie |

## Implementation Highlights

### Transactional Order Flow

The order endpoint does not trust client-side prices. It fetches products from the database, maps the requested items against canonical product records, recalculates subtotal, adds delivery fee server-side, creates the order, and decrements stock inside a database transaction.

This protects against:

- manipulated product prices from the client;
- invalid product IDs;
- stale cart data;
- race conditions where two customers try to buy the last unit at the same time.

### Catalog-Aware AI Assistant

The AI assistant uses the current product catalog as context, but keeps a short TTL cache to avoid unnecessary database reads. If the LLM API is not configured or fails, the platform returns a deterministic fallback answer based on the user intent and product categories.

This means the assistant degrades gracefully instead of breaking the customer experience.

### Admin Session Design

Admin access is handled through a signed httpOnly cookie rather than localStorage. The token contains a timestamp and HMAC signature, expires after 24 hours, and is validated on protected route handlers.

## Testing

The project includes Bun-based integration tests for the API surface:

- product catalog reads;
- admin-protected product mutations;
- admin-protected order listing;
- order validation;
- contact form validation;
- admin login cookie behavior;
- upload protection;
- chat endpoint validation.

## Deployment Model

```mermaid
graph LR
    User[User] --> Caddy[Caddy :81]
    Caddy --> Next[Next.js standalone server :3000]
    Next --> DB[(PostgreSQL 16)]
    Next --> Uploads[public/uploads]
    Next --> APIs[Groq / Telegram / Resend]
```

The app is prepared for VPS deployment with:

- standalone Next.js build output;
- Bun production start script;
- Caddy reverse proxy config;
- PostgreSQL via Docker Compose;
- persistent upload directory;
- environment-driven external integrations.

## Engineering Decisions

### Why a Next.js monolith?

The project needs SEO pages, catalog UI, admin workflows, route handlers, and order APIs. A monolith keeps deployment simple while still allowing clean separation between UI components, route handlers, Prisma models, and operational utilities.

### Why Zustand for cart state?

Cart behavior needs to be simple, fast, and persistent. Zustand avoids Redux boilerplate while supporting persistence and hydration control, which matters for Next.js client rendering.

### Why server-side price validation?

E-commerce flows must treat client data as untrusted. The order API recalculates all prices from database records and performs stock decrement inside a transaction.

### Why deterministic AI fallbacks?

AI integrations can fail due to missing API keys, provider downtime, timeout, or quota. The assistant is designed to keep answering useful domain-specific questions even when the LLM layer is unavailable.

## Roadmap

- Replace floating prices with integer cents or Decimal for exact money handling.
- Move upload storage from local disk to object storage for horizontal scalability.
- Add structured logging and request IDs across route handlers.
- Add order confirmation SMS/WhatsApp integration.
- Add admin analytics dashboard for revenue and product velocity.
- Add full Playwright E2E tests for catalog, checkout, and admin flows.
- Introduce Prisma migrations in CI/CD instead of manual database push.

## What This Demonstrates

This project demonstrates practical full-stack engineering:

- real business workflow modeling;
- production-minded API validation;
- transactional consistency with Prisma/PostgreSQL;
- admin authentication and protected operations;
- AI integration with graceful degradation;
- deployment awareness for VPS environments;
- customer-facing UX and operational tooling in one system.

## Repository Note

This is a public case study. The source code remains private because the project is tied to a real business implementation.

For a technical walkthrough, architecture discussion, or demo, contact the author.

## Author

**AJ Subrizi**  
GitHub: [@AJSubrizi](https://github.com/AJSubrizi)
