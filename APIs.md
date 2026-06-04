# 🛒 E-Commerce API Documentation

<p align="center">

![API](https://img.shields.io/badge/API-v1-blue)
![Status](https://img.shields.io/badge/status-active-success)
![REST](https://img.shields.io/badge/architecture-REST-orange)

</p>

---

# 🌐 Base URL

```
http /api/v1
```

---

# 👤 Customer Module

**Entities:** `Customer` · `Address`

<details open>
<summary><strong>👥 Customers</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/customers` | List all customers — supports `?page=&limit=` and `?offset=&limit=` |
| ![GET](https://img.shields.io/badge/GET-blue) | `/customers/{id}` | Get customer by ID |
| ![POST](https://img.shields.io/badge/POST-green) | `/customers` | Create a new customer |
| ![POST](https://img.shields.io/badge/POST-green) | `/validate/customer` | Validate customer payload without persisting |
| ![PUT](https://img.shields.io/badge/PUT-orange) | `/customers/{id}` | Full update of a customer record |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/customers/{id}/email` | Update email only |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/customers/{id}/phone` | Update phone only |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/customers/{id}` | Soft-delete a customer |

---

### GET `/customers`

**Query Parameters:** `?page=1&limit=10` or `?offset=0&limit=10`

**Response `200 OK`**
```json
{
  "data": [
    {
      "id": 1,
      "fullName": "John Doe",
      "emailAddress": "john@example.com",
      "phoneNumber": "+970599999999",
      "accountCreationDate": "2024-01-15T10:30:00Z",
      "accountStatus": "active"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 50
  }
}
```

---

### GET `/customers/{id}`

**Response `200 OK`**
```json
{
  "id": 1,
  "fullName": "John Doe",
  "emailAddress": "john@example.com",
  "phoneNumber": "+970599999999",
  "accountCreationDate": "2024-01-15T10:30:00Z",
  "accountStatus": "active"
}
```

**Response `404 Not Found`**
```json
{
  "error": "Customer not found",
  "id": 1
}
```

---

### POST `/customers`

**Request Body**
```json
{
  "fullName": "John Doe",
  "emailAddress": "john@example.com",
  "phoneNumber": "+970599999999"
}
```

**Response `201 Created`**
```json
{
  "id": 1,
  "fullName": "John Doe",
  "emailAddress": "john@example.com",
  "phoneNumber": "+970599999999",
  "accountCreationDate": "2024-06-01T08:00:00Z",
  "accountStatus": "active"
}
```

**Response `400 Bad Request`**
```json
{
  "error": "Validation failed",
  "details": {
    "emailAddress": "Email already in use",
    "phoneNumber": "Invalid phone number format"
  }
}
```

---

### POST `/validate/customer`

**Request Body**
```json
{
  "fullName": "John Doe",
  "emailAddress": "john@example.com",
  "phoneNumber": "+970599999999"
}
```

**Response `200 OK`**
```json
{
  "valid": true,
  "message": "Customer payload is valid"
}
```

**Response `400 Bad Request`**
```json
{
  "valid": false,
  "errors": {
    "emailAddress": "Invalid email format",
    "fullName": "Full name is required"
  }
}
```

---

### PUT `/customers/{id}`

**Request Body**
```json
{
  "fullName": "John Doe Updated",
  "emailAddress": "john_updated@example.com",
  "phoneNumber": "+970591234567",
  "accountStatus": "active"
}
```

**Response `200 OK`**
```json
{
  "id": 1,
  "fullName": "John Doe Updated",
  "emailAddress": "john_updated@example.com",
  "phoneNumber": "+970591234567",
  "accountCreationDate": "2024-01-15T10:30:00Z",
  "accountStatus": "active"
}
```

---

### PATCH `/customers/{id}/email`

**Request Body**
```json
{
  "emailAddress": "newemail@example.com"
}
```

**Response `200 OK`**
```json
{
  "id": 1,
  "emailAddress": "newemail@example.com",
  "message": "Email updated successfully"
}
```

---

### PATCH `/customers/{id}/phone`

**Request Body**
```json
{
  "phoneNumber": "+970591234567"
}
```

**Response `200 OK`**
```json
{
  "id": 1,
  "phoneNumber": "+970591234567",
  "message": "Phone number updated successfully"
}
```

---

### DELETE `/customers/{id}`

**Response `200 OK`**
```json
{
  "id": 1,
  "accountStatus": "inactive",
  "message": "Customer soft-deleted successfully"
}
```

</details>

<details>
<summary><strong>📍 Addresses</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/customers/{id}/addresses` | List all addresses for a customer |
| ![GET](https://img.shields.io/badge/GET-blue) | `/customers/{id}/addresses/{addrId}` | Get a specific address |
| ![POST](https://img.shields.io/badge/POST-green) | `/customers/{id}/addresses` | Add a new address |
| ![PUT](https://img.shields.io/badge/PUT-orange) | `/customers/{id}/addresses/{addrId}` | Full update of an address |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/customers/{id}/addresses/{addrId}` | Delete an address |

---

### GET `/customers/{id}/addresses`

**Response `200 OK`**
```json
{
  "customerId": 1,
  "data": [
    {
      "id": 1,
      "title": "Home",
      "details": "Apartment 4B, Building 12",
      "city": "Nablus",
      "country": "Palestine",
      "postalCode": "00970",
      "contactPhoneNumber": "+970599999999",
      "customerId": 1
    }
  ]
}
```

---

### GET `/customers/{id}/addresses/{addrId}`

**Response `200 OK`**
```json
{
  "id": 1,
  "title": "Home",
  "details": "Apartment 4B, Building 12",
  "city": "Nablus",
  "country": "Palestine",
  "postalCode": "00970",
  "contactPhoneNumber": "+970599999999",
  "customerId": 1
}
```

---

### POST `/customers/{id}/addresses`

**Request Body**
```json
{
  "title": "Home",
  "details": "Apartment 4B, Building 12",
  "city": "Nablus",
  "country": "Palestine",
  "postalCode": "00970",
  "contactPhoneNumber": "+970599999999"
}
```

**Response `201 Created`**
```json
{
  "id": 2,
  "title": "Home",
  "details": "Apartment 4B, Building 12",
  "city": "Nablus",
  "country": "Palestine",
  "postalCode": "00970",
  "contactPhoneNumber": "+970599999999",
  "customerId": 1
}
```

---

### PUT `/customers/{id}/addresses/{addrId}`

**Request Body**
```json
{
  "title": "Office",
  "details": "Floor 3, Tech Park",
  "city": "Ramallah",
  "country": "Palestine",
  "postalCode": "00972",
  "contactPhoneNumber": "+970598765432"
}
```

**Response `200 OK`**
```json
{
  "id": 1,
  "title": "Office",
  "details": "Floor 3, Tech Park",
  "city": "Ramallah",
  "country": "Palestine",
  "postalCode": "00972",
  "contactPhoneNumber": "+970598765432",
  "customerId": 1
}
```

---

### DELETE `/customers/{id}/addresses/{addrId}`

**Response `200 OK`**
```json
{
  "id": 1,
  "message": "Address deleted successfully"
}
```

</details>

---

# 📦 Products Module

**Entities:** `Product` · `Category`

> ⚠️ **Structural change:** `availableQuantity` and `availabilityStatus` have been moved out of the Product table into `ProductInventory`, owned by the Inventory Service. Product endpoints no longer include or accept these fields.

<details open>
<summary><strong>🛍️ Products</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/products` | List all products with filtering, sorting, and pagination |
| ![GET](https://img.shields.io/badge/GET-blue) | `/products/{id}` | Get product by ID |
| ![GET](https://img.shields.io/badge/GET-blue) | `/products?category=dairy` | Filter products by category |
| ![GET](https://img.shields.io/badge/GET-blue) | `/products?sort=price_asc` | Sort products by price ascending |
| ![GET](https://img.shields.io/badge/GET-blue) | `/products?page=2&limit=3` | Pagination using page and limit |
| ![GET](https://img.shields.io/badge/GET-blue) | `/products?offset=2&limit=3` | Offset pagination |
| ![POST](https://img.shields.io/badge/POST-green) | `/products` | Create a new product |
| ![POST](https://img.shields.io/badge/POST-green) | `/validate/product` | Validate product payload |
| ![PUT](https://img.shields.io/badge/PUT-orange) | `/products/{id}` | Full update of a product |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/products/{id}/category` | Update product category |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/products/{id}` | Delete a product |

---

### GET `/products`

**Query Parameters:** `?category=dairy`, `?sort=price_asc`, `?page=1&limit=10`, `?offset=0&limit=10`

**Response `200 OK`**
```json
{
  "data": [
    {
      "id": 1,
      "name": "Milk",
      "description": "Fresh dairy milk",
      "price": 12.50,
      "categoryId": 2,
      "category": "Dairy",
      "creationDate": "2024-03-10T09:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 100
  }
}
```

---

### GET `/products/{id}`

**Response `200 OK`**
```json
{
  "id": 1,
  "name": "Milk",
  "description": "Fresh dairy milk",
  "price": 12.50,
  "categoryId": 2,
  "category": "Dairy",
  "creationDate": "2024-03-10T09:00:00Z"
}
```

**Response `404 Not Found`**
```json
{
  "error": "Product not found",
  "id": 1
}
```

---

### POST `/products`

**Request Body**
```json
{
  "name": "Milk",
  "description": "Fresh dairy milk",
  "price": 12.50,
  "categoryId": 2
}
```

**Response `201 Created`**
```json
{
  "id": 1,
  "name": "Milk",
  "description": "Fresh dairy milk",
  "price": 12.50,
  "categoryId": 2,
  "creationDate": "2024-06-01T08:00:00Z"
}
```

> A corresponding `ProductInventory` record is created automatically by the Inventory Service with `availableQuantity: 0` and `availabilityStatus: "inactive"`. Update it via `PATCH /inventory/products/{productId}`.

---

### POST `/validate/product`

**Request Body**
```json
{
  "name": "Milk",
  "description": "Fresh dairy milk",
  "price": 12.50,
  "categoryId": 2
}
```

**Response `200 OK`**
```json
{
  "valid": true,
  "message": "Product payload is valid"
}
```

**Response `400 Bad Request`**
```json
{
  "valid": false,
  "errors": {
    "price": "Price must be a positive number",
    "categoryId": "Category not found"
  }
}
```

---

### PUT `/products/{id}`

**Request Body**
```json
{
  "name": "Milk - Updated",
  "description": "Premium fresh dairy milk",
  "price": 14.00,
  "categoryId": 2
}
```

**Response `200 OK`**
```json
{
  "id": 1,
  "name": "Milk - Updated",
  "description": "Premium fresh dairy milk",
  "price": 14.00,
  "categoryId": 2,
  "creationDate": "2024-03-10T09:00:00Z"
}
```

---

### PATCH `/products/{id}/category`

**Request Body**
```json
{
  "categoryId": 3
}
```

**Response `200 OK`**
```json
{
  "id": 1,
  "categoryId": 3,
  "category": "Beverages",
  "message": "Product category updated successfully"
}
```

---

### DELETE `/products/{id}`

**Response `200 OK`**
```json
{
  "id": 1,
  "message": "Product deleted successfully"
}
```

</details>

<details>
<summary><strong>🗂️ Categories</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/categories` | List all categories |
| ![GET](https://img.shields.io/badge/GET-blue) | `/categories/{id}` | Get category by ID |
| ![POST](https://img.shields.io/badge/POST-green) | `/categories` | Add a new category |
| ![PUT](https://img.shields.io/badge/PUT-orange) | `/categories/{id}` | Update a category |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/categories/{id}` | Remove a category |

---

### GET `/categories`

**Response `200 OK`**
```json
{
  "data": [
    {
      "id": 1,
      "name": "Dairy",
      "description": "Milk and cheese products",
      "status": "active"
    }
  ]
}
```

---

### GET `/categories/{id}`

**Response `200 OK`**
```json
{
  "id": 1,
  "name": "Dairy",
  "description": "Milk and cheese products",
  "status": "active"
}
```

---

### POST `/categories`

**Request Body**
```json
{
  "name": "Dairy",
  "description": "Milk and cheese products"
}
```

**Response `201 Created`**
```json
{
  "id": 1,
  "name": "Dairy",
  "description": "Milk and cheese products",
  "status": "active"
}
```

---

### PUT `/categories/{id}`

**Request Body**
```json
{
  "name": "Dairy Products",
  "description": "All dairy-related items",
  "status": "active"
}
```

**Response `200 OK`**
```json
{
  "id": 1,
  "name": "Dairy Products",
  "description": "All dairy-related items",
  "status": "active"
}
```

---

### DELETE `/categories/{id}`

**Response `200 OK`**
```json
{
  "id": 1,
  "message": "Category removed successfully"
}
```

</details>

---

# 📊 Inventory Module

**Entities:** `ProductInventory` · `InventoryTransaction`

> **Structural change:** The Inventory module now owns `availableQuantity` and `availabilityStatus` via the `ProductInventory` table (1-1 with `Product`). All stock state reads and writes go through this module.

<details open>
<summary><strong>🗃️ Product Inventory (Stock State)</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/inventory/products` | List inventory state for all products |
| ![GET](https://img.shields.io/badge/GET-blue) | `/inventory/products/{productId}` | Get inventory state for a product |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/inventory/products/{productId}/quantity` | Update available quantity |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/inventory/products/{productId}/status` | Update availability status |
| ![GET](https://img.shields.io/badge/GET-blue) | `/inventory/low-stock` | List products below stock threshold |

---

### GET `/inventory/products`

**Query Parameters:** `?page=1&limit=10`

**Response `200 OK`**
```json
{
  "data": [
    {
      "id": 1,
      "productId": 5,
      "productName": "Milk",
      "availableQuantity": 50,
      "availabilityStatus": "available"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 80
  }
}
```

---

### GET `/inventory/products/{productId}`

**Response `200 OK`**
```json
{
  "id": 1,
  "productId": 5,
  "productName": "Milk",
  "availableQuantity": 50,
  "availabilityStatus": "available"
}
```

**Response `404 Not Found`**
```json
{
  "error": "Inventory record not found for product",
  "productId": 5
}
```

---

### PATCH `/inventory/products/{productId}/quantity`

**Request Body**
```json
{
  "availableQuantity": 75
}
```

**Response `200 OK`**
```json
{
  "productId": 5,
  "productName": "Milk",
  "availableQuantity": 75,
  "message": "Quantity updated successfully"
}
```

---

### PATCH `/inventory/products/{productId}/status`

**Request Body**
```json
{
  "availabilityStatus": "available"
}
```

> `availabilityStatus` accepts: `available` | `out_of_stock` | `inactive` | `discontinued`

**Response `200 OK`**
```json
{
  "productId": 5,
  "productName": "Milk",
  "availabilityStatus": "available",
  "message": "Availability status updated successfully"
}
```

---

### GET `/inventory/low-stock`

**Query Parameters:** `?threshold=10`

**Response `200 OK`**
```json
{
  "threshold": 10,
  "data": [
    {
      "productId": 3,
      "productName": "Cheese",
      "availableQuantity": 5,
      "availabilityStatus": "available"
    }
  ]
}
```

</details>

<details>
<summary><strong>📦 Inventory Transactions</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/inventory/transactions` | List all inventory transactions |
| ![GET](https://img.shields.io/badge/GET-blue) | `/inventory/transactions/{productId}` | Get transactions for a product |
| ![POST](https://img.shields.io/badge/POST-green) | `/inventory/transactions` | Record a stock movement |

---

### GET `/inventory/transactions`

**Query Parameters:** `?page=1&limit=10`

**Response `200 OK`**
```json
{
  "data": [
    {
      "id": 1,
      "productId": 5,
      "productName": "Milk",
      "quantityChange": 20,
      "type": "restock",
      "date": "2024-05-20T14:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 200
  }
}
```

---

### GET `/inventory/transactions/{productId}`

**Query Parameters:** `?page=1&limit=10`

**Response `200 OK`**
```json
{
  "productId": 5,
  "productName": "Milk",
  "data": [
    {
      "id": 1,
      "quantityChange": 20,
      "type": "restock",
      "date": "2024-05-20T14:00:00Z"
    },
    {
      "id": 2,
      "quantityChange": -3,
      "type": "purchase",
      "date": "2024-06-01T10:06:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 12
  }
}
```

---

### POST `/inventory/transactions`

**Request Body**
```json
{
  "productId": 5,
  "quantityChange": 20,
  "type": "restock"
}
```

> `type` accepts: `restock` | `adjustment` | `return` | `purchase`
> Use negative `quantityChange` with `purchase` or `adjustment` to decrement stock.

**Response `201 Created`**
```json
{
  "id": 10,
  "productId": 5,
  "productName": "Milk",
  "quantityChange": 20,
  "type": "restock",
  "date": "2024-06-01T10:00:00Z"
}
```

</details>

---

# 🛒 Cart Module

**Entities:** `Cart` · `CartItem`  

> One customer can have **many carts** (1-many). Cart operations use `cartId` directly — customer context is only needed for creating a cart and listing all carts. Cart, items, and cart payment are **hard deleted** after a successful order is created. `CartPayment` is a cart sub-resource.

<details open>
<summary><strong>🧺 Cart</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/customers/{id}/cart` | List all carts for a customer |
| ![POST](https://img.shields.io/badge/POST-green) | `/carts` | Create a new cart for a customer |
| ![GET](https://img.shields.io/badge/GET-blue) | `/carts/{cartId}` | Get cart by ID |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/carts/{cartId}` | Hard delete cart (cascades to items and payment) |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/carts/{cartId}/status` | Update status |


---

### GET `/customers/{id}/cart`

**Response `200 OK`**
```json
{
  "customerId": 1,
  "data": [
    {
      "id": 1,
      "customerId": 1,
      "creationDate": "2024-06-01T08:00:00Z",
      "lastUpdateDate": "2024-06-01T09:30:00Z",
      "totalAmount": 87.50
    },
    {
      "id": 2,
      "customerId": 1,
      "creationDate": "2024-05-15T10:00:00Z",
      "lastUpdateDate": "2024-05-15T10:00:00Z",
      "totalAmount": 0.00
    }
  ]
}
```

**Response `404 Not Found`**
```json
{
  "error": "No active cart found for this customer",
  "customerId": 1
}
```

---

### POST `/carts`

**Response `201 Created`**

**Request Body**
```json
{
  "customerId": 1
}
```

```json
{
  "id": 2,
  "customerId": 1,
  "creationDate": "2024-06-01T11:00:00Z",
  "lastUpdateDate": "2024-06-01T11:00:00Z",
  "totalAmount": 0.00,
  "items": []
}
```

**Response `409 Conflict`**
```json
{
  "error": "An active cart already exists for this customer",
  "cartId": 1
}
```

---

### GET `/carts/{cartId}`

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
    }
  ]
}
```

**Response `404 Not Found`**
```json
{
  "error": "Cart not found",
  "cartId": 1
}
```

---


### DELETE `/carts/{cartId}`

> Hard deletes the cart along with all its items and its payment record. Called by the Orchestrator after successful order creation.

**Response `200 OK`**
```json
{
  "customerId": 1,
  "message": "Cart and associated data deleted successfully"
}
```

### PATCH `/carts/{cartId}/status`

> Updates the status of a cart (e.g., for marking as abandoned, processing, or completed before deletion).

**Request Body**
```json
{
  "status": "active"
}
```

**Response `200 OK`**


**Response `400 Bad Request`**
```json
{
  "error": "Invalid status value",
  "available": ["active", "abandoned", "processing", "completed"],
  "requested": "invalid_status",
  "cartId": 1,
  "customerId": 1
}
```

</details>


<details>

<summary><strong>🧾 Cart Items</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/carts/{cartId}/items` | List cart items |
| ![GET](https://img.shields.io/badge/GET-blue) | `/carts/{cartId}/items/{itemId}` | Get specific cart item |
| ![POST](https://img.shields.io/badge/POST-green) | `/carts/{cartId}/items` | Add item to cart |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/carts/{cartId}/items/{itemId}/quantity` | Update quantity |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/carts/{cartId}/items/{itemId}` | Remove item |

---

### GET `/carts/{cartId}/items`

**Response `200 OK`**
```json
{
  "cartId": 1,
  "customerId": 1,
  "data": [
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
  ],
  "cartTotalAmount": 87.50
}
```

---

### GET `/carts/{cartId}/items/{itemId}`

**Response `200 OK`**
```json
{
  "id": 1,
  "cartId": 1,
  "productId": 5,
  "productName": "Milk",
  "quantity": 3,
  "unitPrice": 12.50,
  "totalPrice": 37.50
}
```

---

### POST `/carts/{cartId}/items`

**Request Body**
```json
{
  "productId": 5,
  "quantity": 2
}
```

**Response `201 Created`**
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

**Response `400 Bad Request`**
```json
{
  "error": "Insufficient stock",
  "available": 1,
  "requested": 2
}
```

---

### PATCH `/carts/{cartId}/items/{itemId}/quantity`

**Request Body**
```json
{
  "quantity": 5
}
```

**Response `200 OK`**
```json
{
  "id": 1,
  "productId": 5,
  "productName": "Milk",
  "quantity": 5,
  "unitPrice": 12.50,
  "totalPrice": 62.50
}
```

---

### DELETE `/carts/{cartId}/items/{itemId}`

**Response `200 OK`**
```json
{
  "id": 1,
  "message": "Item removed from cart successfully"
}
```

</details>

---


# 📑 Orders Module

**Entities:** `Order` · `OrderItem` 

<details open>
<summary><strong>📦 Orders</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/orders` | List all orders |
| ![GET](https://img.shields.io/badge/GET-blue) | `/orders/{id}` | Get order by ID |
| ![GET](https://img.shields.io/badge/GET-blue) | `/customers/{id}/orders` | List customer orders |
| ![POST](https://img.shields.io/badge/POST-green) | `/orders` | Create order from cart |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/orders/{id}/status` | Update order status |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/orders/{id}` | Delete order (Admin) |

---

### GET `/orders`

**Query Parameters:** `?status=pending`, `?page=1&limit=10`

**Response `200 OK`**
```json
{
  "data": [
    {
      "id": 1,
      "customerId": 1,
      "userName": "John Doe",
      "orderDate": "2024-06-01T10:00:00Z",
      "totalAmount": 87.50,
      "deliveryAddress": "Apartment 4B, Building 12, Nablus, Palestine",
      "contactPhone": "+970599999999",
      "orderStatus": "pending"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 150
  }
}
```

---

### GET `/orders/{id}`

**Response `200 OK`**
```json
{
  "id": 1,
  "customerId": 1,
  "userName": "John Doe",
  "orderDate": "2024-06-01T10:00:00Z",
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
    }
  ]
}
```

---

### GET `/customers/{id}/orders`

**Response `200 OK`**
```json
{
  "customerId": 1,
  "data": [
    {
      "id": 1,
      "orderDate": "2024-06-01T10:00:00Z",
      "totalAmount": 87.50,
      "orderStatus": "confirmed"
    },
    {
      "id": 2,
      "orderDate": "2024-05-15T08:00:00Z",
      "totalAmount": 45.00,
      "orderStatus": "delivered"
    }
  ]
}
```

---

### POST `/orders`

> Creates the order from cart data. Items and totals are copied from the cart — the `items` array in the body tells the Order Service which products and quantities to record.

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

### PATCH `/orders/{id}/status`

**Request Body**
```json
{
  "orderStatus": "confirmed"
}
```

> `orderStatus` accepts: `pending` | `confirmed` | `processing` | `shipped` | `delivered` | `cancelled`

**Response `200 OK`**
```json
{
  "id": 15,
  "orderStatus": "confirmed",
  "message": "Order status updated successfully"
}
```

**Response `409 Conflict`**
```json
{
  "error": "Invalid status transition",
  "currentStatus": "delivered",
  "requestedStatus": "confirmed",
  "message": "Cannot transition from delivered to confirmed"
}
```

---

### DELETE `/orders/{id}`

**Response `200 OK`**
```json
{
  "id": 1,
  "message": "Order record permanently deleted"
}
```

</details>

<details>
<summary><strong>🧾 Order Items</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/orders/{id}/items` | List all items in an order |
| ![GET](https://img.shields.io/badge/GET-blue) | `/orders/{id}/items/{itemId}` | Get a specific order item |

---

### GET `/orders/{id}/items`

**Response `200 OK`**
```json
{
  "orderId": 1,
  "data": [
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
  ],
  "orderTotalAmount": 87.50
}
```

---

### GET `/orders/{id}/items/{itemId}`

**Response `200 OK`**
```json
{
  "id": 1,
  "orderId": 1,
  "productId": 5,
  "productName": "Milk",
  "quantity": 3,
  "unitPrice": 12.50,
  "totalPrice": 37.50
}
```

</details>

---

# 💳 Payment Module

**Entities:** `CartPayment` ·  `OrderPayment`

<details>
<summary><strong>💳 Cart Payment</strong></summary>

> Payment is taken against the cart before the order is created. On checkout success, this data is copied to `OrderPayment` and the cart (including this record) is deleted. However, this does not happen directly.

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/carts/{cartId}/payment` | Get cart payment |
| ![POST](https://img.shields.io/badge/POST-green) | `/carts/{cartId}/payment` | Create cart payment |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/carts/{cartId}/payment/status` | Update cart payment status |

---

### GET `/carts/{cartId}/payment`

**Response `200 OK`**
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

**Response `404 Not Found`**
```json
{
  "error": "No payment found for this cart",
  "customerId": 1
}
```

---

### POST `/carts/{cartId}/payment`

**Request Body**
```json
{
  "paymentMethod": "credit_card",
  "paymentAmount": 87.50
}
```

> `paymentMethod` accepts: `credit_card` | `debit_card` | `cash` | `bank_transfer`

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

**Response `409 Conflict`**
```json
{
  "error": "A payment already exists for this cart",
  "cartId": 1,
  "existingPaymentId": 7
}
```

---

### PATCH `/carts/{cartId}/payment/status`

**Request Body**
```json
{
  "paymentStatus": "paid"
}
```

> `paymentStatus` accepts: `pending` | `paid` | `failed`

**Response `200 OK`**
```json
{
  "id": 7,
  "cartId": 1,
  "paymentStatus": "paid",
  "message": "Payment status updated successfully"
}
```

</details>


<details>
<summary><strong>💳 Order Payment</strong></summary>

> Created from `CartPayment` data on checkout success. `OrderId` is always populated. Only holds post-success states.

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/orders/{id}/payment` | Get order payment |
| ![POST](https://img.shields.io/badge/POST-green) | `/orders/{id}/payment` | Create order payment (from cart payment data) |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/orders/{id}/payment/refund` | Refund order payment |

---

### GET `/orders/{id}/payment`

**Response `200 OK`**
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

**Response `404 Not Found`**
```json
{
  "error": "No payment found for this order",
  "orderId": 15
}
```

---

### POST `/orders/{id}/payment`

> Called by the Orchestrator to persist the payment record under the order after successful cart payment.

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

**Response `409 Conflict`**
```json
{
  "error": "A payment already exists for this order",
  "orderId": 15,
  "existingPaymentId": 3
}
```

---

### PATCH `/orders/{id}/payment/refund`

**Response `200 OK`**
```json
{
  "id": 3,
  "orderId": 15,
  "paymentStatus": "refunded",
  "transactionReference": "TXN-20240601-001",
  "message": "Refund initiated successfully"
}
```

**Response `409 Conflict`**
```json
{
  "error": "Refund not applicable",
  "currentStatus": "refunded",
  "message": "Payment has already been refunded"
}
```

</details>

---


# 🚚 Shipping Module

**Entities:** `ShippingStatus` · `OrderShippingStatus` · `OrderShippingStatusHistory`

<details open>
<summary><strong>🚛 Shipping Statuses (Lookup Table)</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/shipping/statuses` | List all statuses |
| ![GET](https://img.shields.io/badge/GET-blue) | `/shipping/statuses/{id}` | Get status by ID |
| ![POST](https://img.shields.io/badge/POST-green) | `/shipping/statuses` | Add status |
| ![PUT](https://img.shields.io/badge/PUT-orange) | `/shipping/statuses/{id}` | Update status |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/shipping/statuses/{id}` | Remove status |

---

### GET `/shipping/statuses`

**Response `200 OK`**
```json
{
  "data": [
    {
      "id": 1,
      "shippingStatusName": "Pending",
      "shippingStatusDescription": "Order is awaiting shipment"
    },
    {
      "id": 2,
      "shippingStatusName": "Shipped",
      "shippingStatusDescription": "Package left warehouse"
    },
    {
      "id": 3,
      "shippingStatusName": "Delivered",
      "shippingStatusDescription": "Package delivered to customer"
    }
  ]
}
```

---

### GET `/shipping/statuses/{id}`

**Response `200 OK`**
```json
{
  "id": 2,
  "shippingStatusName": "Shipped",
  "shippingStatusDescription": "Package left warehouse"
}
```

---

### POST `/shipping/statuses`

**Request Body**
```json
{
  "shippingStatusName": "Out for Delivery",
  "shippingStatusDescription": "Package is out for delivery"
}
```

**Response `201 Created`**
```json
{
  "id": 4,
  "shippingStatusName": "Out for Delivery",
  "shippingStatusDescription": "Package is out for delivery"
}
```

---

### PUT `/shipping/statuses/{id}`

**Request Body**
```json
{
  "shippingStatusName": "Shipped",
  "shippingStatusDescription": "Package has left the warehouse and is in transit"
}
```

**Response `200 OK`**
```json
{
  "id": 2,
  "shippingStatusName": "Shipped",
  "shippingStatusDescription": "Package has left the warehouse and is in transit"
}
```

---

### DELETE `/shipping/statuses/{id}`

**Response `200 OK`**
```json
{
  "id": 4,
  "message": "Shipping status removed successfully"
}
```

</details>

<details>
<summary><strong>📍 Order Shipping Status (Current State)</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/orders/{id}/shipping` | Get current shipping status |
| ![POST](https://img.shields.io/badge/POST-green) | `/orders/{id}/shipping` | Assign initial status |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/orders/{id}/shipping/status` | Update shipping status |

---

### GET `/orders/{id}/shipping`

**Response `200 OK`**
```json
{
  "orderShippingStatusId": 1,
  "orderId": 1,
  "shippingStatusId": 2,
  "shippingStatusName": "Shipped",
  "dateCreated": "2024-06-01T12:00:00Z",
  "dateLastUpdated": "2024-06-02T08:30:00Z"
}
```

**Response `404 Not Found`**
```json
{
  "error": "No shipping status assigned to this order yet",
  "orderId": 1
}
```

---

### POST `/orders/{id}/shipping`

**Request Body**
```json
{
  "shippingStatusId": 1
}
```

**Response `201 Created`**
```json
{
  "orderShippingStatusId": 1,
  "orderId": 1,
  "shippingStatusId": 1,
  "shippingStatusName": "Pending",
  "dateCreated": "2024-06-01T12:00:00Z",
  "dateLastUpdated": "2024-06-01T12:00:00Z"
}
```

**Response `409 Conflict`**
```json
{
  "error": "Shipping status already assigned to this order",
  "orderId": 1,
  "currentShippingStatusId": 1
}
```

---

### PATCH `/orders/{id}/shipping/status`

**Request Body**
```json
{
  "shippingStatusId": 2
}
```

**Response `200 OK`**
```json
{
  "orderShippingStatusId": 1,
  "orderId": 1,
  "shippingStatusId": 2,
  "shippingStatusName": "Shipped",
  "dateLastUpdated": "2024-06-02T08:30:00Z"
}
```

</details>

<details>
<summary><strong>📜 Shipping Status History (Audit Log)</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/orders/{id}/shipping/history` | Get shipping history |
| ![GET](https://img.shields.io/badge/GET-blue) | `/orders/{id}/shipping/history/{historyId}` | Get history entry |
| ![POST](https://img.shields.io/badge/POST-green) | `/orders/{id}/shipping/history` | Create history entry |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/orders/{id}/shipping/history` | Delete all history |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/orders/{id}/shipping/history/{historyId}` | Delete specific history entry |

---

### GET `/orders/{id}/shipping/history`

**Query Parameters:** `?page=1&limit=10`

**Response `200 OK`**
```json
{
  "orderId": 1,
  "data": [
    {
      "id": 1,
      "orderShippingStatusId": 1,
      "shippingStatusId": 1,
      "shippingStatusName": "Pending",
      "dateLastUpdated": "2024-06-01T12:00:00Z"
    },
    {
      "id": 2,
      "orderShippingStatusId": 1,
      "shippingStatusId": 2,
      "shippingStatusName": "Shipped",
      "dateLastUpdated": "2024-06-02T08:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 3
  }
}
```

---

### GET `/orders/{id}/shipping/history/{historyId}`

**Response `200 OK`**
```json
{
  "id": 2,
  "orderId": 1,
  "orderShippingStatusId": 1,
  "shippingStatusId": 2,
  "shippingStatusName": "Shipped",
  "dateLastUpdated": "2024-06-02T08:30:00Z"
}
```

---

### POST `/orders/{id}/shipping/history`

**Request Body**
```json
{
  "orderShippingStatusId": 1,
  "shippingStatusId": 3
}
```

**Response `201 Created`**
```json
{
  "id": 3,
  "orderId": 1,
  "orderShippingStatusId": 1,
  "shippingStatusId": 3,
  "shippingStatusName": "Delivered",
  "dateLastUpdated": "2024-06-03T14:00:00Z"
}
```

---

### DELETE `/orders/{id}/shipping/history`

**Response `200 OK`**
```json
{
  "orderId": 1,
  "message": "All shipping history for order deleted successfully"
}
```

---

### DELETE `/orders/{id}/shipping/history/{historyId}`

**Response `200 OK`**
```json
{
  "id": 2,
  "orderId": 1,
  "message": "Shipping history entry deleted successfully"
}
```

</details>

---

# 🔄 Batch & Validation Endpoints

> All endpoints follow `http /api/v1`.

---

# 📦 Products Module — Batch & Validation

<details open>
<summary><strong>🛍️ Batch Operations</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![POST](https://img.shields.io/badge/POST-green) | `/products/batch/query` | Fetch specific products by IDs |
| ![POST](https://img.shields.io/badge/POST-green) | `/products/batch/save` | Create or update multiple products |
| ![POST](https://img.shields.io/badge/POST-green) | `/products/batch/validate` | Validate multiple product payloads without persisting |
| ![POST](https://img.shields.io/badge/POST-green) | `/products/batch/validate-availability` | Validate availability status per product for checkout |

---

### POST `/products/batch/query`

**Request Body**
```json
{
  "ids": [1, 5, 8, 12]
}
```

**Response `200 OK`**
```json
{
  "data": [
    {
      "id": 1,
      "name": "Milk",
      "description": "Fresh dairy milk",
      "price": 12.50,
      "categoryId": 2,
      "category": "Dairy",
      "creationDate": "2024-03-10T09:00:00Z"
    },
    {
      "id": 5,
      "name": "Cheese",
      "description": "Aged cheddar cheese",
      "price": 25.00,
      "categoryId": 2,
      "category": "Dairy",
      "creationDate": "2024-03-12T09:00:00Z"
    }
  ],
  "requested": 4,
  "found": 2,
  "notFound": [8, 12]
}
```

**Response `400 Bad Request`**
```json
{
  "error": "Validation failed",
  "details": {
    "ids": "IDs list cannot be empty"
  }
}
```

---

### POST `/products/batch/save`

**Request Body**
```json
{
  "products": [
    {
      "name": "Milk",
      "description": "Fresh dairy milk",
      "price": 12.50,
      "categoryId": 2
    },
    {
      "name": "Yogurt",
      "description": "Natural plain yogurt",
      "price": 8.00,
      "categoryId": 2
    }
  ]
}
```

**Response `207 Multi-Status`**
```json
{
  "summary": {
    "total": 2,
    "succeeded": 1,
    "failed": 1
  },
  "results": [
    {
      "index": 0,
      "status": 201,
      "data": {
        "id": 10,
        "name": "Milk",
        "description": "Fresh dairy milk",
        "price": 12.50,
        "categoryId": 2,
        "creationDate": "2024-06-01T08:00:00Z"
      }
    },
    {
      "index": 1,
      "status": 400,
      "error": "Validation failed",
      "details": {
        "categoryId": "Category not found"
      }
    }
  ]
}
```

---

### POST `/products/batch/validate`

**Request Body**
```json
{
  "products": [
    {
      "name": "Milk",
      "description": "Fresh dairy milk",
      "price": 12.50,
      "categoryId": 2
    },
    {
      "name": "",
      "description": "No name product",
      "price": -5.00,
      "categoryId": 99
    }
  ]
}
```

**Response `200 OK`**
```json
{
  "summary": {
    "total": 2,
    "valid": 1,
    "invalid": 1
  },
  "results": [
    {
      "index": 0,
      "valid": true
    },
    {
      "index": 1,
      "valid": false,
      "errors": {
        "name": "Product name is required",
        "price": "Price must be a positive number",
        "categoryId": "Category not found"
      }
    }
  ]
}
```

---

### POST `/products/batch/validate-availability`

> Called by the Orchestrator during checkout — Step 1 of 2.
> Checks that each product **exists** and its `availabilityStatus` is `available`.
> Does **not** check stock quantity — that is handled by `/inventory/batch/validate-stock`.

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

</details>

---

# 📊 Inventory Module — Batch & Validation

<details open>
<summary><strong>📦 Batch Operations</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![POST](https://img.shields.io/badge/POST-green) | `/inventory/batch/validate-stock` | Validate stock quantity per item for checkout |

---

### POST `/inventory/batch/validate-stock`

> Called by the Orchestrator during checkout — Step 2 of 2.
> Checks that `availableQuantity >= requestedQuantity` for each item.
> Does **not** decrement stock.

**Request Body**
```json
{
  "items": [
    { "productId": 5, "requestedQuantity": 3 },
    { "productId": 8, "requestedQuantity": 2 }
  ]
}
```

**Response `200 OK` — all sufficient**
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

**Response `200 OK` — one or more insufficient**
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

**Response `404 Not Found`**
```json
{
  "error": "One or more inventory records not found",
  "notFound": [8]
}
```

</details>

---

# 👤 Customer Module — Batch

<details open>
<summary><strong>👥 Batch Operations</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![POST](https://img.shields.io/badge/POST-green) | `/customers/batch/query` | Fetch specific customers by IDs |
| ![POST](https://img.shields.io/badge/POST-green) | `/customers/batch/validate` | Validate multiple customer payloads |

---

### POST `/customers/batch/query`

**Request Body**
```json
{
  "ids": [1, 2, 5]
}
```

**Response `200 OK`**
```json
{
  "data": [
    {
      "id": 1,
      "fullName": "John Doe",
      "emailAddress": "john@example.com",
      "phoneNumber": "+970599999999",
      "accountCreationDate": "2024-01-15T10:30:00Z",
      "accountStatus": "active"
    },
    {
      "id": 2,
      "fullName": "Jane Smith",
      "emailAddress": "jane@example.com",
      "phoneNumber": "+970598888888",
      "accountCreationDate": "2024-02-10T09:00:00Z",
      "accountStatus": "active"
    }
  ],
  "requested": 3,
  "found": 2,
  "notFound": [5]
}
```

**Response `400 Bad Request`**
```json
{
  "error": "Validation failed",
  "details": {
    "ids": "IDs list cannot be empty"
  }
}
```

---

### POST `/customers/batch/validate`

**Request Body**
```json
{
  "customers": [
    {
      "fullName": "John Doe",
      "emailAddress": "john@example.com",
      "phoneNumber": "+970599999999"
    },
    {
      "fullName": "",
      "emailAddress": "not-an-email",
      "phoneNumber": "123"
    }
  ]
}
```

**Response `200 OK`**
```json
{
  "summary": {
    "total": 2,
    "valid": 1,
    "invalid": 1
  },
  "results": [
    { "index": 0, "valid": true },
    {
      "index": 1,
      "valid": false,
      "errors": {
        "fullName": "Full name is required",
        "emailAddress": "Invalid email format",
        "phoneNumber": "Invalid phone number format"
      }
    }
  ]
}
```

</details>

---

# 📑 Orders Module — Batch

<details open>
<summary><strong>📦 Batch Operations</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![POST](https://img.shields.io/badge/POST-green) | `/orders/batch/query` | Fetch specific orders by IDs |

---

### POST `/orders/batch/query`

**Request Body**
```json
{
  "ids": [1, 2, 10]
}
```

**Response `200 OK`**
```json
{
  "data": [
    {
      "id": 1,
      "customerId": 1,
      "userName": "John Doe",
      "orderDate": "2024-06-01T10:00:00Z",
      "totalAmount": 87.50,
      "deliveryAddress": "Apartment 4B, Building 12, Nablus, Palestine",
      "contactPhone": "+970599999999",
      "orderStatus": "confirmed"
    },
    {
      "id": 2,
      "customerId": 3,
      "userName": "Jane Smith",
      "orderDate": "2024-06-02T11:00:00Z",
      "totalAmount": 45.00,
      "deliveryAddress": "Floor 3, Tech Park, Ramallah, Palestine",
      "contactPhone": "+970598765432",
      "orderStatus": "delivered"
    }
  ],
  "requested": 3,
  "found": 2,
  "notFound": [10]
}
```

**Response `400 Bad Request`**
```json
{
  "error": "Validation failed",
  "details": {
    "ids": "IDs list cannot be empty"
  }
}
```

</details>

---

## Design Notes

| Decision | Rationale |
|---|---|
| `availableQuantity` and `availabilityStatus` moved to Inventory | Clear bounded context separation — Product Service owns catalog data, Inventory Service owns stock state |
| `CartPayment` as cart sub-resource | Payment occurs before the order exists; scoping it under the cart avoids a nullable `orderId` on `OrderPayment` |
| `OrderPayment` only holds `paid` / `refunded` | Pre-order states (`pending`, `failed`) are transient and live only on `CartPayment` |
| `DELETE /carts/{cartId}` is a hard delete | Cart is a transient entity; after checkout succeeds it has no further purpose |
| Two-step checkout validation | `validate-availability` is Product Service's concern; `validate-stock` is Inventory Service's concern — mixing them violated service boundaries |
| `POST` for batch queries | `GET` with a body is non-standard; `POST /batch/query` is the accepted REST pattern |
| `207 Multi-Status` for batch save | Allows partial success — each item reports its own status independently |
| `200 OK` for validation failures | The HTTP call succeeded; `valid: false` is a business result, not a transport error |
