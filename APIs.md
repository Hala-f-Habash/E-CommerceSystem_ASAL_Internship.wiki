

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
      "availableQuantity": 50,
      "categoryId": 2,
      "category": "Dairy",
      "availabilityStatus": "available",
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
  "availableQuantity": 50,
  "categoryId": 2,
  "category": "Dairy",
  "availabilityStatus": "available",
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
  "categoryId": 2,
  "availableQuantity": 50,
  "availabilityStatus": "available"
}
```

**Response `201 Created`**
```json
{
  "id": 1,
  "name": "Milk",
  "description": "Fresh dairy milk",
  "price": 12.50,
  "availableQuantity": 50,
  "categoryId": 2,
  "availabilityStatus": "available",
  "creationDate": "2024-06-01T08:00:00Z"
}
```

---

### POST `/validate/product`

**Request Body**
```json
{
  "name": "Milk",
  "description": "Fresh dairy milk",
  "price": 12.50,
  "categoryId": 2,
  "availableQuantity": 50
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
  "categoryId": 2,
  "availableQuantity": 75,
  "availabilityStatus": "available"
}
```

**Response `200 OK`**
```json
{
  "id": 1,
  "name": "Milk - Updated",
  "description": "Premium fresh dairy milk",
  "price": 14.00,
  "availableQuantity": 75,
  "categoryId": 2,
  "availabilityStatus": "available",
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

**Entities:** `InventoryTransaction`

<details open>
<summary><strong>📦 Inventory</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/inventory` | List all inventory transactions |
| ![GET](https://img.shields.io/badge/GET-blue) | `/inventory/{productId}` | Get stock level and transactions |
| ![POST](https://img.shields.io/badge/POST-green) | `/inventory/transactions` | Record stock movement |
| ![GET](https://img.shields.io/badge/GET-blue) | `/inventory/{productId}/transactions` | Transaction history |
| ![GET](https://img.shields.io/badge/GET-blue) | `/inventory/low-stock` | List low stock products |

---

### GET `/inventory`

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

### GET `/inventory/{productId}`

**Response `200 OK`**
```json
{
  "productId": 5,
  "productName": "Milk",
  "currentStock": 50,
  "transactions": [
    {
      "id": 1,
      "quantityChange": 20,
      "type": "restock",
      "date": "2024-05-20T14:00:00Z"
    }
  ]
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

---

### GET `/inventory/{productId}/transactions`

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
      "quantityChange": -5,
      "type": "adjustment",
      "date": "2024-05-22T09:00:00Z"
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

---

# 🛒 Cart Module

**Entities:** `Cart` · `CartItem`

<details open>
<summary><strong>🧺 Cart</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/customers/{id}/cart` | Get active cart |
| ![POST](https://img.shields.io/badge/POST-green) | `/customers/{id}/cart` | Create cart |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/customers/{id}/cart` | Clear cart |

---

### GET `/customers/{id}/cart`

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
  "error": "No active cart found for this customer",
  "customerId": 1
}
```

---

### POST `/customers/{id}/cart`

**Response `201 Created`**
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

### DELETE `/customers/{id}/cart`

**Response `200 OK`**
```json
{
  "customerId": 1,
  "message": "Cart cleared successfully"
}
```

</details>

<details>
<summary><strong>🧾 Cart Items</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/customers/{id}/cart/items` | List cart items |
| ![GET](https://img.shields.io/badge/GET-blue) | `/customers/{id}/cart/items/{itemId}` | Get specific cart item |
| ![POST](https://img.shields.io/badge/POST-green) | `/customers/{id}/cart/items` | Add item to cart |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/customers/{id}/cart/items/{itemId}/quantity` | Update quantity |
| ![DELETE](https://img.shields.io/badge/DELETE-red) | `/customers/{id}/cart/items/{itemId}` | Remove item |

---

### GET `/customers/{id}/cart/items`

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

### GET `/customers/{id}/cart/items/{itemId}`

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

### POST `/customers/{id}/cart/items`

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

### PATCH `/customers/{id}/cart/items/{itemId}/quantity`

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

### DELETE `/customers/{id}/cart/items/{itemId}`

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
| ![POST](https://img.shields.io/badge/POST-green) | `/orders` | Place new order |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/orders/{id}/status`    | update order status (confirm, cancel, etc.)|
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
      "orderStatus": "pending"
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

**Request Body**
```json
{
  "customerId": 1,
  "addressId": 3,
  "items": [
    {
      "productId": 5,
      "quantity": 3
    },
    {
      "productId": 8,
      "quantity": 2
    }
  ]
}
```

**Response `201 Created`**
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

**Response `400 Bad Request`**
```json
{
  "error": "Insufficient stock for one or more items",
  "details": [
    {
      "productId": 5,
      "productName": "Milk",
      "requested": 3,
      "available": 1
    }
  ]
}
```

---

### PATCH `/orders/{id}/status`

**Request Body**
```json
{
  "status": "cancelled"
}
```

**Response `200 OK`**
```json
{
  "id": 1,
  "orderStatus": "cancelled",
  "message": "Order cancelled successfully"
}
```

**Response `409 Conflict`**
```json
{
  "error": "Order cannot be cancelled",
  "currentStatus": "shipped",
  "message": "Only pending orders can be cancelled"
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

**Entities:** `Payment`

<details open>
<summary><strong>💰 Payments</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![GET](https://img.shields.io/badge/GET-blue) | `/payments` | List all payments |
| ![GET](https://img.shields.io/badge/GET-blue) | `/payments/{id}` | Get payment by ID |
| ![GET](https://img.shields.io/badge/GET-blue) | `/orders/{id}/payment` | Get order payment |
| ![POST](https://img.shields.io/badge/POST-green) | `/payments` | Initiate payment |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/payments/{id}/refund` | Refund payment |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/payments/{id}/status` | Update payment status |
| ![PATCH](https://img.shields.io/badge/PATCH-purple) | `/payments/{id}/order`  | Update payment orderId|


---

### GET `/payments`

**Query Parameters:** `?status=pending`, `?page=1&limit=10`

**Response `200 OK`**
```json
{
  "data": [
    {
      "id": 1,
      "orderId": 1,
      "paymentAmount": 87.50,
      "paymentMethod": "credit_card",
      "paymentStatus": "paid",
      "transactionReference": "TXN-20240601-001",
      "paymentDate": "2024-06-01T10:05:00Z"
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

### GET `/payments/{id}`

**Response `200 OK`**
```json
{
  "id": 1,
  "orderId": 1,
  "paymentAmount": 87.50,
  "paymentMethod": "credit_card",
  "paymentStatus": "paid",
  "transactionReference": "TXN-20240601-001",
  "paymentDate": "2024-06-01T10:05:00Z"
}
```

---

### GET `/orders/{id}/payment`

**Response `200 OK`**
```json
{
  "orderId": 1,
  "payment": {
    "id": 1,
    "paymentAmount": 87.50,
    "paymentMethod": "credit_card",
    "paymentStatus": "paid",
    "transactionReference": "TXN-20240601-001",
    "paymentDate": "2024-06-01T10:05:00Z"
  }
}
```

---

### POST `/payments`

**Request Body**
```json
{
  "orderId": 1,
  "paymentMethod": "credit_card",
  "paymentAmount": 87.50
}
```

> `paymentMethod` accepts: `credit_card` | `debit_card` | `cash` | `bank_transfer`

**Response `201 Created`**
```json
{
  "id": 1,
  "orderId": 1,
  "paymentAmount": 87.50,
  "paymentMethod": "credit_card",
  "paymentStatus": "pending",
  "transactionReference": "TXN-20240601-001",
  "paymentDate": "2024-06-01T10:05:00Z"
}
```

**Response `400 Bad Request`**
```json
{
  "error": "Payment already exists for this order",
  "orderId": 1,
  "existingPaymentId": 1
}
```

---

### PATCH `/payments/{id}/refund`

**Response `200 OK`**
```json
{
  "id": 1,
  "paymentStatus": "refunded",
  "transactionReference": "TXN-20240601-001",
  "message": "Refund initiated successfully"
}
```

**Response `409 Conflict`**
```json
{
  "error": "Refund not applicable",
  "currentStatus": "pending",
  "message": "Only paid payments can be refunded"
}
```

---

### PATCH `/payments/{id}/status`

**Request Body**
```json
{
  "paymentStatus": "paid"
}
```

> `paymentStatus` accepts: `pending` | `paid` | `failed` | `refunded`

**Response `200 OK`**
```json
{
  "id": 1,
  "paymentStatus": "paid",
  "message": "Payment status updated successfully"
}
```

### PATCH `/payments/{id}/order`

**Request Body**
```json
{
  "orderId": 115
}
```

**Response `200 OK`**
```json
{
  "id": 1
  "orderId": 115,
  "message": "Order ID updated successfully"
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
# 🔄 Batch & Validation Endpoints

> Addendum to the main API documentation. All endpoints follow `http/api/v1`.

---

# 📦 Products Module — Batch & Validation

<details open>
<summary><strong>🛍️ Batch Operations</strong></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| ![POST](https://img.shields.io/badge/POST-green) | `/products/batch/query` | Fetch specific products by IDs |
| ![POST](https://img.shields.io/badge/POST-green) | `/products/batch/save` | Create or update multiple products |
| ![POST](https://img.shields.io/badge/POST-green) | `/products/batch/validate` | Validate multiple product payloads without persisting |
| ![POST](https://img.shields.io/badge/POST-green) | `/products/batch/checkout-validation` | Validate quantity and availability for checkout |

---

### POST `/products/batch/query`
Fetch a specific set of products by their IDs. Replaces multiple `GET /products/{id}` calls.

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
      "availableQuantity": 50,
      "categoryId": 2,
      "category": "Dairy",
      "availabilityStatus": "available",
      "creationDate": "2024-03-10T09:00:00Z"
    },
    {
      "id": 5,
      "name": "Cheese",
      "description": "Aged cheddar cheese",
      "price": 25.00,
      "availableQuantity": 30,
      "categoryId": 2,
      "category": "Dairy",
      "availabilityStatus": "available",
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
Create or update multiple products in one request. Each item is treated independently — partial success is allowed.

**Request Body**
```json
{
  "products": [
    {
      "name": "Milk",
      "description": "Fresh dairy milk",
      "price": 12.50,
      "categoryId": 2,
      "availableQuantity": 50,
      "availabilityStatus": "available"
    },
    {
      "name": "Yogurt",
      "description": "Natural plain yogurt",
      "price": 8.00,
      "categoryId": 2,
      "availableQuantity": 100,
      "availabilityStatus": "available"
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
        "availableQuantity": 50,
        "categoryId": 2,
        "availabilityStatus": "available",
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
Validate multiple product payloads at once without persisting. Useful for bulk import pre-checks.

**Request Body**
```json
{
  "products": [
    {
      "name": "Milk",
      "description": "Fresh dairy milk",
      "price": 12.50,
      "categoryId": 2,
      "availableQuantity": 50,
      "availabilityStatus": "available"
    },
    {
      "name": "",
      "description": "No name product",
      "price": -5.00,
      "categoryId": 99,
      "availableQuantity": 10,
      "availabilityStatus": "available"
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

### POST `/products/batch/checkout-validation`
Validates that each product in the checkout list has sufficient quantity and is currently available. Called by the Orchestrator during the checkout workflow — **does not decrement stock**.

**Request Body**
```json
{
  "items": [
    {
      "productId": 1,
      "requestedQuantity": 3
    },
    {
      "productId": 5,
      "requestedQuantity": 2
    },
    {
      "productId": 8,
      "requestedQuantity": 1
    }
  ]
}
```

**Response `200 OK`** — all items passed
```json
{
  "valid": true,
  "items": [
    {
      "productId": 1,
      "productName": "Milk",
      "requestedQuantity": 3,
      "availableQuantity": 50,
      "availabilityStatus": "available",
      "valid": true
    },
    {
      "productId": 5,
      "productName": "Cheese",
      "requestedQuantity": 2,
      "availableQuantity": 30,
      "availabilityStatus": "available",
      "valid": true
    },
    {
      "productId": 8,
      "productName": "Yogurt",
      "requestedQuantity": 1,
      "availableQuantity": 20,
      "availabilityStatus": "available",
      "valid": true
    }
  ]
}
```

**Response `200 OK`** — one or more items failed validation
```json
{
  "valid": false,
  "items": [
    {
      "productId": 1,
      "productName": "Milk",
      "requestedQuantity": 3,
      "availableQuantity": 50,
      "availabilityStatus": "available",
      "valid": true
    },
    {
      "productId": 5,
      "productName": "Cheese",
      "requestedQuantity": 2,
      "availableQuantity": 1,
      "availabilityStatus": "available",
      "valid": false,
      "reason": "Insufficient stock"
    },
    {
      "productId": 8,
      "productName": "Yogurt",
      "requestedQuantity": 1,
      "availableQuantity": 0,
      "availabilityStatus": "out_of_stock",
      "valid": false,
      "reason": "Product is out of stock"
    }
  ]
}
```

**Response `404 Not Found`** — one or more product IDs do not exist
```json
{
  "error": "One or more products not found",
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
Fetch a specific set of customers by their IDs.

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
Validate multiple customer payloads without persisting.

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
    {
      "index": 0,
      "valid": true
    },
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
Fetch a specific set of orders by their IDs. Useful for admin dashboards or bulk status checks.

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
      "orderStatus": "pending"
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
| `POST` for batch queries | `GET` with a body is non-standard; `POST /batch/query` is the accepted REST pattern for ID-based bulk fetches |
| `207 Multi-Status` for batch save | Allows partial success — each item reports its own status independently |
| `200 OK` for checkout validation failure | The HTTP call itself succeeded; `valid: false` is a business result, not a transport error |
| `checkout-validation` returns `200` even on failure | Lets the Orchestrator read the full per-item breakdown and decide compensation steps |
| Checkout validation does **not** decrement stock | Stock reservation is a separate step in the saga, triggered only after payment confirmation |
