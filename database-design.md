# Database Design

**Database:** MongoDB  
**ODM:** Mongoose  
**Tenant boundary:** `businessId`

## 1. Design principles
1. Every business-owned document contains `businessId`.
2. Every tenant-scoped query filters by the correct `businessId`.
3. Customer identity is unique within a business using `businessId + normalizedPhone`.
4. The active cart is shared between WhatsApp and web for the same customer/business.
5. Orders preserve product, price and address snapshots.
6. Every stock movement is recorded.
7. Historical orders remain valid if a product is deleted.
8. Client-provided price and stock values are never authoritative.

## 2. Collections

| # | Collection | Purpose |
|---:|---|---|
| 1 | `businesses` | Registered businesses and settings |
| 2 | `users` | Owners and staff |
| 3 | `products` | Catalogue and variants |
| 4 | `categories` | Product categories |
| 5 | `customers` | Customer profiles and identity |
| 6 | `addresses` | Customer delivery addresses |
| 7 | `carts` | Active and historical carts |
| 8 | `orders` | Web, WhatsApp and manual orders |
| 9 | `inventorylogs` | Stock movement history |
| 10 | `conversations` | Customer conversations |
| 11 | `messages` | Incoming and outgoing messages |
| 12 | `notifications` | Business/user notifications |
| 13 | `coupons` | Discount coupon definitions |
| 14 | `returns` | Return/refund requests |
| 15 | `auditlogs` | Relevant user action records |

## 3. Required field outline

The following lists the fields identified in the project specification. Exact Mongoose types, validation, optionality and nested schemas will be finalized during implementation.

### businesses
`name`, `slug`, `email`, `phone`, `logo`, `address`, `settings`, WhatsApp identifiers, `status`.

### users
`businessId`, `name`, `email`, `passwordHash`, `role`, `permissions`, `status`.

### products
`businessId`, `categoryId`, `name`, `description`, `SKU`, `images`, `price`, `variants`, `active`.

### categories
Business-scoped category records used to organize products. The initial specification does not prescribe a complete category field list.

### customers
`businessId`, `name`, `normalizedPhone`, `email`, `whatsappOptIn`, `totalOrders`, `totalSpent`, `tags`.

Customer identity is scoped by `businessId + normalizedPhone`.

### addresses
`businessId`, `customerId`, `fullName`, `phone`, `addressLine1`, `addressLine2`, `city`, `state`, `postalCode`, `country`, `isDefault`.

### carts
`businessId`, `customerId`, `channel`, `items`, `couponCode`, `status`, `expiresAt`.

Each cart item: `productId`, `variantSku`, `productNameSnapshot`, `imageSnapshot`, `quantity`, `unitPriceSnapshot`.

Rules: one active cart per customer/business; same cart works across WhatsApp and web; price snapshots are for display only; revalidate price and stock during checkout.

### orders
`businessId`, `customerId`, `orderNumber`, `source`, `items`, `addressSnapshot`, `pricing`, `payment`, `status`, `stockStatus`, `notes`, timestamps.

Source values: `web`, `whatsapp`, `manual`.

Initial payment: `method: COD`, `status: pending`.

Initial statuses: `pending_confirmation`, `confirmed`, `processing`, `shipped`, `delivered`, `cancelled`.

Stock reservation must be transactional where supported.

### inventorylogs
`businessId`, `productId`, `variantSku`, `type`, `quantity`, `referenceId`, `reason`, `createdBy`, `createdAt`.

Movement types: `stock_in`, `stock_reserved`, `stock_released`, `stock_sold`, `adjustment`.

### conversations
`businessId`, `customerId`, `channel`, `whatsappContactId`, `assignedTo`, `status`, `lastMessageAt`, `unreadCount`.

### messages
`businessId`, `conversationId`, `direction`, `messageType`, `content`, `whatsappMessageId`, `status`, `senderType`, `createdAt`.

### notifications
`businessId`, `userId`, `type`, `content`, `readAt`.

### coupons
`businessId`, `code`, `discountType`, `value`, `expiry`, `usageLimit`.

