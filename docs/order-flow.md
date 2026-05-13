# Order Flow and Inventory Consistency

This document explains the customer order flow and the reasoning behind the server-side validation approach.

## Flow Summary

```mermaid
sequenceDiagram
    participant User
    participant Cart as Zustand Cart
    participant OrdersAPI as /api/orders
    participant DB as PostgreSQL
    participant Notify as Telegram/Email

    User->>Cart: Add item
    Cart->>Cart: Persist item locally
    User->>OrdersAPI: Submit checkout payload
    OrdersAPI->>OrdersAPI: Validate customer fields
    OrdersAPI->>OrdersAPI: Validate delivery rules
    OrdersAPI->>DB: Fetch products by requested IDs
    DB-->>OrdersAPI: Product records
    OrdersAPI->>OrdersAPI: Recalculate prices and total
    OrdersAPI->>DB: Transaction: create order
    OrdersAPI->>DB: Transaction: create order items
    OrdersAPI->>DB: Transaction: decrement stock atomically
    DB-->>OrdersAPI: Commit
    OrdersAPI->>Notify: Send order alert
    OrdersAPI-->>User: Order created
```

## Why Client Prices Are Ignored

Cart data lives in the browser and can be modified by the user. The API therefore never trusts:

- `productName`;
- `productPrice`;
- availability;
- quantity constraints;
- delivery fee;
- final total.

The API uses `productId` only as a lookup key, then rebuilds the order from trusted database records.

## Stock Race Condition Handling

The order transaction uses a guarded update:

```ts
where: {
  id: item.productId,
  quantity: { gte: item.quantity },
}
```

If the update count is zero, another order likely consumed the stock first. The transaction throws, and the order is not created with invalid inventory.

## Delivery Rules

The current implementation supports:

- pickup in store;
- delivery only for selected cities;
- delivery fee added server-side;
- payment method adjusted based on delivery mode.

This keeps operational complexity low and maps to the actual service area of the business.

## Future Improvements

- Add idempotency keys to prevent duplicate order submission.
- Store money as integer cents or Decimal instead of floating point.
- Add order confirmation messages to the customer.
- Add admin dashboard metrics: order volume, revenue, low-stock products.
- Add inventory reservation for abandoned cart timeout flows.
