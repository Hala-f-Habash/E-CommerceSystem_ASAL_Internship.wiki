# Microservices — Layered Architecture (N-Tier)
> Each service is an **independent solution** (`.sln`) containing **4 projects** — one per layer.
> Dependency flows strictly top to bottom: `API → BLL → DAL`, all referencing `Common`.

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

## Layer Pattern (applied to every service)

```
ServiceName.sln
│
├── ServiceName.API.csproj          # Layer 1 — Presentation
├── ServiceName.BLL.csproj          # Layer 2 — Business Logic
├── ServiceName.DAL.csproj          # Layer 3 — Data Access
└── ServiceName.Common.csproj       # Shared — Models & DTOs
```

**Project reference direction:**
```
API  ──references──►  BLL  ──references──►  DAL
 │                     │                     │
 └─────────────────────┴─────────────────────┴──►  Common
```

---

## Customer Service

```
CustomerService.sln
│
├── CustomerService.API.csproj                   # Layer 1 — Presentation
│   ├── Program.cs
│   ├── appsettings.json
│   ├── Dockerfile
│   └── /Controllers
│       ├── CustomersController.cs
│       └── AddressesController.cs
│
├── CustomerService.BLL.csproj                   # Layer 2 — Business Logic
│   ├── CustomerService.cs
│   ├── AddressService.cs
│   └── /Interfaces
│       ├── ICustomerService.cs
│       └── IAddressService.cs
│
├── CustomerService.DAL.csproj                   # Layer 3 — Data Access
│   ├── CustomerRepository.cs
│   ├── AddressRepository.cs
│   ├── CustomerDbContext.cs
│   ├── /Migrations
│   └── /Interfaces
│       ├── ICustomerRepository.cs
│       └── IAddressRepository.cs
│
└── CustomerService.Common.csproj                # Shared — Models & DTOs
    ├── /Models
    │   ├── Customer.cs
    │   └── Address.cs
    └── /DTOs
        ├── CustomerDto.cs
        └── AddressDto.cs
```

---

## Product Catalog Service

```
ProductCatalogService.sln
│
├── ProductCatalogService.API.csproj             # Layer 1 — Presentation
│   ├── Program.cs
│   ├── appsettings.json
│   ├── Dockerfile
│   └── /Controllers
│       ├── ProductsController.cs
│       └── CategoriesController.cs
│
├── ProductCatalogService.BLL.csproj             # Layer 2 — Business Logic
│   ├── ProductService.cs
│   ├── CategoryService.cs
│   └── /Interfaces
│       ├── IProductService.cs
│       └── ICategoryService.cs
│
├── ProductCatalogService.DAL.csproj             # Layer 3 — Data Access
│   ├── ProductRepository.cs
│   ├── CategoryRepository.cs
│   ├── ProductCatalogDbContext.cs
│   ├── /Migrations
│   └── /Interfaces
│       ├── IProductRepository.cs
│       └── ICategoryRepository.cs
│
└── ProductCatalogService.Common.csproj          # Shared — Models & DTOs
    ├── /Models
    │   ├── Product.cs
    │   └── Category.cs
    └── /DTOs
        ├── ProductDto.cs
        └── CategoryDto.cs
```

---

## Inventory Service

```
InventoryService.sln
│
├── InventoryService.API.csproj                  # Layer 1 — Presentation
│   ├── Program.cs
│   ├── appsettings.json
│   ├── Dockerfile
│   └── /Controllers
│       └── InventoryController.cs
│
├── InventoryService.BLL.csproj                  # Layer 2 — Business Logic
│   ├── InventoryService.cs
│   └── /Interfaces
│       └── IInventoryService.cs
│
├── InventoryService.DAL.csproj                  # Layer 3 — Data Access
│   ├── InventoryRepository.cs
│   ├── InventoryDbContext.cs
│   ├── /Migrations
│   └── /Interfaces
│       └── IInventoryRepository.cs
│
└── InventoryService.Common.csproj               # Shared — Models & DTOs
    ├── /Models
    │   └── InventoryTransaction.cs
    └── /DTOs
        └── InventoryDto.cs
```

---

## Cart Service

```
CartService.sln
│
├── CartService.API.csproj                       # Layer 1 — Presentation
│   ├── Program.cs
│   ├── appsettings.json
│   ├── Dockerfile
│   └── /Controllers
│       └── CartController.cs
│
├── CartService.BLL.csproj                       # Layer 2 — Business Logic
│   ├── CartService.cs
│   └── /Interfaces
│       └── ICartService.cs
│
├── CartService.DAL.csproj                       # Layer 3 — Data Access
│   ├── CartRepository.cs
│   ├── CartDbContext.cs
│   ├── /Migrations
│   └── /Interfaces
│       └── ICartRepository.cs
│
└── CartService.Common.csproj                    # Shared — Models & DTOs
    ├── /Models
    │   ├── Cart.cs
    │   └── CartItem.cs
    └── /DTOs
        ├── CartDto.cs
        └── CartItemDto.cs
```

---

## Order Service

