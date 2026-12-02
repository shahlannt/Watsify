# WhatsApp Commerce

**Type:** Full-Stack SaaS Application  
**Architecture:** Modular Monolith  
**Status:** Not started — Day 1: Architecture and Requirement Analysis

## Overview
WhatsApp Commerce is a multi-tenant business and order management platform for small businesses. Businesses manage products, inventory, customers, orders, conversations and sales analytics through a web dashboard. Customers discover products and order through WhatsApp or a public web storefront.

Both channels use the same backend, database, product catalogue, customer records, cart services and order-processing logic.

## Problem statement
Small businesses may receive orders through multiple channels while maintaining product, stock, customer and order information separately. This can create duplicated records and inconsistent inventory or order information. WhatsApp Commerce provides one central platform for business operations while allowing customers to order through WhatsApp or the web.

## Objectives
- Isolate data for multiple registered businesses.
- Support owner and staff accounts with role-based permissions.
- Manage products, categories, variants, pricing and inventory.
- Maintain customer profiles and purchase history.
- Support ordering through web and WhatsApp.
- Share customer identity and active cart across channels.
- Support guest web checkout using Cash on Delivery (COD).
- Manage orders, stock reservation/release and COD collection status.
- Provide a WhatsApp conversation inbox, analytics and notifications.
- Enforce tenant isolation, validation, webhook verification and idempotent processing.

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | Node.js + Express.js |
| Database / ODM | MongoDB + Mongoose |
| Authentication | JWT + bcrypt |
| Real-time updates | Socket.io |
| Background jobs | Redis + BullMQ |
| WhatsApp | Meta WhatsApp Cloud API |
| Image storage | Cloudinary |
| Charts | Recharts |
| Testing | Jest + Supertest |
| API testing | Postman |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Deployment | Cloud hosting |

Use JavaScript initially.

## Main modules
1. Authentication and business management
2. Product catalogue and inventory
3. Customer CRM
4. WhatsApp product discovery
5. Shopping cart and checkout
6. Order management
7. Payment management
8. WhatsApp conversation management
9. Business analytics
10. Notifications and automation
11. Security and reliability
12. Testing and deployment

## Core business rules
- Every business-owned document contains `businessId`.
- Every tenant-scoped database operation enforces the correct `businessId`.
- Owner has full business management access; staff access is permission-based.
- Customer identity is scoped by `businessId + normalizedPhone`.
- One active cart exists per customer/business and is shared across channels.
- Web checkout supports guests without mandatory account creation.
- COD is the initial payment method; payment remains pending until collection is confirmed.
- The server re-fetches authoritative product price and stock at checkout. Client values are not trusted.

## MVP boundaries
The MVP includes business registration/profile, product and inventory management, customer management, web storefront and guest COD checkout, WhatsApp product discovery and ordering, shared customer/cart/backend logic, order dashboard, stock reservation/release, conversation management, basic staff permissions, database-backed analytics, notification retries, tenant isolation, deployment and documentation.

Outside the initial MVP: AI chatbot/recommendations, online payments, shipping provider integrations, multi-branch management, advanced analytics, advanced staff permissions and complex automation.

## 30-day plan

| Days | Phase |
|---|---|
| 1–2 | Architecture, database design, wireframes and setup |
| 3–5 | Authentication and business management |
| 6–8 | Products, categories and inventory |
| 9–10 | Customer CRM |
| 11–13 | Shared cart, checkout and order processing |
| 14–15 | Analytics |
| 16–19 | WhatsApp API and webhook integration |
| 20–22 | WhatsApp ordering and conversation inbox |
| 23–24 | Notifications and background jobs |
| 25–27 | Security, testing and bug fixes |
| 28–30 | Deployment, documentation and demonstration |

**Milestones:** Day 10 — auth/products/inventory/customers; Day 15 — web storefront/shared cart/COD/order management/analytics; Day 22 — WhatsApp integration/ordering/inbox; Day 30 — deployed MVP, tests, documentation and demo.

## Day 1 deliverables
- `README.md`
- `docs/system-architecture.md`
- `docs/database-design.md`
- `docs/user-workflows.md`

Do not begin feature implementation until the Day 1 architecture deliverables have been reviewed.

## Development standards
Use a modular monolith. Separate routes, controllers, services, models and validation. Keep business logic in services; controllers handle HTTP. Validate input, handle errors consistently, avoid duplicated channel logic, keep secrets in environment variables, write meaningful Git commits and test critical functionality. Do not mark features complete without testing.
