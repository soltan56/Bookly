# BookShoppingCart MVC - Project Index

## Project Overview
**Project Type:** ASP.NET Core MVC E-Commerce Application  
**Framework:** .NET 10.0  
**Database:** SQL Server 2025  
**ORM:** Entity Framework Core  
**Authentication:** ASP.NET Core Identity  
**Frontend:** Bootstrap 5

---

## 📁 PROJECT STRUCTURE

### Root Level Files
| File | Purpose |
|------|---------|
| `BookShoppingCartMvc.sln` | Visual Studio Solution file |
| `compose.yaml` | Docker Compose configuration for running the app with SQL Server in containers |
| `Dockerfile` | Docker configuration for containerizing the application |
| `queries.sql` | SQL queries (likely for database setup/testing) |
| `README.md` | Project documentation and setup instructions |

---

## 🗂️ MAIN APPLICATION FOLDER: BookShoppingCartMvcUI

### 1. **Program.cs** - Application Startup
- Configures dependency injection for repositories
- Sets up Entity Framework DbContext with SQL Server
- Configures ASP.NET Identity for authentication
- Registers services: HomeRepository, CartRepository, UserOrderRepository, StockRepository, GenreRepository, FileService, BookRepository, ReportRepository
- Seeds default admin data on first run

### 2. **Configuration Files**
| File | Purpose |
|------|---------|
| `appsettings.json` | Production configuration, connection strings |
| `appsettings.Development.json` | Development-specific settings |
| `GlobalUsings.cs` | Global using statements for all project files |
| `BookShoppingCartMvcUI.csproj` | Project file with NuGet dependencies |

---

## 🎛️ CONSTANTS FOLDER
| File | Purpose |
|------|---------|
| `PaymentMethods.cs` | Constants for payment method types |
| `Roles.cs` | Defines application roles (Admin, User, etc.) |

---

## 🎮 CONTROLLERS FOLDER (8 Controllers)
Handles HTTP requests and orchestrates business logic:

| Controller | Purpose |
|-----------|---------|
| `HomeController.cs` | Homepage, landing page, product browsing |
| `BookController.cs` | Book CRUD operations (Create, Read, Update, Delete) |
| `CartController.cs` | Shopping cart operations (add, remove, update items) |
| `GenreController.cs` | Genre/Category management |
| `StockController.cs` | Book stock/inventory management |
| `UserOrderController.cs` | User order history and order management |
| `AdminOperationsController.cs` | Admin-specific operations |
| `ReportsController.cs` | Generate sales reports and analytics |

---

## 📊 DATA LAYER FOLDER

### ApplicationDbContext.cs
- Main Entity Framework DbContext
- Defines database tables and relationships
- Configures entity mappings

### DbSeeder.cs
- Seeds default data on application startup
- Creates default admin user (admin@gmail.com / Admin@123)
- Initializes default genres and books

---

## 📦 MODELS FOLDER (Core Domain Models)

### Core Entity Models
| Model | Purpose | Key Properties |
|-------|---------|-----------------|
| `Book.cs` | Represents a book product | Id, BookName, AuthorName, Price, Image, GenreId, Stock |
| `Genre.cs` | Book categories | Id, GenreName, Books (navigation) |
| `Stock.cs` | Inventory tracking | Book quantity available |
| `ShoppingCart.cs` | User's shopping session | CartDetails (line items) |
| `CartDetail.cs` | Individual items in cart | BookId, Quantity, Price |
| `Order.cs` | Customer order | UserId, OrderStatusId, CreateDate, ShippingInfo |
| `OrderDetail.cs` | Items in an order | OrderId, BookId, Quantity, Price |
| `OrderStatus.cs` | Order state tracking | Status names (Pending, Completed, etc.) |
| `ErrorViewModel.cs` | Error page display model | RequestId, ShowRequestId |

### DTOs (Data Transfer Objects) - Folder
Used for data transformation between layers:

| DTO | Purpose |
|-----|---------|
| `BookDTO.cs` | Book data transfer format |
| `BookDisplayModel.cs` | Book display on UI with computed properties |
| `GenreDTO.cs` | Genre data transfer |
| `StockDTO.cs` | Stock/Inventory data transfer |
| `StockDisplayModel.cs` | Stock display on UI |
| `CheckoutModel.cs` | Checkout form data |
| `OrderDetailModalDTO.cs` | Order details for modals |
| `TopNSoldBookModels.cs` | Top selling books report data |
| `UpdateOrderStatusModel.cs` | Update order status form data |

---

## 🏗️ REPOSITORY PATTERN (Data Access Layer)