```
OrderService.sln
│
├── OrderService.API.csproj                      # Layer 1 — Presentation
│   ├── Program.cs
│   ├── appsettings.json
│   ├── Dockerfile
│   └── /Controllers
│       └── OrdersController.cs
│
├── OrderService.BLL.csproj                      # Layer 2 — Business Logic
│   ├── OrderService.cs
│   └── /Interfaces
│       └── IOrderService.cs
│
├── OrderService.DAL.csproj                      # Layer 3 — Data Access
│   ├── OrderRepository.cs
│   ├── OrderDbContext.cs
│   ├── /Migrations
│   └── /Interfaces
│       └── IOrderRepository.cs
│
└── OrderService.Common.csproj                   # Shared — Models & DTOs
    ├── /Models
    │   ├── Order.cs
    │   └── OrderItem.cs
    └── /DTOs
        ├── OrderDto.cs
        └── OrderItemDto.cs
```

---

## Payment Service

```
PaymentService.sln
│
├── PaymentService.API.csproj                    # Layer 1 — Presentation
│   ├── Program.cs
│   ├── appsettings.json
│   ├── Dockerfile
│   └── /Controllers
│       └── PaymentsController.cs
│
├── PaymentService.BLL.csproj                    # Layer 2 — Business Logic
│   ├── PaymentService.cs
│   └── /Interfaces
│       └── IPaymentService.cs
│
├── PaymentService.DAL.csproj                    # Layer 3 — Data Access
│   ├── PaymentRepository.cs
│   ├── PaymentDbContext.cs
│   ├── /Migrations
│   └── /Interfaces
│       └── IPaymentRepository.cs
│
└── PaymentService.Common.csproj                 # Shared — Models & DTOs
    ├── /Models
    │   └── Payment.cs
    └── /DTOs
        └── PaymentDto.cs
```

---

## Shipping Service

```
ShippingService.sln
│
├── ShippingService.API.csproj                   # Layer 1 — Presentation
│   ├── Program.cs
│   ├── appsettings.json
│   ├── Dockerfile
│   └── /Controllers
│       └── ShippingController.cs
│
├── ShippingService.BLL.csproj                   # Layer 2 — Business Logic
│   ├── ShippingService.cs
│   └── /Interfaces
│       └── IShippingService.cs
│
├── ShippingService.DAL.csproj                   # Layer 3 — Data Access
│   ├── ShippingRepository.cs
│   ├── ShippingDbContext.cs
│   ├── /Migrations
│   └── /Interfaces
│       └── IShippingRepository.cs
│
└── ShippingService.Common.csproj                # Shared — Models & DTOs
    ├── /Models
    │   ├── ShippingStatus.cs                    # Lookup: Pending, Shipped, Delivered, etc.
    │   ├── OrderShippingStatus.cs               # Current state of a specific order
    │   └── OrderShippingHistory.cs              # Historical log entries
    └── /DTOs
        ├── ShippingDto.cs
        └── ShippingHistoryDto.cs
```

---

## Orchestrator Service

```
OrchestratorService.sln
│
├── OrchestratorService.API.csproj               # Layer 1 — Presentation
│   ├── Program.cs
│   ├── appsettings.json
│   ├── Dockerfile
│   └── /Controllers
│       └── WorkflowController.cs                # POST /checkout, POST /cancel-order
│
├── OrchestratorService.BLL.csproj               # Layer 2 — Business Logic (Saga / Workflow)
│   ├── CheckoutWorkflow.cs
│   ├── CancelOrderWorkflow.cs
│   ├── /Interfaces
│   │   └── IWorkflowService.cs
│   └── /HttpClients                             # Typed HTTP clients to downstream services
│       ├── ProductCatalogClient.cs
│       ├── InventoryClient.cs
│       ├── CartClient.cs
│       ├── OrderClient.cs
│       ├── PaymentClient.cs
│       └── ShippingClient.cs
│
├── OrchestratorService.DAL.csproj               # Layer 3 — Data Access (saga state store)
│   ├── WorkflowRepository.cs
│   ├── OrchestratorDbContext.cs
│   ├── /Migrations
│   └── /Interfaces
│       └── IWorkflowRepository.cs
│
└── OrchestratorService.Common.csproj            # Shared — Models & DTOs
    ├── /Models
    │   └── WorkflowState.cs                     # Tracks saga progress and compensation steps
    └── /DTOs
        ├── CheckoutRequestDto.cs
        └── WorkflowStatusDto.cs
```

---

## Key Design Decisions

| Decision | Rationale |
|---|---|
| **One `.sln` per service** | Full team and deployment independence — each service is built, tested, and deployed on its own |
| **4 projects per solution** | One project per layer enforces hard boundaries at compile time — illegal cross-layer access becomes a build error |
| **`Common` project** | Models and DTOs are shared across all layers — owned by no single layer to avoid forcing upward references |
| **`API` owns `Program.cs` and `Dockerfile`** | Entry point and container definition belong to the Presentation layer |
| **`HttpClients` inside `BLL`** | Cross-service HTTP calls are business logic in the Orchestrator — not data access |
| **Separate Inventory Service** | Inventory transactions are a distinct bounded context from product catalog data |
| **`docker-compose.yml` at root** | Single compose file spins up all service containers regardless of separate solutions |
| **No Application layer** | Orchestration is handled by the dedicated OrchestratorService — adding it inside each service would create an empty pass-through layer |
