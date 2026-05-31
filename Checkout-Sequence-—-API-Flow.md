# 🧾 Checkout Sequence Flow — API Reference (Revised)

> **Base URL:** `http /api/v1`
>
> **Key changes from previous version:**
> - Product validation and stock validation are now **two separate steps** — Product Service and Inventory Service called independently
> - Payment is now against the **cart** (`CartPayment`), not the order
> - On success: cart data is copied to order, cart is deleted
> - `OrderId` on `OrderPayment` is always populated — no nullable FK needed

---

## ⚠️ New / Changed Endpoints in This Flow

| Method | Endpoint | Status | Notes |
|--------|----------|--------|-------|
| ![POST](https://img.shields.io/badge/POST-green) | `/customers/{id}/checkout` | 🆕 New | Orchestration entry point |
| ![POST](https://img.shields.io/badge/POST-green) | `/products/batch/validate-availability` | 🆕 New | Product Service — validates status only (replaces half of old `checkout-validation`) |
| ![POST](https://img.shields.io/badge/POST-green) | `/inventory/batch/validate-stock` | 🆕 New | Inventory Service — validates quantity only (replaces other half) |
| ![POST](https://img.shields.io/badge/POST-green) | `/customers/{id}/cart/payment` | 🆕 New | Create a CartPayment against the active cart |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/customers/{id}/cart/payment/status` | 🆕 New | Update CartPayment status (paid / failed) |
| ![POST](https://img.shields.io/badge/POST-green) | `/orders/{id}/payment` | 🆕 New | Create OrderPayment from CartPayment data |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/orders/{id}/status` | 🆕 New | Update order status |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/customers/{id}/cart` | ✅ Existing | Now used for **hard delete** (not just clear) after order created |

> `POST /payments` and `PATCH /payments/{id}/order` from the previous flow are **removed** — replaced by the CartPayment → OrderPayment pattern.

---

## Internal API Sequence

```
1. GET    /customers/{id}/cart                           → Retrieve active cart + items

2. POST   /products/batch/validate-availability          → Product Service: validate status per item
                                                           (product exists + availabilityStatus = available)

3. POST   /inventory/batch/validate-stock                → Inventory Service: validate quantity per item
                                                           (availableQuantity >= requestedQuantity)

   [Validation Failed — stop here]

4. POST   /customers/{id}/cart/payment                   → Create CartPayment (status: pending)

   [Payment Failed]
5a. PATCH /customers/{id}/cart/payment/status            → Mark CartPayment status: failed
    → Return payment failed response, stop

   [Payment Successful]
5b. PATCH /customers/{id}/cart/payment/status            → Mark CartPayment status: paid

6. POST   /orders                                        → Create Order (copies cart + cart items data)

7. POST   /orders/{id}/payment                           → Create OrderPayment (copies CartPayment data)

8. POST   /inventory/transactions  (per item)            → Decrement stock (type: purchase)

9. POST   /orders/{id}/shipping                          → Initialize shipping (statusId: 1 = Pending)

10. PATCH /orders/{id}/status                            → Confirm order (status: confirmed)

11. DELETE /customers/{id}/cart                          → Hard delete cart + cart items + cart payment
```

---

## Step-by-Step with Payloads and Responses

---

### 1. Checkout Entry Point

#### `POST /customers/{id}/checkout`

**Request Body**
```json
{
  "customerId": 1
}
```

**Response `200 OK`** — cart found, flow proceeds
```json
{
  "customerId": 1,
  "message": "Checkout initiated",
  "cart": {
    "id": 1,
    "totalAmount": 87.50,
    "itemCount": 2
  }
}
```

**Response `404 Not Found`** — no active cart
```json
{
  "error": "No active cart found for this customer",
  "customerId": 1
}
```

---

### 2. Retrieve Cart

#### `GET /customers/{id}/cart`

**Response `200 OK`**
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
    },
    {
      "id": 2,
      "productId": 8,
      "productName": "Cheese",
      "quantity": 2,
      "unitPrice": 25.00,
      "totalPrice": 50.00
    }
  ]
}
```

---

### 3. Validate Product Availability (Product Service)

> Checks that each product **exists** and its `availabilityStatus` is `available`.
> Does **not** check stock quantity — that is step 4.

#### `POST /products/batch/validate-availability`

**Request Body**
```json
{
  "items": [
    { "productId": 5 },
    { "productId": 8 }
  ]
}
```

**Response `200 OK` — all available**
```json
{
  "valid": true,
  "items": [
    {
      "productId": 5,
      "productName": "Milk",
      "availabilityStatus": "available",
      "valid": true
    },
    {
      "productId": 8,
      "productName": "Cheese",
      "availabilityStatus": "available",
      "valid": true
    }
  ]
}
```

**Response `200 OK` — one or more unavailable**
```json
{
  "valid": false,
  "items": [
    {
      "productId": 5,
      "productName": "Milk",
      "availabilityStatus": "available",
      "valid": true
    },
    {
      "productId": 8,
      "productName": "Cheese",
      "availabilityStatus": "inactive",
      "valid": false,
      "reason": "Product is not available for purchase"
    }
  ]
}
```

**Response `404 Not Found`**
```json
{
  "error": "One or more products not found",
  "notFound": [8]
}
```

---

### 4. Validate Stock Quantity (Inventory Service)

> Checks that `availableQuantity >= requestedQuantity` for each item.
> Does **not** decrement stock.

#### `POST /inventory/batch/validate-stock`

**Request Body**
```json
{
  "items": [
    { "productId": 5, "requestedQuantity": 3 },
    { "productId": 8, "requestedQuantity": 2 }
  ]
}
```

**Response `200 OK` — stock sufficient**
```json
{
  "valid": true,
  "items": [
    {
      "productId": 5,
      "productName": "Milk",
      "requestedQuantity": 3,
      "availableQuantity": 50,
      "valid": true
    },
    {
      "productId": 8,
      "productName": "Cheese",
      "requestedQuantity": 2,
      "availableQuantity": 30,
      "valid": true
    }
  ]
}
```

**Response `200 OK` — insufficient stock on one or more**
```json
{
  "valid": false,
  "items": [
    {
      "productId": 5,
      "productName": "Milk",
      "requestedQuantity": 3,
      "availableQuantity": 50,
      "valid": true
    },
    {
      "productId": 8,
      "productName": "Cheese",
      "requestedQuantity": 2,
      "availableQuantity": 1,
      "valid": false,
      "reason": "Insufficient stock"
    }
  ]
}
```

---

### 5. Create Cart Payment

#### `POST /customers/{id}/cart/payment`

**Request Body**
```json
{
  "paymentMethod": "credit_card",
  "paymentAmount": 87.50
}
```

**Response `201 Created`**
```json
{
  "id": 7,
  "cartId": 1,
  "paymentAmount": 87.50,
  "paymentMethod": "credit_card",
  "paymentStatus": "pending",
  "transactionReference": "TXN-20240601-001",
  "paymentDate": "2024-06-01T10:05:00Z"
}
```

**Response `409 Conflict`** — cart already has a payment
```json
{
  "error": "A payment already exists for this cart",
  "cartId": 1,
  "existingPaymentId": 7
}
```

---

### 6a. Payment Failed

#### `PATCH /customers/{id}/cart/payment/status`

**Request Body**
```json
{
  "paymentStatus": "failed"
}
```

**Response `200 OK`**
```json
{
  "id": 7,
  "cartId": 1,
  "paymentStatus": "failed",
  "message": "Payment status updated successfully"
}
```

**Orchestrator returns to client:**
```json
{
  "success": false,
  "reason": "Payment failed",
  "payment": {
    "id": 7,
    "paymentStatus": "failed",
    "transactionReference": "TXN-20240601-001"
  },
  "message": "Checkout failed — payment could not be processed"
}
```

---

### 6b. Payment Successful

#### `PATCH /customers/{id}/cart/payment/status`

**Request Body**
```json
{
  "paymentStatus": "paid"
}
```

**Response `200 OK`**
```json
{
  "id": 7,
  "cartId": 1,
  "paymentStatus": "paid",
  "message": "Payment status updated successfully"
}
```

---

### 7. Create Order from Cart

#### `POST /orders`

**Request Body**
```json
{
  "customerId": 1,
  "addressId": 3,
  "items": [
    { "productId": 5, "quantity": 3 },
    { "productId": 8, "quantity": 2 }
  ]
}
```

**Response `201 Created`**
```json
{
  "id": 15,
  "customerId": 1,
  "userName": "John Doe",
  "orderDate": "2024-06-01T10:05:00Z",
  "totalAmount": 87.50,
  "deliveryAddress": "Apartment 4B, Building 12, Nablus, Palestine",
  "contactPhone": "+970599999999",
  "orderStatus": "pending",
  "items": [
    {
      "id": 1,
      "productId": 5,
      "productName": "Milk",
      "quantity": 3,
      "unitPrice": 12.50,
      "totalPrice": 37.50
    },
    {
      "id": 2,
      "productId": 8,
      "productName": "Cheese",
      "quantity": 2,
      "unitPrice": 25.00,
      "totalPrice": 50.00
    }
  ]
}
```

---

### 8. Create Order Payment (from Cart Payment)

#### `POST /orders/{id}/payment`

**Request Body**
```json
{
  "paymentAmount": 87.50,
  "paymentMethod": "credit_card",
  "transactionReference": "TXN-20240601-001",
  "paymentDate": "2024-06-01T10:05:00Z"
}
```

**Response `201 Created`**
```json
{
  "id": 3,
  "orderId": 15,
  "paymentAmount": 87.50,
  "paymentMethod": "credit_card",
  "paymentStatus": "paid",
  "transactionReference": "TXN-20240601-001",
  "paymentDate": "2024-06-01T10:05:00Z"
}
```

---

### 9. Decrement Stock (Per Item)

#### `POST /inventory/transactions`

**Request Body** *(called once per cart item)*
```json
{
  "productId": 5,
  "quantityChange": -3,
  "type": "purchase"
}
```

**Response `201 Created`**
```json
{
  "id": 22,
  "productId": 5,
  "productName": "Milk",
  "quantityChange": -3,
  "type": "purchase",
  "date": "2024-06-01T10:06:00Z"
}
```

---

### 10. Initialize Shipping Status

#### `POST /orders/{id}/shipping`

**Request Body**
```json
{
  "shippingStatusId": 1
}
```

**Response `201 Created`**
```json
{
  "orderShippingStatusId": 8,
  "orderId": 15,
  "shippingStatusId": 1,
  "shippingStatusName": "Pending",
  "dateCreated": "2024-06-01T10:06:00Z",
  "dateLastUpdated": "2024-06-01T10:06:00Z"
}
```

---

### 11. Confirm Order

#### `PATCH /orders/{id}/status`

**Request Body**
```json
{
  "orderStatus": "confirmed"
}
```

**Response `200 OK`**
```json
{
  "id": 15,
  "orderStatus": "confirmed",
  "message": "Order status updated successfully"
}
```

---

### 12. Delete Cart (Hard Delete)

#### `DELETE /customers/{id}/cart`

> Deletes the cart record, all its items, and the cart payment. Called after order and order payment are committed.

**Response `200 OK`**
```json
{
  "customerId": 1,
  "message": "Cart and associated data deleted successfully"
}
```

---

### ✅ Final Response to Client

```json
{
  "success": true,
  "message": "Checkout completed successfully",
  "orderId": 15,
  "customerId": 1,
  "orderStatus": "confirmed",
  "totalAmount": 87.50,
  "payment": {
    "id": 3,
    "paymentStatus": "paid",
    "transactionReference": "TXN-20240601-001"
  },
  "shipping": {
    "orderShippingStatusId": 8,
    "shippingStatusName": "Pending"
  }
}
```

---

## 🗺️ Full Flow Summary

```
POST /customers/{id}/checkout
  └── GET  /customers/{id}/cart
  └── POST /products/batch/validate-availability         (Product Service)
        └── [Any product invalid] → ❌ stop
  └── POST /inventory/batch/validate-stock               (Inventory Service)
        └── [Any stock insufficient] → ❌ stop
  └── POST /customers/{id}/cart/payment                  (status: pending)
        ├── [Payment Failed]
        │     └── PATCH /customers/{id}/cart/payment/status  { paymentStatus: "failed" }
        │           └── ❌ Return payment failed response
        └── [Payment Successful]
              └── PATCH /customers/{id}/cart/payment/status  { paymentStatus: "paid" }
              └── POST  /orders
              └── POST  /orders/{id}/payment                  (copy from CartPayment)
              └── POST  /inventory/transactions               (per item, type: purchase)
              └── POST  /orders/{id}/shipping
              └── PATCH /orders/{id}/status                  { orderStatus: "confirmed" }
              └── DELETE /customers/{id}/cart                (hard delete)
              └── ✅ Return checkout success response
```

---

## 🔀 Full Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Orchestrator
    participant Cart as Cart Service
    participant Prod as Product Service
    participant Inv as Inventory Service
    participant Pay as Payment Service
    participant Ord as Order Service
    participant Ship as Shipping Service

    C->>O: POST /customers/{id}/checkout
    O->>Cart: GET /customers/{id}/cart
    Cart-->>O: Cart + Items

    O->>Prod: POST /products/batch/validate-availability
    Note right of Prod: Checks availabilityStatus per product
    Prod-->>O: Product Validation Result

    O->>Inv: POST /inventory/batch/validate-stock
    Note right of Inv: Checks availableQuantity per item
    Inv-->>O: Stock Validation Result

    alt Validation Failed
        O-->>C: 200 Validation Failed (product or stock)
    else Validation Passed
        O->>Pay: POST /customers/{id}/cart/payment
        Pay-->>O: CartPayment Created (pending)

        alt Payment Failed
            O->>Pay: PATCH /customers/{id}/cart/payment/status (failed)
            Pay-->>O: CartPayment Marked Failed
            O-->>C: 200 Payment Failed
        else Payment Successful
            O->>Pay: PATCH /customers/{id}/cart/payment/status (paid)
            Pay-->>O: CartPayment Marked Paid

            O->>Ord: POST /orders
            Ord-->>O: Order Created (copies cart + items)

            O->>Ord: POST /orders/{id}/payment
            Ord-->>O: OrderPayment Created (copies CartPayment)

            O->>Inv: POST /inventory/transactions (per item, type: purchase)
            Inv-->>O: Stock Decremented

            O->>Ship: POST /orders/{id}/shipping
            Ship-->>O: Shipping Initialized (Pending)

            O->>Ord: PATCH /orders/{id}/status (confirmed)
            Ord-->>O: Order Confirmed

            O->>Cart: DELETE /customers/{id}/cart
            Cart-->>O: Cart Deleted

            O-->>C: 200 Checkout Successful
        end
    end
```
