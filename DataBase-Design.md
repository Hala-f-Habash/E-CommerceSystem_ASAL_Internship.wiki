# DB Diagram


--- 
<img width="1339" height="856" alt="image" src="https://github.com/user-attachments/assets/6b628c17-d378-40f4-a8a7-851327632746" />

---
>Notes
> * We can split the product's quantity and availability status into a new table called inventory. (optional)
> * Temporarily store Cart, Cart Items, and Cart-Payment records, then move them into Order.


# 🗄️ Database Design — E-Commerce System (Revised)

> Reflects the following structural changes from the previous version:
> - `Product` split into `Product` (catalog) and `ProductInventory` (stock state)
> - `Cart` is 1-1 with `Customer` (one active cart per customer at all times)
> - `CartPayment` added — payment is taken against the cart before the order exists
> - `Payment` renamed to `OrderPayment` — created from `CartPayment` on checkout success
> - `OrderId` on `OrderPayment` is now **NOT NULL** (no longer needs to be nullable)
> - Cart, CartItems, and CartPayment are **deleted** after successful order creation

---

## 👤 Customer Module

---

### Customer
| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `FullName` | NVARCHAR(150) | NOT NULL | |
| `EmailAddress` | NVARCHAR(255) | NOT NULL, UNIQUE | |
| `PhoneNumber` | NVARCHAR(20) | NOT NULL | |
| `AccountCreationDate` | DATETIME | NOT NULL, DEFAULT NOW() | |
| `AccountStatus` | NVARCHAR(20) | NOT NULL, DEFAULT `'active'` | `active` \| `inactive` \| `blocked` |

---

### Address
| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `CustomerId` | INT | FK → Customer(Id), NOT NULL | |
| `Title` | NVARCHAR(100) | NOT NULL | e.g. `Home`, `Office` |
| `Details` | NVARCHAR(500) | NOT NULL | Street / building details |
| `City` | NVARCHAR(100) | NOT NULL | |
| `Country` | NVARCHAR(100) | NOT NULL | |
| `PostalCode` | NVARCHAR(20) | NULL | |
| `ContactPhoneNumber` | NVARCHAR(20) | NOT NULL | |

---

## 📦 Product Module

---

### ProductCategory
| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `Name` | NVARCHAR(100) | NOT NULL, UNIQUE | |
| `Description` | NVARCHAR(500) | NULL | |
| `Status` | NVARCHAR(20) | NOT NULL, DEFAULT `'active'` | `active` \| `inactive` |

---

### Product
> Catalog-only data. Stock state has been moved to `ProductInventory`.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `CategoryId` | INT | FK → ProductCategory(Id), NOT NULL | |
| `Name` | NVARCHAR(200) | NOT NULL | |
| `Description` | NVARCHAR(1000) | NULL | |
| `Price` | DECIMAL(10,2) | NOT NULL | Must be > 0 |
| `CreationDate` | DATETIME | NOT NULL, DEFAULT NOW() | |

---

## 📊 Inventory Module

---

### ProductInventory
> 1-1 with `Product`. Owns the live stock state. Created alongside the product.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `ProductId` | INT | FK → Product(Id), NOT NULL, UNIQUE | Enforces 1-1 with Product |
| `AvailableQuantity` | INT | NOT NULL, DEFAULT 0 | Current stock level |
| `AvailabilityStatus` | NVARCHAR(30) | NOT NULL, DEFAULT `'available'` | `available` \| `out_of_stock` \| `inactive` \| `discontinued` |

---

### InventoryTransaction
| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `ProductId` | INT | FK → Product(Id), NOT NULL | |
| `QuantityChange` | INT | NOT NULL | Positive = stock in, Negative = stock out |
| `Type` | NVARCHAR(20) | NOT NULL | `restock` \| `adjustment` \| `return` \| `purchase` |
| `Date` | DATETIME | NOT NULL, DEFAULT NOW() | |