### Repository Classes
| Interface | Implementation | Purpose |
|-----------|-----------------|---------|
| `IHomeRepository` | `HomeRepository.cs` | Homepage data (featured books, popular items) |
| `IBookRepository` | `BookRepository.cs` | Book CRUD operations & search |
| `ICartRepository` | `CartRepository.cs` | Shopping cart operations |
| `IGenreRepository` | `GenreRepository.cs` | Genre CRUD operations |
| `IStockRepository` | `StockRepository.cs` | Inventory management |
| `IUserOrderRepository` | `UserOrderRepository.cs` | User order history & operations |
| Custom | `ReportRepository.cs` | Report generation (no interface shown) |

**Pattern Benefits:**
- Abstracts database access logic
- Makes testing easier
- Centralizes data queries
- Follows Dependency Inversion Principle

---

## 🛠️ SHARED FOLDER

### FileService.cs
- Handles file operations
- Manages book cover image uploads
- File storage and retrieval

---

## 👁️ VIEWS FOLDER (Razor Templates)

### View Structure (by Controller)
| View Folder | Templates |
|------------|-----------|
| `Home/` | Homepage templates |
| `Book/` | Book list, details, CRUD forms |
| `Cart/` | Shopping cart display |
| `Genre/` | Genre management UI |
| `Stock/` | Inventory management UI |
| `UserOrder/` | Order history and details |
| `AdminOperations/` | Admin panel operations |
| `Reports/` | Sales reports display |
| `Shared/` | Layout, partial views, navigation |

### Important Shared Views
| File | Purpose |
|------|---------|
| `_ViewStart.cshtml` | Template for all views (sets layout) |
| `_ViewImports.cshtml` | Global using statements for views |

---

## 📱 IDENTITY AREA

### Areas/Identity/Pages/
- Custom Identity UI pages
- Login, Register, Password reset templates
- Profile management

---

## 🎨 STATIC RESOURCES - wwwroot Folder

| Folder | Contents |
|--------|----------|
| `css/` | Bootstrap and custom stylesheets |
| `images/` | Product images, logos, icons |

---

## 🔄 MIGRATIONS FOLDER (Database Versioning)

| Migration | Version | Purpose |
|-----------|---------|---------|
| `20240403102550_init` | Initial | First database schema |
| `20240403111538_mig2` | Update 2 | Schema refinements |
| `20240403113215_mig3` | Update 3 | Additional adjustments |
| `20240426055110_mig-stock-mgt` | Stock Management | Inventory features |
| `20250213151544_TopNSellingBooksStoredProcedure` | Reports | Stored procedure for top sellers |

Each migration has a `.cs` file (migration definition) and `.Designer.cs` file (snapshot)

---

## 📋 PROJECT CAPABILITIES

### User Features
- ✅ Browse and search books by genre
- ✅ View book details
- ✅ Add/remove books from shopping cart
- ✅ Checkout and place orders
- ✅ View order history
- ✅ User registration and login

### Admin Features
- ✅ Add/edit/delete books
- ✅ Manage book genres
- ✅ Manage stock/inventory
- ✅ Manage user orders and order status
- ✅ View sales reports
- ✅ View top-selling books analytics

### Authentication & Authorization
- ✅ ASP.NET Identity integration
- ✅ Role-based access (Admin, User)
- ✅ Email confirmation (configured but can be disabled)

---

## 🗄️ DATABASE ENTITIES & RELATIONSHIPS

```
Genre (1) ──→ (Many) Book
                        ↓
                    CartDetail ←── ShoppingCart
                        ↓
                    OrderDetail ←── Order ←── IdentityUser
                    
Book ──→ Stock (One-to-One inventory)
```

---

## 🔌 DEPENDENCY INJECTION (DI) Registration

Configured in `Program.cs`:
- `IHomeRepository` → `HomeRepository`
- `ICartRepository` → `CartRepository`
- `IUserOrderRepository` → `UserOrderRepository`
- `IStockRepository` → `StockRepository`
- `IGenreRepository` → `GenreRepository`
- `IFileService` → `FileService`
- `IBookRepository` → `BookRepository`
- `IReportRepository` → `ReportRepository`

All registered as **Transient** (new instance each time)

---

## 📌 KEY CONFIGURATION VALUES

**Default Admin Credentials:**
- Email: `admin@gmail.com`
- Password: `Admin@123`

**Connection String Location:** `appsettings.json` → `ConnectionStrings.DefaultConnection`

**Database:** SQL Server 2025 (or docker-based)

**Hosting:** Can run standalone or in Docker containers via `docker-compose up -d`

---

## 🚀 BUILD & DEPLOYMENT
- `bin/` folder: Compiled output (Debug for development)
- `obj/` folder: Intermediate compilation files
- `Properties/`: Launch settings and dependencies manifest

---

This index provides a complete roadmap of your Book Shopping Cart MVC application structure!
