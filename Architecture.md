# Microservices — Layered Architecture
> Each service is an **independent solution** (`.sln`) with **one project** split into **4 layers by folders**.

---

## Solution Structure Overview

```
/ECommerce
│
├── /CustomerService
│   └── CustomerService.sln
│
├── /ProductCatalogService
│   └── ProductCatalogService.sln
│
├── /InventoryService
│   └── InventoryService.sln
│
├── /CartService
│   └── CartService.sln
│
├── /OrderService
│   └── OrderService.sln
│
├── /PaymentService
│   └── PaymentService.sln
│
├── /ShippingService
│   └── ShippingService.sln
│
├── /OrchestratorService
│   └── OrchestratorService.sln
│
└── docker-compose.yml
```

---

## Customer Service

```
/CustomerService
│
├── CustomerService.sln
├── CustomerService.csproj
├── Program.cs
├── appsettings.json
├── Dockerfile
│
├── /API                                     # Layer 1 — Presentation
│   └── /Controllers
│       ├── CustomersController.cs
│       └── AddressesController.cs
│
├── /Services                                # Layer 2 — Business Logic
│   ├── CustomerService.cs
│   ├── AddressService.cs
│   └── /Interfaces
│       ├── ICustomerService.cs
│       └── IAddressService.cs
│
├── /Repository                              # Layer 3 — Data Access
│   ├── CustomerRepository.cs
│   ├── AddressRepository.cs
│   └── /Interfaces
│       ├── ICustomerRepository.cs
│       └── IAddressRepository.cs
│
├── /Database                                # Layer 4 — Database
│   ├── CustomerDbContext.cs
│   └── /Migrations
│
├── /Models
│   ├── Customer.cs
│   └── Address.cs
│
└── /DTOs
    ├── CustomerDto.cs
    └── AddressDto.cs
```

---

## Product Catalog Service

```
/ProductCatalogService
│
├── ProductCatalogService.sln
├── ProductCatalogService.csproj
├── Program.cs
├── appsettings.json
├── Dockerfile
│
├── /API                                     # Layer 1 — Presentation
│   └── /Controllers
│       ├── ProductsController.cs
│       └── CategoriesController.cs
│
├── /Services                                # Layer 2 — Business Logic
│   ├── ProductService.cs
│   ├── CategoryService.cs
│   └── /Interfaces
│       ├── IProductService.cs
│       └── ICategoryService.cs
│
├── /Repository                              # Layer 3 — Data Access
│   ├── ProductRepository.cs
│   ├── CategoryRepository.cs
│   └── /Interfaces
│       ├── IProductRepository.cs
│       └── ICategoryRepository.cs
│
├── /Database                                # Layer 4 — Database
│   ├── ProductCatalogDbContext.cs
│   └── /Migrations
│
├── /Models
│   ├── Product.cs
│   └── Category.cs
│
└── /DTOs
    ├── ProductDto.cs
    └── CategoryDto.cs
```

---

## Inventory Service

```
/InventoryService
│
├── InventoryService.sln
├── InventoryService.csproj
├── Program.cs
├── appsettings.json
├── Dockerfile
│
├── /API                                     # Layer 1 — Presentation
│   └── /Controllers
│       └── InventoryController.cs
│
├── /Services                                # Layer 2 — Business Logic
│   ├── InventoryService.cs
│   └── /Interfaces
│       └── IInventoryService.cs
│
├── /Repository                              # Layer 3 — Data Access
│   ├── InventoryRepository.cs
│   └── /Interfaces
│       └── IInventoryRepository.cs
│
├── /Database                                # Layer 4 — Database
│   ├── InventoryDbContext.cs
│   └── /Migrations
│
├── /Models
│   └── InventoryTransaction.cs
│
└── /DTOs
    └── InventoryDto.cs
```

---

## Cart Service

```
/CartService
│
├── CartService.sln
├── CartService.csproj
├── Program.cs
├── appsettings.json
├── Dockerfile
│
├── /API                                     # Layer 1 — Presentation
│   └── /Controllers
│       └── CartController.cs
│
├── /Services                                # Layer 2 — Business Logic
│   ├── CartService.cs
│   └── /Interfaces
│       └── ICartService.cs
│
├── /Repository                              # Layer 3 — Data Access
│   ├── CartRepository.cs
│   └── /Interfaces
│       └── ICartRepository.cs
│
├── /Database                                # Layer 4 — Database
│   ├── CartDbContext.cs
│   └── /Migrations
│
├── /Models
│   ├── Cart.cs
│   └── CartItem.cs
│
└── /DTOs
    ├── CartDto.cs
    └── CartItemDto.cs
```

---

## Order Service