> Each transaction mutates `ProductInventory.AvailableQuantity` accordingly. The `purchase` type is used during checkout to decrement stock.

---

## 🛒 Cart Module

---

### Cart
> 1-N with `Customer`. A customer can have may carts.
> After a successful order is created, the cart (along with its items and payment) is saved in a session then ,after a period of time let's say a month, it is **deleted**. 

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `CustomerId` | INT | FK → Customer(Id), NOT NULL | 1-N with Customer |
| `CreationDate` | DATETIME | NOT NULL, DEFAULT NOW() | |
| `LastUpdateDate` | DATETIME | NOT NULL, DEFAULT NOW() | |
| `TotalAmount` | DECIMAL(10,2) | NOT NULL, DEFAULT 0.00 | Recalculated on item changes |
| `Status` | NVARCHAR(20) | NOT NULL, DEFAULT `'active'` | `active` \| `inactive` |


---

### CartItem
| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `CartId` | INT | FK → Cart(Id), NOT NULL | |
| `ProductId` | INT | FK → Product(Id), NOT NULL | |
| `ProductName` | NVARCHAR(200) | NOT NULL | Denormalized snapshot |
| `Quantity` | INT | NOT NULL | Must be > 0 |
| `UnitPrice` | DECIMAL(10,2) | NOT NULL | Snapshot of price at add time |
| `TotalPrice` | DECIMAL(10,2) | NOT NULL | `Quantity × UnitPrice` |

---



## 📑 Order Module

---

### Order
> Created from cart data on successful payment (not necessarly directly). Cart is deleted after this record is committed.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `CustomerId` | INT | FK → Customer(Id), NOT NULL | |
| `OrderDate` | DATETIME | NOT NULL, DEFAULT NOW() | |
| `TotalAmount` | DECIMAL(10,2) | NOT NULL | Copied from `Cart.TotalAmount` |
| `UserName` | NVARCHAR(150) | NOT NULL | Denormalized snapshot of customer name |
| `DeliveryAddress` | NVARCHAR(1000) | NOT NULL | Denormalized full address string at order time |
| `ContactPhone` | NVARCHAR(20) | NOT NULL | Denormalized snapshot of contact phone |
| `OrderStatus` | NVARCHAR(30) | NOT NULL, DEFAULT `'pending'` | `pending` \| `confirmed` \| `processing` \| `shipped` \| `delivered` \| `cancelled` |

---

### OrderItem
> Copied from `CartItem` records on successful order creation.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `OrderId` | INT | FK → Order(Id), NOT NULL | |
| `ProductId` | INT | FK → Product(Id), NOT NULL | |
| `ProductName` | NVARCHAR(200) | NOT NULL | Denormalized snapshot |
| `Quantity` | INT | NOT NULL | |
| `UnitPrice` | DECIMAL(10,2) | NOT NULL | Snapshot of price at order time |
| `TotalPrice` | DECIMAL(10,2) | NOT NULL | `Quantity × UnitPrice` |

---



## 💳 Payment Module 

--- 

### CartPayment
> Payment taken against the cart before the order is created.
> On checkout success, its data is copied into `OrderPayment` and then deleted.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `CartId` | INT | FK → Cart(Id), NOT NULL, UNIQUE | 1-1 with Cart |
| `PaymentAmount` | DECIMAL(10,2) | NOT NULL | Must match `Cart.TotalAmount` |
| `PaymentMethod` | NVARCHAR(30) | NOT NULL | `credit_card` \| `debit_card` \| `cash` \| `bank_transfer` |
| `PaymentStatus` | NVARCHAR(20) | NOT NULL, DEFAULT `'pending'` | `pending` \| `paid` \| `failed` |
| `TransactionReference` | NVARCHAR(100) | NOT NULL, UNIQUE | e.g. `TXN-20240601-001` |
| `PaymentDate` | DATETIME | NOT NULL, DEFAULT NOW() | |

---

