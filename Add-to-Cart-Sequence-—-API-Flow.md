# Add to Cart Sequence — API Flow

> **Single endpoint used for both product info retrieval and stock/availability check:**
> `GET /api/v1/products/{id}`
> (returns `availabilityStatus`, `availableQuantity`, price, and full product details in one call)

---

## First Request

**Client → API**

```http
POST /api/v1/customers/{customerId}/cart/items HTTP/1.1
Content-Type: application/json

{
  "productId": 5,
  "quantity": 2
}
```

---

## Internal API Sequence

```
1. GET   /api/v1/products/{productId}                         → Retrieve product info + check stock & availability
                                                                 (single endpoint — covers both steps)

   [Product Available]

2. GET   /api/v1/customers/{id}/cart                          → Check for an active cart
                                                                 → 200: cart exists, use it
                                                                 → 404: no active cart

   [No Active Cart Exists]

3. POST  /api/v1/customers/{id}/cart                          → Create a new cart

   [Cart exists or was just created]

4. POST  /api/v1/customers/{id}/cart/items                    → Add item to cart

   [Product Not Available]

   → Return 400 immediately — no cart lookup or creation needed
```

> ℹ️ **Note:** `GET /api/v1/products/{id}` is the single endpoint that serves both
> "Retrieve Product Information" and "Check Stock Availability" as described in the flow.
> No additional endpoint is needed for this flow.

---

## Last Response

**API → Client**

**Success path — `201 Created`:**

```json
{
  "id": 3,
  "cartId": 1,
  "productId": 5,
  "productName": "Milk",
  "quantity": 2,
  "unitPrice": 12.50,
  "totalPrice": 25.00
}
```

**Failure path — `400 Bad Request` (product not available / insufficient stock):**

```json
{
  "error": "Insufficient stock",
  "available": 1,
  "requested": 2
}
```

---

## Full Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Orchestrator
    participant Prod as Product Service
    participant Cart as Cart Service

    C->>O: POST /customers/{id}/cart/items
    Note right of C: { productId, quantity }

    O->>Prod: GET /products/{productId}
    Note right of Prod: Single call — returns product details,<br/>availabilityStatus & availableQuantity

    alt Product Available
        Prod-->>O: Product Details (available, quantity sufficient)

        O->>Cart: GET /customers/{id}/cart

        alt No Active Cart Exists
            Cart-->>O: 404 No active cart
            O->>Cart: POST /customers/{id}/cart
            Cart-->>O: 201 Cart Created
        else Active Cart Exists
            Cart-->>O: 200 Cart Details
        end

        O->>Cart: POST /customers/{id}/cart/items
        Cart-->>O: 201 Item Added

        O-->>C: 201 Product Added Successfully
    else Product Not Available
        Prod-->>O: availabilityStatus: out_of_stock / insufficient quantity
        O-->>C: 400 Product Cannot Be Added
    end
```
