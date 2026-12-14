# Junior – Le Terrible | Web Application
'Junior - Le Terrible' e-commerce website + Administration

![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-MVC-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-.NET-239120?logo=sharp&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-MVC-blue)
![Backend](https://img.shields.io/badge/Backend-REST_API-green)
![Database](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Payment](https://img.shields.io/badge/Payment-Stripe-635BFF?logo=stripe&logoColor=white)
![Status](https://img.shields.io/badge/Status-In_Development-orange)

## 📖 Overview

**Junior – Le Terrible** is an e-commerce platform dedicated to selling manga volumes and merchandise.

This repository contains the web application developed using **ASP.NET Core MVC**.

The application provides two distinct interfaces:

- **Customer Area:** allows customers to browse products, manage their shopping carts, place orders, and track deliveries.
- **Administration Area:** allows authorized administrators to manage the product catalogue, inventory, customers, orders, payments, and deliveries.

The web application communicates with a centralized **ASP.NET Core REST API**, which handles business logic, authentication, authorization, and database operations.

The platform also includes a native Android application developed with Kotlin and Jetpack Compose.

---

## 🏗️ System Architecture

The system follows a client-server architecture.

### Components

| Component | Technology | Responsibility |
|-----------|------------|----------------|
| Web Application | ASP.NET Core MVC | Customer and administration interfaces |
| Android Application | Kotlin, Jetpack Compose | Mobile customer interface |
| Backend API | ASP.NET Core Web API | Business logic and data access |
| Database | PostgreSQL | Persistent data storage |
| Payment Provider | Stripe | Secure payment processing |

### Architecture Diagram

```text
              Junior – Le Terrible
                      |
          +-----------+-----------+
          |                       |
          v                       v
   Web Application         Android Application
   ASP.NET Core MVC        Kotlin / Compose
          |                       |
          |                       |
          +-----------+-----------+
                      |
                      v
              ASP.NET Core
                 REST API
                      |
             +--------+--------+
             |                 |
             v                 v
         PostgreSQL          Stripe
          Database         Payment API
```

### Architectural Principles

- The web application does not access PostgreSQL directly.
- All business operations are handled by the REST API.
- The web and Android applications share the same backend.
- Authentication and authorization are enforced by the backend.
- Administrative operations require appropriate permissions.
- Stripe payment operations are handled securely by the backend.

---

## 🛍️ Customer Area

The customer area provides the public e-commerce interface.

### Product Catalogue

- Browse manga series.
- Browse manga volumes.
- Browse merchandise.
- View product details.
- Search for products.
- Filter products by category and genre.
- View product prices and availability.

### Customer Accounts

- Register an account.
- Log in and log out.
- Manage personal information.
- Manage delivery addresses.
- View order history.

### Shopping Cart

- Add products to the cart.
- Remove products from the cart.
- Update product quantities.
- View the cart subtotal.
- Proceed to checkout.

### Orders and Payments

- Place orders.
- Review order details.
- Pay securely using Stripe.
- View payment status.
- Track order status.
- Consult delivery information.

---

## 🛠️ Administration Area

The administration interface is integrated directly into the web application.

It is accessible only to authorized administrators.

### Administration Dashboard

The dashboard is intended to provide an overview of:

- Total orders.
- Total sales.
- Registered customers.
- Available products.
- Low-stock products.
- Recent orders.

### Manga Management

Administrators can manage:

- Manga series.
- Manga authors.
- Manga genres.
- Manga editions.
- Manga volumes.
- Publishers.

### Merchandise Management

Administrators can:

- Create merchandise products.
- Update product information.
- Manage product prices.
- Manage available quantities.
- Remove products when permitted by business rules.

### Inventory Management

- View available stock.
- Update stock quantities.
- Identify low-stock products.
- Monitor product availability.

### Order Management

- View customer orders.
- Consult order details.
- Monitor order statuses.
- Manage order processing.

### Payment Management

- View payment records.
- Consult Stripe payment statuses.
- Access payment transaction references.

Payment status changes are controlled by the backend and verified Stripe events.

### Delivery Management

- View delivery information.
- Manage shipping details.
- Update delivery statuses.
- Record shipping dates.
- Monitor order deliveries.

---

## 🔐 Authentication and Authorization

The application distinguishes between customer and administrator access.

### User Roles

| Role | Permissions |
|------|-------------|
| Guest | Browse the public catalogue |
| Customer | Manage account, cart, and orders |
| Admin | Access administration features |

### Administration Security

The administration area uses ASP.NET Core MVC Areas.

Example:

```csharp
[Area("Admin")]
[Authorize(Roles = "Admin")]
public class DashboardController : Controller
{
    public IActionResult Index()
    {
        return View();
    }
}
```

The backend API independently enforces authorization for protected operations.

### Security Principles

- HTTPS communication.
- Role-based authorization.
- Secure authentication.
- Server-side input validation.
- Protection against CSRF attacks.
- Secure session and cookie configuration.
- No sensitive credentials stored in source code.
- No direct database access from client applications.

---

## 💻 Technology Stack

### Frontend

- ASP.NET Core MVC
- Razor Views
- HTML5
- CSS3
- JavaScript
- Bootstrap 5

### Backend Integration

- ASP.NET Core REST API
- HTTP Client
- JSON
- C#

### Database

- PostgreSQL

Database access is handled exclusively by the backend API.

### Payments

- Stripe

The backend manages payment operations and processes verified Stripe webhook events.

---

## 📁 Project Structure

The following structure represents the intended organization of the ASP.NET Core MVC application.

```text
jlt-client-web/
│
├── Areas/
│   └── Admin/
│       ├── Controllers/
│       │   ├── DashboardController.cs
│       │   ├── MangaController.cs
│       │   ├── ProductController.cs
│       │   ├── OrderController.cs
│       │   ├── CustomerController.cs
│       │   └── DeliveryController.cs
│       │
│       └── Views/
│           ├── Dashboard/
│           ├── Manga/
│           ├── Product/
│           ├── Order/
│           ├── Customer/
│           └── Delivery/
│
├── Controllers/
│   ├── HomeController.cs
│   ├── CatalogController.cs
│   ├── ProductController.cs
│   ├── CartController.cs
│   ├── OrderController.cs
│   └── AccountController.cs
│
├── Models/
│
├── ViewModels/
│
├── Services/
│   ├── Interfaces/
│   └── Implementations/
│
├── Views/
│   ├── Home/
│   ├── Catalog/
│   ├── Product/
│   ├── Cart/
│   ├── Order/
│   ├── Account/
│   └── Shared/
│
├── wwwroot/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── lib/
│
├── Properties/
│
├── Program.cs
├── appsettings.json
├── appsettings.Development.json
├── .gitignore
└── README.md
```

### Directory Responsibilities

| Directory | Responsibility |
|-----------|----------------|
| Areas/Admin | Administration interface |
| Controllers | Customer-facing MVC controllers |
| Models | Application data models |
| ViewModels | Models used by Razor Views |
| Services | Communication with the REST API |
| Views | Razor templates |
| wwwroot | Static assets |

---

## 🔌 REST API Integration

The web application communicates with the backend through HTTP requests.

Example API endpoints:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/manga | Retrieve manga catalogue |
| GET | /api/products | Retrieve products |
| GET | /api/products/{id} | Retrieve product details |
| POST | /api/orders | Create an order |
| GET | /api/orders/{id} | Retrieve order details |
| GET | /api/admin/orders | Retrieve orders for administration |
| PUT | /api/admin/products/{id} | Update product information |

These endpoints represent the planned API contract and may evolve during implementation.

### API Configuration

Example configuration:

```json
{
  "ApiSettings": {
    "BaseUrl": "https://localhost:7001/"
  }
}
```

The API base URL must match the actual backend configuration.

Sensitive configuration values must not be committed to the repository.

---

## 💳 Stripe Payment Integration

Stripe is the payment provider used by the platform.

### Payment Workflow

1. The customer reviews the cart and submits an order.
2. The web application requests checkout through the backend API.
3. The backend validates prices, availability, and the order amount.
4. The backend creates or reuses the appropriate Stripe PaymentIntent.
5. The customer completes the payment using Stripe's supported payment interface.
6. The backend verifies Stripe webhook signatures and processes payment events idempotently.
7. The payment and order statuses are updated according to verified events.
8. The customer can consult the resulting order status.

**Important:** The browser does not store Stripe secret keys and does not independently mark payments as successful. Duplicate webhook deliveries must not duplicate stock deductions or order processing.

---

## 🚀 Getting Started

### Prerequisites

- .NET SDK compatible with the project's target framework.
- An IDE such as Visual Studio, Visual Studio Code, or JetBrains Rider.
- A running instance of the `jlt-ecommerce-api` backend.
- PostgreSQL configured for the backend API.
- Stripe test configuration managed by the backend.

### Clone the Repository

```bash
git clone https://github.com/Millet-Lab/jlt-client-web.git
cd jlt-client-web
```

> The clone URL assumes the repository is hosted under `Millet-Lab`. Adjust it if the actual GitHub location differs.

### Restore Dependencies

```bash
dotnet restore
```

### Configure the API Address

Set `ApiSettings:BaseUrl` in `appsettings.Development.json` or via environment-specific configuration.

### Run the Application

```bash
dotnet run
```

Open the local URL displayed by ASP.NET Core in the terminal.

---

## 🧪 Testing

Planned tests include:

- Customer catalogue navigation and filtering.
- Cart quantity and subtotal display.
- Login and access control.
- Administrator-only route protection.
- API integration and error handling.
- Order submission and payment status display.
- Validation of forms and anti-forgery protections.

Backend payment, stock, and authorization rules must also be tested independently in the API repository.

---

## 📌 Development Status

**Status: In Development**

The features and directory structure described in this README represent the intended scope of the project. They should not be interpreted as confirmation that every feature has already been implemented.

### Planned Milestones

- [ ] Initialize ASP.NET Core MVC project.
- [ ] Configure REST API communication.
- [ ] Implement customer catalogue and product details.
- [ ] Implement authentication and account management.
- [ ] Implement cart and checkout interfaces.
- [ ] Integrate Stripe payment flow through the backend.
- [ ] Implement administration Area and authorization.
- [ ] Implement catalogue, stock, order, and delivery administration.
- [ ] Add automated tests and deployment configuration.

---

## 🔗 Related Repositories

- **Backend API:** `jlt-ecommerce-api`
- **Web Application:** `jlt-client-web` (this repository)
- **Android Application:** `jlt-client-android`

All clients rely on the same backend API and shared business rules.

---

## 📄 License

No license has been specified yet. Add a `LICENSE` file if you decide to publish the project under an open-source license.