### OrderPayment
> Copied from `CartPayment` on checkout success. `OrderId` is always populated — no nullable foreign key needed here.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `OrderId` | INT | FK → Order(Id), NOT NULL, UNIQUE | 1-1 with Order |
| `PaymentAmount` | DECIMAL(10,2) | NOT NULL | |
| `PaymentMethod` | NVARCHAR(30) | NOT NULL | `credit_card` \| `debit_card` \| `cash` \| `bank_transfer` |
| `PaymentStatus` | NVARCHAR(20) | NOT NULL, DEFAULT `'paid'` | `paid` \| `refunded` |
| `TransactionReference` | NVARCHAR(100) | NOT NULL, UNIQUE | Carried over from `CartPayment` |
| `PaymentDate` | DATETIME | NOT NULL | Carried over from `CartPayment` |

> `OrderPayment.PaymentStatus` only holds post-success states (`paid` \| `refunded`). Pre-order payment states (`pending` \| `failed`) live on `CartPayment` and are never copied to `OrderPayment`.

---



## 🚚 Shipping Module

---

### ShippingStatus *(Lookup Table)*
| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `ShippingStatusName` | NVARCHAR(100) | NOT NULL, UNIQUE | e.g. `Pending`, `Shipped`, `Delivered` |
| `ShippingStatusDescription` | NVARCHAR(500) | NULL | |

---

### OrderShippingStatus *(Current State)*
| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `OrderId` | INT | FK → Order(Id), NOT NULL, UNIQUE | 1-1 with Order |
| `ShippingStatusId` | INT | FK → ShippingStatus(Id), NOT NULL | |
| `DateCreated` | DATETIME | NOT NULL, DEFAULT NOW() | |
| `DateLastUpdated` | DATETIME | NOT NULL, DEFAULT NOW() | |

---

### OrderShippingStatusHistory *(Audit Log)*
| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `Id` | INT | PK, AUTO_INCREMENT | |
| `OrderShippingStatusId` | INT | FK → OrderShippingStatus(Id), NOT NULL | |
| `ShippingStatusId` | INT | FK → ShippingStatus(Id), NOT NULL | |
| `DateLastUpdated` | DATETIME | NOT NULL, DEFAULT NOW() | |

---

## 🔗 Relationships Summary

```
Customer ──< Cart ──── CartPayment          
Customer ──< Address
Cart ──< CartItem >── Product
Customer ──< Order ──── OrderPayment         
Order ──< OrderItem >── Product
Order ──── OrderShippingStatus ──< OrderShippingStatusHistory
OrderShippingStatus >── ShippingStatus
OrderShippingStatusHistory >── ShippingStatus
Product ──── ProductInventory                (1-1)
Product ──< InventoryTransaction
Product >── ProductCategory
```

---

## 🔄 Checkout Data Migration (on success)

```
CartItem(s)    ──copy──►  OrderItem(s)
CartPayment    ──copy──►  OrderPayment
Cart           ──────────────────────► DELETED (cascades to CartItems + CartPayment)
```

---

## 📋 Enum / Allowed Values Reference

| Table | Column | Allowed Values |
|-------|--------|----------------|
| Customer | AccountStatus | `active` \| `inactive` \| `blocked` |
| ProductCategory | Status | `active` \| `inactive` |
| ProductInventory | AvailabilityStatus | `available` \| `out_of_stock` \| `inactive` \| `discontinued` |
| InventoryTransaction | Type | `restock` \| `adjustment` \| `return` \| `purchase` |
| CartPayment | PaymentStatus | `pending` \| `paid` \| `failed` |
| OrderPayment | PaymentStatus | `paid` \| `refunded` |
| Order | OrderStatus | `pending` \| `confirmed` \| `processing` \| `shipped` \| `delivered` \| `cancelled` |
| Payment (both) | PaymentMethod | `credit_card` \| `debit_card` \| `cash` \| `bank_transfer` |


Let me look at the relevant files before answering.Good, I have a clear picture. Let me summarize all the changes before generating anything — confirm my understanding is correct.

---

