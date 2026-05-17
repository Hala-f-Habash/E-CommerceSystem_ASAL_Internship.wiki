
# Checkout Sequence — API Flow

> **Single endpoint used for both product validation and stock check:**
> `POST /api/v1/products/batch/checkout-validation`
> (validates availability status + quantity in one call — does **not** decrement stock)

---

## First Request

**Client → Orchestrator**

```
POST /api/v1/customers/{id}/cart
```

> Retrieve the customer's active cart. If no active cart exists, this returns `404` and the flow stops.

```http
GET /api/v1/customers/{id}/cart
```

Request (first call in the flow):

```http
GET /api/v1/customers/{customerId}/cart HTTP/1.1
```

Response `200 OK`:

```json
{
  "id": 1,
  "customerId": 1,
  "creationDate": "2024-06-01T08:00:00Z",
  "lastUpdateDate": "2024-06-01T09:30:00Z",
  "totalAmount": 87.50,
  "items": [
    {
      "id": 1,
      "productId": 5,
      "productName": "Milk",
      "quantity": 3,
      "unitPrice": 12.50,
      "totalPrice": 37.50
    }
  ]
}
```

---

## Internal API Sequence

```
1. GET    /api/v1/customers/{id}/cart                          → Retrieve active cart + items

2. POST   /api/v1/products/batch/checkout-validation           → Validate products & stock in one call
                                                                  (availability status + quantity check)

3. POST   /api/v1/payments                                     → Process payment

   [Payment Successful]

4. POST   /api/v1/orders                                       → Create order from cart items

5. POST   /api/v1/inventory/transactions  (per item)           → Decrement stock (type: "purchase")

6. POST   /api/v1/orders/{id}/shipping                         → Initialize shipping status (statusId: 1 = Pending)

7. PATCH  /api/v1/orders/{id}/status                           → Confirm order (status: "confirmed")

   [Payment Failed]

8. PATCH  /api/v1/payments/{id}/status                         → Mark payment as failed (status: "failed")
```

> ⚠️ **Additional endpoint needed:** No single "checkout" endpoint exists. The flow requires an Orchestrator layer coordinating the above calls. Consider adding `POST /api/v1/customers/{id}/checkout` as a saga-orchestrating endpoint that encapsulates steps 1–7.

---

## Last Response

**Orchestrator → Client**

**Success path — `200 OK`:**

```json
{
  "orderId": 1,
  "customerId": 1,
  "orderStatus": "confirmed",
  "totalAmount": 87.50,
  "payment": {
    "id": 1,
    "paymentStatus": "paid",
    "transactionReference": "TXN-20240601-001"
  },
  "shipping": {
    "orderShippingStatusId": 1,
    "shippingStatusName": "Pending"
  },
  "message": "Checkout successful"
}
```

**Failure path — `200 OK` (business result):**

```json
{
  "success": false,
  "reason": "Payment failed",
  "payment": {
    "id": 1,
    "paymentStatus": "failed",
    "transactionReference": "TXN-20240601-001"
  },
  "message": "Checkout failed — payment could not be processed"
}
```

---

## Full Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Orchestrator
    participant Cart as Cart Service
    participant Prod as Product Service
    participant Pay as Payment Service
    participant Ord as Order Service
    participant Inv as Inventory Service
    participant Ship as Shipping Service

    C->>O: Checkout Request
    O->>Cart: GET /customers/{id}/cart
    Cart-->>O: Cart + Items

    O->>Prod: POST /products/batch/checkout-validation
    Note right of Prod: Validates product availability<br/>AND stock quantity in one call
    Prod-->>O: Validation Result

    alt Payment Successful
        O->>Pay: POST /payments
        Pay-->>O: Payment Result (pending → paid)

        O->>Ord: POST /orders
        Ord-->>O: Order Created

        O->>Inv: POST /inventory/transactions (per item, type: purchase)
        Inv-->>O: Stock Updated

        O->>Ship: POST /orders/{id}/shipping
        Ship-->>O: Shipping Initialized (Pending)

        O->>Ord: PATCH /orders/{id}/status
        Ord-->>O: Order Confirmed

        O-->>C: 200 Checkout Successful
    else Payment Failed
        O->>Pay: PATCH /payments/{id}/status (failed)
        Pay-->>O: Payment Marked Failed
        O-->>C: 200 Payment Failed
    end
```
