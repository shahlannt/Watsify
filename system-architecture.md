# System Architecture

**Architecture:** Modular Monolith  
**Status:** Initial design for Day 1 review

## 1. Overview
The system uses one React application and one Node.js/Express API. The React app contains the business dashboard and public customer storefront. Both web areas and the WhatsApp integration use shared backend services and the same MongoDB database.

Supporting services are Redis, BullMQ, Socket.io, Cloudinary and Meta WhatsApp Cloud API. Microservices are not part of the MVP.

## 2. High-level architecture

```mermaid
flowchart TB
    CustomerWeb[Customer using web storefront]
    BusinessUser[Business owner / staff]
    CustomerWA[Customer using WhatsApp]

    subgraph ReactApp[Single React application]
        Storefront[Public storefront]
        Dashboard[Business dashboard]
    end

    Meta[Meta WhatsApp Cloud API]
    API[Node.js + Express API]

    subgraph Modules[Backend modules and shared services]
        Auth[Authentication and business]
        Catalogue[Products and categories]
        Inventory[Inventory]
        CRM[Customer CRM]
        Cart[Shared cart and checkout]
        Orders[Order management]
        Conversations[Conversation management]
        Analytics[Analytics]
        Notifications[Notifications and automation]
    end

    DB[(MongoDB + Mongoose)]
    Redis[(Redis)]
    Queue[BullMQ workers]
    Socket[Socket.io]
    Cloudinary[Cloudinary image storage]

    CustomerWeb --> Storefront
    BusinessUser --> Dashboard
    Storefront --> API
    Dashboard --> API
    CustomerWA <--> Meta
    Meta <--> API
    API --> Modules
    Modules <--> DB
    API <--> Redis
    Redis --> Queue
    Queue --> Modules
    API <--> Socket
    Catalogue <--> Cloudinary
    Notifications --> Meta
```

## 3. Component responsibilities

### React application
**Business dashboard:** protected routes for authenticated business users; product, category, inventory, customer, order, conversation, analytics, notification and settings screens. The interface must respect owner/staff permissions.

**Public storefront:** public routes identified by business slug; product browsing, product details, cart, guest checkout, order success and tracking. Only safe public data may be exposed.

### Node.js + Express API
Handles authentication, authorization, business management, products, categories, inventory, customers, carts, checkout, orders, WhatsApp webhooks/messaging, conversations, analytics and notifications. API base path: `/api/v1`.

### Shared service layer
Business rules belong in services. Web controllers, dashboard controllers and WhatsApp webhook handlers call the same relevant services. Cart mutation, price/stock validation and order creation must not be implemented separately per channel.

### MongoDB + Mongoose
Stores businesses, users, products, categories, customers, addresses, carts, orders, inventory logs, conversations, messages and supporting records. Every business-owned document contains `businessId`; tenant-scoped queries filter by the correct business.

### Supporting services
- Redis: temporary data and job-processing support.
- BullMQ: background jobs, scheduled work and retries.
- Socket.io: real-time dashboard updates.
- Cloudinary: product image storage.
- Meta WhatsApp Cloud API: inbound and outbound WhatsApp communication.

## 4. Suggested backend organization

```text
backend/
  src/
    config/
    middleware/
    modules/
      auth/
      businesses/
      products/
      categories/
      inventory/
      customers/
      carts/
      checkout/
      orders/
      payments/
      conversations/
      messages/
      analytics/
      notifications/
      whatsapp/
    shared/
    app.js
    server.js
```

This is a proposed logical organization. All folders do not need to be created on Day 1. Modules can contain routes, controllers, services, models and validation as appropriate.

## 5. Main request flows

### Dashboard
1. Owner/staff uses React dashboard.
2. React sends an API request with authentication credentials.
3. Authentication middleware verifies the user.
4. Authorization middleware checks role and permissions.
5. Service performs a tenant-scoped operation using the correct `businessId`.
6. API returns the result.

### Public storefront
1. Customer opens `/store/:businessSlug`.
2. React requests public storefront data using the slug.
3. Backend resolves the business.
4. Backend returns safe public data only.
5. Customer browses and uses cart/checkout APIs.

### WhatsApp
1. Customer sends a WhatsApp message.
2. Meta sends a webhook event to the backend.
3. Backend verifies the request and prevents duplicate processing.
4. Backend identifies business and customer.
5. Handler calls shared customer, catalogue, cart or order services.
6. Backend sends a response through Meta WhatsApp Cloud API.

Webhook routes do not use normal user JWT authentication. They must use Meta verification and signature mechanisms.

## 6. Shared commerce logic
The following operations are shared across web and WhatsApp:
- Customer lookup/creation.
- Product lookup and availability.
- Cart retrieval and mutation.
- Variant validation.
- Price and stock revalidation.
- Checkout calculations.
- Stock reservation.
- Order creation.
- Order status and tracking.

The order source may be `web`, `whatsapp` or `manual`, but the core order-processing rules remain common.

## 7. Security and reliability
- Every business-owned document contains `businessId`.
- Every tenant query enforces the correct `businessId`.
- Public endpoints resolve business by slug and return safe data only.
- Role-based authorization applies to dashboard operations.
- Validate requests using Zod or Joi; apply rate limiting and security headers.
- Verify WhatsApp webhook signatures and process messages idempotently.
- Use MongoDB transactions where appropriate for stock reservation/order operations.
- Use environment variables for secrets; secure file uploads.

## 8. Agreed architecture decisions

| Decision | Approach |
|---|---|
| Architecture | Modular monolith |
| Frontend | One React app: dashboard + storefront |
| Backend | One Node.js + Express API |
| Database | MongoDB + Mongoose |
| Commerce logic | Shared services for web and WhatsApp |
| Initial payment | COD |
| Web checkout | Guest checkout supported |
| Background jobs | Redis + BullMQ |
| Real-time updates | Socket.io |
| Images | Cloudinary |
| WhatsApp | Meta WhatsApp Cloud API |
| Initial language | JavaScript |

Do not introduce microservices or separate channel-specific order-processing backends. AI features, online payments, shipping integrations, multi-branch support and advanced automation are later enhancements.