```
/OrderService
│
├── OrderService.sln
├── OrderService.csproj
├── Program.cs
├── appsettings.json
├── Dockerfile
│
├── /API                                     # Layer 1 — Presentation
│   └── /Controllers
│       └── OrdersController.cs
│
├── /Services                                # Layer 2 — Business Logic
│   ├── OrderService.cs
│   └── /Interfaces
│       └── IOrderService.cs
│
├── /Repository                              # Layer 3 — Data Access
│   ├── OrderRepository.cs
│   └── /Interfaces
│       └── IOrderRepository.cs
│
├── /Database                                # Layer 4 — Database
│   ├── OrderDbContext.cs
│   └── /Migrations
│
├── /Models
│   ├── Order.cs
│   └── OrderItem.cs
│
└── /DTOs
    ├── OrderDto.cs
    └── OrderItemDto.cs
```

---

## Payment Service

```
/PaymentService
│
├── PaymentService.sln
├── PaymentService.csproj
├── Program.cs
├── appsettings.json
├── Dockerfile
│
├── /API                                     # Layer 1 — Presentation
│   └── /Controllers
│       └── PaymentsController.cs
│
├── /Services                                # Layer 2 — Business Logic
│   ├── PaymentService.cs
│   └── /Interfaces
│       └── IPaymentService.cs
│
├── /Repository                              # Layer 3 — Data Access
│   ├── PaymentRepository.cs
│   └── /Interfaces
│       └── IPaymentRepository.cs
│
├── /Database                                # Layer 4 — Database
│   ├── PaymentDbContext.cs
│   └── /Migrations
│
├── /Models
│   └── Payment.cs
│
└── /DTOs
    └── PaymentDto.cs
```

---

## Shipping Service

```
/ShippingService
│
├── ShippingService.sln
├── ShippingService.csproj
├── Program.cs
├── appsettings.json
├── Dockerfile
│
├── /API                                     # Layer 1 — Presentation
│   └── /Controllers
│       └── ShippingController.cs
│
├── /Services                                # Layer 2 — Business Logic
│   ├── ShippingService.cs
│   └── /Interfaces
│       └── IShippingService.cs
│
├── /Repository                              # Layer 3 — Data Access
│   ├── ShippingRepository.cs
│   └── /Interfaces
│       └── IShippingRepository.cs
│
├── /Database                                # Layer 4 — Database
│   ├── ShippingDbContext.cs
│   └── /Migrations
│
├── /Models
│   ├── ShippingStatus.cs                    # Lookup: Pending, Shipped, Delivered, etc.
│   ├── OrderShippingStatus.cs               # Current state of a specific order
│   └── OrderShippingHistory.cs              # Historical log entries
│
└── /DTOs
    ├── ShippingDto.cs
    └── ShippingHistoryDto.cs
```

---

## Orchestrator Service

```
/OrchestratorService
│
├── OrchestratorService.sln
├── OrchestratorService.csproj
├── Program.cs
├── appsettings.json
├── Dockerfile
│
├── /API                                     # Layer 1 — Presentation
│   └── /Controllers
│       └── WorkflowController.cs            # e.g. POST /checkout, POST /cancel-order
│
├── /Services                                # Layer 2 — Business Logic (Saga / Workflow)
│   ├── CheckoutWorkflow.cs
│   ├── CancelOrderWorkflow.cs
│   └── /Interfaces
│       └── IWorkflowService.cs
│
├── /Repository                              # Layer 3 — Data Access (saga state persistence)
│   ├── WorkflowRepository.cs
│   └── /Interfaces
│       └── IWorkflowRepository.cs
│
├── /Database                                # Layer 4 — Database (saga state store)
│   ├── OrchestratorDbContext.cs
│   └── /Migrations
│
├── /HttpClients                             # Typed HTTP clients to downstream services
│   ├── ProductCatalogClient.cs
│   ├── InventoryClient.cs
│   ├── CartClient.cs
│   ├── OrderClient.cs
│   ├── PaymentClient.cs
│   └── ShippingClient.cs
│
├── /Models
│   └── WorkflowState.cs                     # Tracks saga progress and compensation steps
│
└── /DTOs
    ├── CheckoutRequestDto.cs
    └── WorkflowStatusDto.cs
```

---

## Key Design Decisions

| Decision | Rationale |
|---|---|
| **One `.sln` per service** | Full team and deployment independence — each service is built, tested, and deployed separately |
| **One project per service** | Layered architecture uses folders not projects — simpler than Clean Architecture's 4-project split |
| **Separate Inventory Service** | Inventory transactions are a distinct bounded context from product catalog data |
| **`/HttpClients` in Orchestrator** | Orchestrator never shares a DB with other services — all cross-service calls go through typed HTTP clients |
| **`/Models` instead of `/Domain`** | Layered architecture term — no pretense of DDD; just plain entity classes |
| **`docker-compose.yml` at root** | Single compose file spins up all service containers regardless of separate solutions |