# Low Level Design (LLD)

## 1. Architecture Style

The application follows a **Modular Monolith Architecture**.

Each business module owns its own:

- Controller
- Service
- Repository
- Entity
- DTO
- Mapper
- Validation
- Business Logic

Each module communicates through the Service Layer.

---

# 2. Backend Layered Architecture

```
                Client (React)
                      │
                      ▼
              REST Controller
                      │
                      ▼
              Service Interface
                      │
                      ▼
           Service Implementation
                      │
       ┌──────────────┴──────────────┐
       ▼                             ▼
 Repository                    Other Services
       │
       ▼
Database (MySQL)
```

---

# 3. Request Flow

```
User Clicks Button

↓

React Component

↓

Redux Action

↓

Axios API Call

↓

Spring Boot Controller

↓

Service

↓

Repository

↓

Database

↓

Repository

↓

Service

↓

Controller

↓

JSON Response

↓

Redux Store

↓

React UI Updated
```

---

# 4. Package Structure

```
com.ims

├── config
├── common
├── security
│
├── product
│      ├── controller
│      ├── service
│      ├── repository
│      ├── entity
│      ├── dto
│      ├── mapper
│      └── validator
│
├── category
├── inventory
├── supplier
├── purchase
├── customer
├── order
├── report
└── notification
```

---

# 5. Product Module Design

```
ProductController

        │

        ▼

ProductService

        │

        ▼

ProductServiceImpl

        │

        ▼

ProductRepository

        │

        ▼

MySQL Database
```

---

# 6. Product Class Diagram

```
+----------------------+
| ProductController    |
+----------------------+
| createProduct()      |
| getProducts()        |
| getProductById()     |
| updateProduct()      |
| deleteProduct()      |
+----------+-----------+
           |
           ▼
+----------------------+
| ProductService       |
+----------------------+
| createProduct()      |
| getProducts()        |
| updateProduct()      |
| deleteProduct()      |
+----------+-----------+
           |
           ▼
+----------------------+
| ProductRepository    |
+----------------------+
| save()               |
| findById()           |
| findAll()            |
| delete()             |
+----------+-----------+
           |
           ▼
+----------------------+
| Product Entity       |
+----------------------+
| id                   |
| name                 |
| sku                  |
| description          |
| price                |
| quantity             |
| categoryId           |
| createdAt            |
| updatedAt            |
+----------------------+
```

---

# 7. Frontend Architecture

```
Page

↓

Container Component

↓

Redux Toolkit

↓

API Layer

↓

Spring Boot API
```

---

# 8. React Module Structure

```
Product Module

│

├── pages

├── components

├── api

├── redux

├── hooks

└── validation
```

---

# 9. Redux Flow

```
User Action

↓

Dispatch Action

↓

Async Thunk

↓

API Call

↓

Backend Response

↓

Reducer

↓

Redux Store

↓

UI Re-render
```

---

# 10. Database Layer

```
Entity

↓

JPA Repository

↓

Hibernate

↓

MySQL
```

---

# 11. Exception Handling Flow

```
Controller

↓

Service

↓

Exception Thrown

↓

Global Exception Handler

↓

Standard API Response
```

---

# 12. API Response Structure

Success

```json
{
    "success": true,
    "message": "Product created successfully",
    "data": {}
}
```

Error

```json
{
    "success": false,
    "message": "Product not found",
    "errors": []
}
```

---

# 13. Authentication Flow (Future)

```
Login

↓

JWT Generated

↓

JWT Stored

↓

Every Request

↓

JWT Filter

↓

Controller
```

---

# 14. Inventory Flow

```
Purchase

↓

Increase Inventory

↓

Inventory Updated

↓

Product Stock Updated
```

---

# 15. Order Flow

```
Customer Places Order

↓

Validate Stock

↓

Create Order

↓

Reduce Inventory

↓

Generate Invoice

↓

Return Success
```

---

# 16. Logging Flow

```
Client Request

↓

Controller

↓

Service

↓

Repository

↓

Database

↓

Logger Records Request
```

---

# 17. Future Architecture

Version 0.1

```
React

↓

Spring Boot

↓

MySQL
```

Version 2.5

```
React

↓

API Gateway

↓

Product Service

Inventory Service

Order Service

Authentication Service

↓

Kafka

↓

Redis

↓

MySQL
```

---

# 18. Design Principles

- Layered Architecture
- Feature-Based Modules
- Separation of Concerns
- Dependency Injection
- SOLID Principles
- Clean Code
- DTO Pattern
- Repository Pattern
- Service Layer Pattern
- RESTful APIs
- Reusable Components

---

# 19. Technology Stack

Frontend

- React
- Redux Toolkit
- Axios
- React Router

Backend

- Spring Boot
- Spring Data JPA
- Spring Security
- Hibernate

Database

- MySQL

Tools

- Git
- GitHub
- Bruno / Postman
- Docker
- GitHub Actions

Future

- Redis
- Kafka
- Microservices
- AWS