### returns
`businessId`, `orderId`, `reason`, `status`, `resolution`.

### auditlogs
`businessId`, `actorId`, `action`, `resourceId`, `timestamp`.

## 4. Relationships

| Parent | Relationship | Child | Reference / rule |
|---|---|---|---|
| Business | One-to-many | Users | User has `businessId` |
| Business | One-to-many | Products | Product has `businessId` |
| Business | One-to-many | Categories | Category is business-scoped |
| Business | One-to-many | Customers | Customer has `businessId` |
| Customer | One-to-many | Addresses | Address has `customerId` |
| Customer | One-to-many | Carts | Cart has `customerId`; one active per business/customer |
| Customer | One-to-many | Orders | Order has `customerId` |
| Customer | One-to-many | Conversations | Conversation has `customerId` |
| Category | One-to-many | Products | Product has `categoryId` |
| Product | One-to-many | Inventory logs | Inventory log has `productId` |
| Cart | Converts to | Order | Checkout creates an order from cart |
| Order | One-to-many | Returns | Return has `orderId` |
| Conversation | One-to-many | Messages | Message has `conversationId` |
| User | One-to-many | Conversations handled | Conversation has `assignedTo` |
| User | One-to-many | Audit logs created | Audit log has `actorId` |

References between business-owned records must not allow cross-business access. Verify that referenced records belong to the same `businessId`.

## 5. Relationship diagram

```mermaid
erDiagram
    BUSINESS ||--o{ USER : has
    BUSINESS ||--o{ PRODUCT : owns
    BUSINESS ||--o{ CATEGORY : owns
    BUSINESS ||--o{ CUSTOMER : owns
    BUSINESS ||--o{ ORDER : owns
    BUSINESS ||--o{ CART : owns
    BUSINESS ||--o{ CONVERSATION : owns
    CATEGORY ||--o{ PRODUCT : categorizes
    CUSTOMER ||--o{ ADDRESS : has
    CUSTOMER ||--o{ CART : uses
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER ||--o{ CONVERSATION : starts
    PRODUCT ||--o{ INVENTORYLOG : records
    CART ||--o| ORDER : converts_to
    ORDER ||--o{ RETURN : may_have
    CONVERSATION ||--o{ MESSAGE : contains
    USER ||--o{ CONVERSATION : handles
    USER ||--o{ AUDITLOG : creates
```

## 6. Index requirements

| Collection | Index |
|---|---|
| businesses | Unique `slug` |
| users | Unique `businessId + email` |
| products | `businessId + SKU` |
| products | `businessId + categoryId` |
| customers | Unique `businessId + normalizedPhone` |
| orders | Unique `businessId + orderNumber` |
| orders | `businessId + status + createdAt` |
| carts | `businessId + customerId + status` |
| conversations | `businessId + customerId` |
| messages | Unique WhatsApp message ID when present |
| inventorylogs | `businessId + productId + createdAt` |
| products | Text-search index |

Do not use TTL indexes for permanent business records.

## 7. Data integrity and lifecycle rules

### Tenant isolation
Every business-owned document contains `businessId`. All reads, updates and deletes enforce tenant scope. A client-supplied business ID is not proof of authorization.

### Customer identity
Resolve customers using business plus normalized phone number so WhatsApp and web activity can map to one customer record.

### Cart and order snapshots
Cart snapshots are for display. Checkout re-fetches current product price and stock. Orders preserve product, price and address snapshots so historical information remains valid after later changes.

### Stock lifecycle
Checkout validates and reserves stock atomically. Cancellation or expired reservations release stock safely. Every stock movement creates an inventory log. Use transactions where supported.

### COD lifecycle
COD payment status remains pending until collection is confirmed.

### WhatsApp idempotency
Verify and deduplicate webhook messages. Retries must not create duplicate messages, cart changes or orders.

## 8. Details to finalize during implementation
The specification identifies collections, required fields, relationships and indexes, but does not define every Mongoose type, enum, optional field, delete policy or nested schema. Finalize and review those details when implementing each model rather than guessing in this planning document.
