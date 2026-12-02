# User Workflows

## 1. Actors
- **Business owner:** registers a business and manages operations.
- **Staff member:** performs tasks allowed by assigned permissions.
- **Customer:** browses products and orders through web or WhatsApp.
- **System:** validates requests, manages shared data, processes orders and sends notifications.
- **Meta WhatsApp Cloud API:** delivers WhatsApp messages and webhook events.

## 2. Workflow A — Business registration and setup
1. Business owner registers a business.
2. System creates the business record.
3. System creates the owner user associated with that business.
4. Owner signs in and manages the business profile.
5. Owner creates product categories.
6. Owner adds products, variants, prices and available stock.
7. Owner creates staff accounts and assigns restricted permissions where required.

**Rules:** Business data is isolated. Owner has full business management access. Staff access is permission-based. Business-owned records are scoped using `businessId`.

## 3. Workflow B — Web order
1. Customer opens the public storefront using the business slug.
2. Storefront loads safe public business and product information.
3. Customer browses products and selects a product/variant.
4. Customer adds items to the shared cart.
5. Customer reviews the cart and updates quantities or removes items as needed.
6. Customer enters delivery details and selects Cash on Delivery.
7. Backend identifies or creates the customer using business plus normalized phone number.
8. Backend re-fetches product data and validates current prices and stock.
9. Backend calculates the total using authoritative server-side data.
10. Backend reserves stock.
11. Backend creates the order with product, price and address snapshots.
12. Order appears in the business dashboard.
13. Customer receives confirmation; business receives a new-order notification.

**Rules:** Guest checkout is supported. The cart is shared with WhatsApp. Never trust browser-supplied prices or stock. COD remains pending until collection is confirmed.

## 4. Workflow C — WhatsApp order
1. Customer sends a WhatsApp message.
2. Meta sends a webhook event to the backend.
3. Backend verifies the request and deduplicates the event.
4. Backend identifies the business and resolves the customer using normalized phone.
5. Backend creates or retrieves the conversation.
6. Backend interprets the request and searches products by name, category or budget.
7. Backend sends product details, images, prices and availability through WhatsApp.
8. Customer selects a product/variant.
9. Backend updates the shared cart using the common cart service.
10. Customer reviews the cart.
11. Backend collects delivery details.
12. Backend validates current prices and stock.
13. Backend reserves stock and creates the order through the shared order-processing service.
14. Customer and business receive confirmation.

**Rules:** Both channels use the same customer, catalogue, cart and order services. Webhook routes do not require normal user JWT authentication. Use Meta verification/signature mechanisms. Duplicate webhook deliveries must not create duplicate actions or orders.

## 5. Workflow D — Order and inventory lifecycle
1. Customer initiates checkout from web or WhatsApp.
2. Backend validates product availability and authoritative prices.
3. Backend reserves stock atomically where supported.
4. Backend creates the order.
5. Order begins in the appropriate initial state, including `pending_confirmation` where used.
6. Business confirms the order.
7. Business prepares and ships the order.
8. Business marks the order delivered.
9. Business confirms COD collection.
10. Payment status is updated after collection confirmation.
11. Inventory movement is finalized and recorded.

**Cancellation/expiry:** If an order is cancelled or a reservation expires, reserved stock must be released safely. Every stock change creates an inventory log. Use database transactions where supported.

Initial order statuses: `pending_confirmation`, `confirmed`, `processing`, `shipped`, `delivered`, `cancelled`.

Inventory movement types: `stock_in`, `stock_reserved`, `stock_released`, `stock_sold`, `adjustment`.

## 6. Workflow E — Customer support
1. Customer sends a WhatsApp message.
2. Backend verifies and processes the webhook.
3. Backend identifies the business and customer.
4. Backend retrieves or creates the conversation.
5. If staff is assigned, conversation is routed to that staff member's inbox.
6. Otherwise, rule-based automation may handle supported questions.
7. If automation cannot answer, customer is directed to human support.
8. Staff reads the conversation in the dashboard and replies.
9. Backend sends the reply through Meta WhatsApp Cloud API.
10. Conversation history and message status are retained.

The dashboard supports incoming/outgoing messages, history, search, unread indicators and staff assignment.

## 7. Workflow F — Order tracking
1. Customer requests order status through the web tracking page or WhatsApp.
2. Backend identifies the relevant business and customer/order.
3. Backend retrieves the order using tenant-scoped access.
4. Backend returns only information the customer is permitted to see.
5. Customer receives the current order status.

The exact customer-facing verification method for tracking is not specified in the initial requirements and must be designed before implementation.

## 8. Shared cross-channel customer and cart behavior
- Customer identity is `businessId + normalizedPhone`.
- WhatsApp and web activity using the same phone number within the same business resolve to the same customer record.
- A cart started on web can be continued through WhatsApp, and vice versa.
- Channel may be recorded, but must not create separate customer or order-processing logic.
- Maintain one active cart per customer/business.

## 9. Failure cases to handle
- Product becomes unavailable before checkout.
- Product price changes after being added to cart.
- Requested quantity exceeds available stock.
- Customer submits checkout more than once.
- Webhook is delivered more than once.
- Webhook signature verification fails.
- Customer cancels after stock reservation.
- Stock reservation expires.
- Staff attempts cross-business data access.
- Customer attempts to access another customer's order.
- Notification delivery fails and needs retry.

Handle these with validation, tenant authorization, idempotency, stock reservation/release logic and tests.

## 10. Workflow acceptance checklist
- [ ] Business owner can register and manage a business.
- [ ] Owner/staff permissions are enforced.
- [ ] Customer can browse a public storefront.
- [ ] Customer can place a guest COD web order.
- [ ] Customer can discover products and order through WhatsApp.
- [ ] Both channels use the same customer and cart data.
- [ ] Server validates current price and stock at checkout.
- [ ] Stock is reserved and released safely.
- [ ] Orders preserve product, price and address snapshots.
- [ ] COD remains pending until collection is confirmed.
- [ ] WhatsApp webhooks are verified and deduplicated.
- [ ] Staff can manage conversations within business permissions.
- [ ] Tenant isolation prevents cross-business access.
