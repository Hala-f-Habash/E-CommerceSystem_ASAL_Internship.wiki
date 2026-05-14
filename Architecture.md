<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Microservices Architecture — .NET C# File Structure</h1>
<p>Each service is an <strong>independent .NET project</strong> with its own layered architecture (API → Service → Repository → Database). Shared concerns live in a common <code>SharedKernel</code> library. Multi-service workflows are coordinated by the <code>OrchestratorService</code>.</p>
<hr>
<h2>Solution Structure Overview</h2>
<pre><code>/ECommerce.sln
│
├── /src
│   ├── /SharedKernel                        # Shared contracts, base types, cross-cutting concerns
│   │
│   ├── /Services
│   │   ├── /CustomerService
│   │   ├── /ProductCatalogService           # Merged: Product + Inventory
│   │   ├── /CartService
│   │   ├── /OrderService
│   │   ├── /PaymentService
│   │   ├── /ShippingService
│   │   └── /OrchestratorService            # Coordinates multi-service workflows
│   │
│   └── /ApiGateway                          # Optional: single entry point / reverse proxy
│
└── /tests
    ├── /CustomerService.Tests
    ├── /ProductCatalogService.Tests
    ├── /OrchestratorService.Tests
    └── ...
</code></pre>
<hr>
<h2>Shared Kernel</h2>
<p>Shared types used across services (no business logic, no inter-service dependencies).</p>
<pre><code>/SharedKernel
    SharedKernel.csproj
    /Logging
        ILoggerService.cs
        LoggerService.cs
    /Middleware
        ExceptionHandlingMiddleware.cs
        RequestLoggingMiddleware.cs
    /Common
        BaseEntity.cs
        Result.cs                            # Result&lt;T&gt; pattern for error handling
        PagedResult.cs
</code></pre>
<hr>
<h2>Layered Architecture Per Service</h2>
<p>Every service follows the same four-layer structure:</p>
<pre><code>Layer               Project / Folder                Responsibility
─────────────────────────────────────────────────────────────────────
API Layer           {Service}.API                   REST controllers, routing, middleware
Service Layer       {Service}.Application           Business logic, orchestration, DTOs
Repository Layer    {Service}.Domain +              Interfaces (Domain), implementations (Infrastructure)
                    {Service}.Infrastructure
Database Layer      {Service}.Infrastructure        DbContext, migrations, EF Core config
</code></pre>
<hr>
<h2>Customer Service</h2>
<pre><code>/CustomerService
│
├── CustomerService.API/
│   ├── CustomerService.API.csproj
│   ├── Program.cs
│   ├── appsettings.json
│   └── /Controllers                         # API Layer — REST Controllers
│       └── CustomersController.cs
│
├── CustomerService.Application/
│   ├── CustomerService.Application.csproj
│   ├── /Services                            # Service Layer — Business Logic
│   │   └── CustomerService.cs
│   ├── /DTOs
│   │   └── CustomerDto.cs
│   └── /Interfaces
│       └── ICustomerService.cs
│
├── CustomerService.Domain/
│   ├── CustomerService.Domain.csproj
│   ├── /Entities                            # Core domain models
│   │   ├── Customer.cs
│   │   └── Address.cs
│   └── /Interfaces
│       └── ICustomerRepository.cs           # Repository Layer — Interface
│
└── CustomerService.Infrastructure/
    ├── CustomerService.Infrastructure.csproj
    ├── /Persistence                         # Database Layer
    │   ├── CustomerDbContext.cs
    │   └── /Migrations
    ├── /Repositories                        # Repository Layer — Implementation
    │   └── CustomerRepository.cs
    └── /Configuration
        └── CustomerEntityConfiguration.cs
</code></pre>
<hr>
<h2>Product Catalog Service</h2>
<blockquote>
<p>Merged from <strong>ProductService</strong> + <strong>InventoryService</strong> — product data and stock levels are tightly coupled reads, so they live in one bounded context.</p>
</blockquote>
<pre><code>/ProductCatalogService
│
├── ProductCatalogService.API/
│   ├── ProductCatalogService.API.csproj
│   ├── Program.cs
│   ├── appsettings.json
│   └── /Controllers                         # API Layer — REST Controllers
│       ├── ProductsController.cs
│       ├── CategoriesController.cs
│       └── InventoryController.cs
│
├── ProductCatalogService.Application/
│   ├── ProductCatalogService.Application.csproj
│   ├── /Services                            # Service Layer — Business Logic
│   │   ├── ProductService.cs
│   │   ├── CategoryService.cs
│   │   └── InventoryService.cs
│   ├── /DTOs
│   │   ├── ProductDto.cs
│   │   ├── CategoryDto.cs
│   │   └── InventoryDto.cs
│   ├── /Interfaces
│   │   ├── IProductService.cs
│   │   ├── ICategoryService.cs
│   │   └── IInventoryService.cs
│   └── /Validators                          # Input validation (FluentValidation)
│       ├── CreateProductValidator.cs
│       └── UpdateProductValidator.cs
│
├── ProductCatalogService.Domain/
│   ├── ProductCatalogService.Domain.csproj
│   ├── /Entities
│   │   ├── Product.cs
│   │   ├── Category.cs
│   │   └── InventoryTransaction.cs
│   └── /Interfaces
│       ├── IProductRepository.cs            # Repository Layer — Interface
│       └── IInventoryRepository.cs          # Repository Layer — Interface
│
└── ProductCatalogService.Infrastructure/
    ├── ProductCatalogService.Infrastructure.csproj
    ├── /Persistence                         # Database Layer
    │   ├── ProductCatalogDbContext.cs
    │   └── /Migrations
    ├── /Repositories                        # Repository Layer — Implementation
    │   ├── ProductRepository.cs
    │   └── InventoryRepository.cs
    └── /Configuration
        ├── ProductEntityConfiguration.cs
        ├── CategoryEntityConfiguration.cs
        └── InventoryEntityConfiguration.cs
