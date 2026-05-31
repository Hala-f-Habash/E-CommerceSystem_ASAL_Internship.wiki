# 🛒 Add Product To Cart — Sequence Flow API Reference 

> **Base URL:** `http /api/v1`
>
> **Key change from previous version:** `availableQuantity` and `availabilityStatus` have moved from the Product table to `ProductInventory`, owned by the Inventory Service. The stock check step now reads from Inventory and returns these fields — the Product step returns catalog data only.

---

## No New Endpoints Required

All endpoints in this flow exist in the main API reference. The only change is in the **response shape** of `GET /products/{id}` (no longer includes stock fields) and the **response shape** of `GET /inventory/products/{productId}` (now the authoritative source for stock state).

---

## 1️⃣ Retrieve Product Information (Product Service)

> Confirms the product exists and retrieves catalog data: name, price, category.
> Does **not** return stock quantity or availability status — those live in Inventory.

### `GET /products/{id}`

**Response `200 OK` — Product found**
```json
{
  "id": 5,
  "name": "Milk",
  "description": "Fresh dairy milk",
  "price": 12.50,
  "categoryId": 2,
  "category": "Dairy",
  "creationDate": "2024-03-10T09:00:00Z"
}
```

**Response `404 Not Found` — Product does not exist**
```json
{
  "error": "Product not found",
  "id": 5
}
```

---

## 2️⃣ Check Stock Availability (Inventory Service)

> Checks that the product is `available` and has sufficient stock.
> This is now the **only** source of `availabilityStatus` and `availableQuantity`.

### `GET /inventory/products/{productId}`

**Response `200 OK` — Stock sufficient**
```json
{
  "id": 1,
  "productId": 5,
  "productName": "Milk",
  "availableQuantity": 50,
  "availabilityStatus": "available"
}
```

> **Availability logic (handled by Cart Service / Orchestrator):**
> - `availabilityStatus === "available"` AND `availableQuantity > 0` → product can be added
> - Otherwise → product cannot be added, return the appropriate response below

---

## 3️⃣ alt: Product Not Available

If `availabilityStatus !== "available"` or `availableQuantity === 0`:

**Response `409 Conflict`**
```json
{
  "success": false,
  "error": "Product cannot be added to cart",
  "productId": 5,
  "productName": "Milk",
  "reason": "Out of stock"
}
```

> `reason` values: `"Out of stock"` | `"Product unavailable"` | `"Product not found"`

---

## 4️⃣ alt: Product Available — Retrieve Active Cart

### `GET /customers/{id}/cart`

**Response `200 OK` — Cart exists**
```json
{
  "id": 1,
  "customerId": 1,
  "creationDate": "2024-06-01T08:00:00Z",
  "lastUpdateDate": "2024-06-01T09:30:00Z",
  "totalAmount": 50.00,
  "items": [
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

**Response `404 Not Found` — No active cart**
```json
{
  "error": "No active cart found for this customer",
  "customerId": 1
}
```

---

## 5️⃣ alt: No Active Cart — Create Cart

### `POST /customers/{id}/cart`

**Response `201 Created`**
```json
{
  "id": 3,
  "customerId": 1,
  "creationDate": "2024-06-01T11:00:00Z",
  "lastUpdateDate": "2024-06-01T11:00:00Z",
  "totalAmount": 0.00,
  "items": []
}
```

---

## 6️⃣ Add Item To Cart

### `POST /customers/{id}/cart/items`

**Request Body**
```json
{
  "productId": 5,
  "quantity": 2
}
```

**Response `201 Created` — Item added**
```json
{
  "id": 4,
  "cartId": 1,
  "productId": 5,
  "productName": "Milk",
  "quantity": 2,
  "unitPrice": 12.50,
  "totalPrice": 25.00
}
```

**Response `400 Bad Request` — Quantity exceeds available stock**
```json
{
  "error": "Insufficient stock",
  "productId": 5,
  "available": 1,
  "requested": 2
}
```

---

## ✅ Product Added Successfully — Final Response

```json
{
  "success": true,
  "message": "Product added to cart successfully",
  "cartId": 1,
  "item": {
    "id": 4,
    "productId": 5,
    "productName": "Milk",
    "quantity": 2,
    "unitPrice": 12.50,
    "totalPrice": 25.00
  },
  "cartTotalAmount": 75.00
}
```

---

## ❌ Product Cannot Be Added — Final Response

```json
{
  "success": false,
  "error": "Product cannot be added to cart",
  "productId": 5,
  "productName": "Milk",
  "reason": "Out of stock"
}
```

---

## 🗺️ Full Flow Summary

```
GET /products/{id}                              (Product Service — confirm product exists, get catalog data)
└── GET /inventory/products/{productId}         (Inventory Service — check availabilityStatus + quantity)
      ├── [Product Not Available / Out of Stock]
      │     └── ❌ Return product cannot be added response
      └── [Product Available]
            └── GET /customers/{id}/cart        (retrieve active cart)
                  ├── [No Active Cart — 404]
                  │     └── POST /customers/{id}/cart          (create cart)
                  │           └── POST /customers/{id}/cart/items  (add item)
                  └── [Cart Exists — 200]
                        └── POST /customers/{id}/cart/items        (add item)
                              └── ✅ Return product added successfully response
```

---

## 🔀 Full Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Orchestrator
    participant Prod as Product Service
    participant Inv as Inventory Service
    participant Cart as Cart Service

    C->>O: Add to Cart Request (productId, quantity)

    O->>Prod: GET /products/{id}
    Note right of Prod: Returns catalog data only<br/>(name, price, category)
    Prod-->>O: Product Details

    O->>Inv: GET /inventory/products/{productId}
    Note right of Inv: Returns availabilityStatus<br/>and availableQuantity
    Inv-->>O: Stock Result

    alt Product Not Available or Out of Stock
        O-->>C: ❌ Product Cannot Be Added
    else Product Available
        O->>Cart: GET /customers/{id}/cart
        Cart-->>O: Cart Result

        alt No Active Cart Exists
            O->>Cart: POST /customers/{id}/cart
            Cart-->>O: Cart Created
        end

        O->>Cart: POST /customers/{id}/cart/items
        Cart-->>O: Item Added

        O-->>C: ✅ Product Added Successfully
    end
```