</code></pre>
<hr>
<h2>Orchestrator Service</h2>
<blockquote>
<p>Active microservice that coordinates multi-step workflows across services (e.g., Place Order saga: reserve inventory → charge payment → create shipment). Implements the <strong>Saga / Process Manager</strong> pattern. Does <strong>not</strong> own any domain data.</p>
</blockquote>
<pre><code>/OrchestratorService
│
├── OrchestratorService.API/
│   ├── OrchestratorService.API.csproj
│   ├── Program.cs
│   ├── appsettings.json
│   └── /Controllers                         # API Layer — REST Controllers
│       └── WorkflowController.cs            # Triggers orchestrated flows (e.g. POST /checkout)
│
├── OrchestratorService.Application/
│   ├── OrchestratorService.Application.csproj
│   ├── /Workflows                           # Service Layer — Saga / workflow definitions
│   │   ├── CheckoutWorkflow.cs              # Cart → Order → Inventory → Payment → Shipping
│   │   └── CancelOrderWorkflow.cs
│   ├── /DTOs
│   │   ├── CheckoutRequestDto.cs
│   │   └── WorkflowStatusDto.cs
│   └── /Interfaces
│       └── IWorkflowService.cs
│
├── OrchestratorService.Domain/
│   ├── OrchestratorService.Domain.csproj
│   ├── /Entities
│   │   └── WorkflowState.cs                 # Tracks saga progress and compensation steps
│   └── /Interfaces
│       └── IWorkflowRepository.cs           # Repository Layer — Interface
│
└── OrchestratorService.Infrastructure/
    ├── OrchestratorService.Infrastructure.csproj
    ├── /Persistence                         # Database Layer — saga state store
    │   ├── OrchestratorDbContext.cs
    │   └── /Migrations
    ├── /Repositories                        # Repository Layer — Implementation
    │   └── WorkflowRepository.cs
    ├── /HttpClients                         # Typed HTTP clients to downstream services
    │   ├── ProductCatalogClient.cs
    │   ├── OrderClient.cs
    │   ├── PaymentClient.cs
    │   └── ShippingClient.cs
    └── /Configuration
        └── WorkflowStateConfiguration.cs
</code></pre>
<hr>
<pre><code>/CartService
│
├── CartService.API/
│   ├── CartService.API.csproj
│   ├── Program.cs
│   ├── appsettings.json
│   └── /Controllers                         # API Layer — REST Controllers
│       └── CartController.cs
│
├── CartService.Application/
│   ├── CartService.Application.csproj
│   ├── /Services                            # Service Layer — Business Logic
│   │   └── CartService.cs
│   ├── /DTOs
│   │   ├── CartDto.cs
│   │   └── CartItemDto.cs
│   └── /Interfaces
│       └── ICartService.cs
│
├── CartService.Domain/
│   ├── CartService.Domain.csproj
│   ├── /Entities
│   │   ├── Cart.cs
│   │   └── CartItem.cs
│   └── /Interfaces
│       └── ICartRepository.cs               # Repository Layer — Interface
│
└── CartService.Infrastructure/
    ├── CartService.Infrastructure.csproj
    ├── /Persistence                         # Database Layer
    │   ├── CartDbContext.cs
    │   └── /Migrations
    ├── /Repositories                        # Repository Layer — Implementation
    │   └── CartRepository.cs
    └── /Configuration
        └── CartEntityConfiguration.cs
</code></pre>
<hr>
<h2>Order Service</h2>
<pre><code>/OrderService
│
├── OrderService.API/
│   ├── OrderService.API.csproj
│   ├── Program.cs
│   ├── appsettings.json
│   └── /Controllers                         # API Layer — REST Controllers
│       └── OrdersController.cs
│
├── OrderService.Application/
│   ├── OrderService.Application.csproj
│   ├── /Services                            # Service Layer — Business Logic
│   │   └── OrderService.cs
│   ├── /DTOs
│   │   ├── OrderDto.cs
│   │   └── OrderItemDto.cs
│   └── /Interfaces
│       └── IOrderService.cs
│
├── OrderService.Domain/
│   ├── OrderService.Domain.csproj
│   ├── /Entities
│   │   ├── Order.cs
│   │   └── OrderItem.cs
│   └── /Interfaces
│       └── IOrderRepository.cs              # Repository Layer — Interface
│
└── OrderService.Infrastructure/
    ├── OrderService.Infrastructure.csproj
    ├── /Persistence                         # Database Layer
    │   ├── OrderDbContext.cs
    │   └── /Migrations
    ├── /Repositories                        # Repository Layer — Implementation
    │   └── OrderRepository.cs
    └── /Configuration
        └── OrderEntityConfiguration.cs
</code></pre>
<hr>
<h2>Payment Service</h2>
<pre><code>/PaymentService
│
├── PaymentService.API/
│   ├── PaymentService.API.csproj
│   ├── Program.cs
│   ├── appsettings.json
│   └── /Controllers                         # API Layer — REST Controllers
│       └── PaymentsController.cs
│
├── PaymentService.Application/
│   ├── PaymentService.Application.csproj
│   ├── /Services                            # Service Layer — Business Logic
│   │   └── PaymentService.cs
│   ├── /DTOs
│   │   └── PaymentDto.cs
│   └── /Interfaces
│       └── IPaymentService.cs
│
├── PaymentService.Domain/
│   ├── PaymentService.Domain.csproj
│   ├── /Entities
│   │   └── Payment.cs
│   └── /Interfaces
│       └── IPaymentRepository.cs            # Repository Layer — Interface
│
└── PaymentService.Infrastructure/
    ├── PaymentService.Infrastructure.csproj
    ├── /Persistence                         # Database Layer
    │   ├── PaymentDbContext.cs
    │   └── /Migrations
    ├── /Repositories                        # Repository Layer — Implementation
    │   └── PaymentRepository.cs
    └── /Configuration
        └── PaymentEntityConfiguration.cs
</code></pre>
<hr>
<h2>Shipping Service</h2>
<pre><code>/ShippingService
│
├── ShippingService.API/
│   ├── ShippingService.API.csproj
│   ├── Program.cs
│   ├── appsettings.json
│   └── /Controllers                         # API Layer — REST Controllers
│       └── ShippingController.cs
│
├── ShippingService.Application/
│   ├── ShippingService.Application.csproj
│   ├── /Services                            # Service Layer — Business Logic
│   │   └── ShippingService.cs
│   ├── /DTOs
│   │   ├── ShippingDto.cs
│   │   └── ShippingHistoryDto.cs
│   └── /Interfaces
│       └── IShippingService.cs
│
├── ShippingService.Domain/
│   ├── ShippingService.Domain.csproj
│   ├── /Entities
│   │   ├── ShippingStatus.cs                # Lookup: Pending, Shipped, Delivered, etc.
│   │   ├── OrderShippingStatus.cs           # Current state of a specific order
│   │   └── OrderShippingHistory.cs          # Historical log entries
│   └── /Interfaces
│       └── IShippingRepository.cs           # Repository Layer — Interface
│
└── ShippingService.Infrastructure/
    ├── ShippingService.Infrastructure.csproj
    ├── /Persistence                         # Database Layer
    │   ├── ShippingDbContext.cs
    │   └── /Migrations
    ├── /Repositories                        # Repository Layer — Implementation
    │   └── ShippingRepository.cs
    └── /Configuration
        ├── ShippingStatusConfiguration.cs
        └── OrderShippingHistoryConfiguration.cs
</code></pre>
<hr>
<h2>API Gateway (Optional)</h2>
<p>Routes external requests to the appropriate downstream service.</p>
<pre><code>/ApiGateway
    ApiGateway.csproj
    Program.cs
    appsettings.json
    ocelot.json                              # Ocelot route configuration
</code></pre>
<hr>
<h2>Key Design Decisions</h2>

Concern | Decision
-- | --
Service isolation | Each service has its own .sln-level projects and its own DbContext / database
SharedKernel | Passive library — shared types, middleware, logging abstractions. No HTTP, no business logic, no runtime of its own
OrchestratorService | Active microservice — owns saga state in its own DB, calls downstream services over HTTP, implements compensation on failure
Product + Inventory merge | Merged into ProductCatalogService — stock level is a property of a product, not a separate bounded context
Layer naming | .Domain / .Application / .Infrastructure are kept — these are the .NET clean architecture standard names, not renamed to generic terms
Validation | Lives in Application layer using FluentValidation — closest to where input enters business logic
Middleware | ExceptionHandlingMiddleware and RequestLoggingMiddleware live in SharedKernel and are registered in each service's Program.cs
Logging | ILoggerService / LoggerService in SharedKernel — shared abstraction, each service injects its own instance
Communication | Services communicate via HTTP (typed clients in Infrastructure) or a message broker — never via a shared database
Migrations | Each Infrastructure project owns its own EF Core migrations, scoped to its own DbContext

</body></html><!--EndFragment-->
</body>
</html>
