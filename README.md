# 📦 StockTrack – Inventory & Order Management API

**StockTrack** is a backend-focused Inventory and Order Management REST API built using **Node.js, Express 4, PostgreSQL, and Prisma ORM**.

The project demonstrates how a real-world inventory management system can be developed to manage products, suppliers, categories, and orders while keeping track of stock movements and low-inventory situations.

It also implements **JWT-based authentication, role-based authorization, and integration with ExpressGuard middleware** to provide a structured and secure API architecture.

> **Note:** StockTrack is a backend-only project. It does not include a frontend interface.

---

## ✨ Key Features

- 📦 **Product Management** – Manage inventory products and their details.
- 🏷️ **Category Management** – Organize products into different categories.
- 🏢 **Supplier Management** – Maintain supplier-related information.
- 🛒 **Order Management** – Handle order processing and management.
- 📊 **Stock Tracking** – Track inventory levels and stock movements.
- ⚠️ **Low Inventory Monitoring** – Identify products with low stock levels.
- 📈 **Reports** – View inventory and management reports.
- 🔐 **JWT Authentication** – Secure authentication using JSON Web Tokens.
- 👥 **Role-Based Authorization** – Separate permissions for Admin and Staff roles.
- 🛡️ **ExpressGuard Integration** – Integration with the sibling ExpressGuard middleware package.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime environment |
| Express 4 | REST API development |
| JavaScript (CommonJS) | Backend programming |
| PostgreSQL | Relational database |
| Prisma ORM | Database modeling and queries |
| JWT | Authentication |
| ExpressGuard | Middleware integration |
| npm | Dependency management |
| Git & GitHub | Version control |

---

## 🏗️ Project Architecture

StockTrack follows a backend API architecture where incoming client requests are processed through authentication and authorization before interacting with the application's business logic and database.

### High-Level Architecture

```mermaid
flowchart TD
    A([Client / API Request]) --> B[Express Server]

    B --> C[Express Middleware]
    C --> D{Authentication}

    D -->|Invalid Token| E[Unauthorized Response]
    D -->|Valid Token| F[JWT Verification]

    F --> G{Role Authorization}

    G -->|Insufficient Permission| H[Forbidden Response]
    G -->|Authorized| I[API Routes]

    I --> J[Business Logic]
    J --> K[Prisma ORM]
    K --> L[(PostgreSQL Database)]

    L --> M[Process Database Response]
    M --> N[JSON API Response]

    E --> O([Client Receives Response])
    H --> O
    N --> O

    style A fill:#d1fae5,stroke:#059669,color:#065f46
    style L fill:#dbeafe,stroke:#2563eb,color:#1e40af
    style O fill:#d1fae5,stroke:#059669,color:#065f46
```

---

## 🔄 Inventory Management Workflow

The following flowchart illustrates the major inventory and order management operations supported by StockTrack.

```mermaid
flowchart TD
    A([Start]) --> B[Admin / Staff Accesses API]

    B --> C[Authentication & Authorization]

    C --> D{Authorized User?}

    D -->|No| E[Return Access Error]
    D -->|Yes| F[Access Inventory System]

    F --> G{Select Operation}

    G --> H[Manage Products]
    G --> I[Manage Categories]
    G --> J[Manage Suppliers]
    G --> K[Process Orders]
    G --> L[View Reports]

    H --> M[Update Inventory Data]
    K --> N[Process Stock Changes]

    M --> O[Prisma ORM]
    N --> O
    I --> O
    J --> O

    O --> P[(PostgreSQL Database)]

    P --> Q[Track Stock Movements]
    Q --> R{Stock Below Threshold?}

    R -->|Yes| S[Identify Low Inventory]
    R -->|No| T[Maintain Inventory Records]

    S --> U[Inventory Reporting]
    T --> U
    L --> U

    U --> V([Return API Response])

    style A fill:#d1fae5,stroke:#059669,color:#065f46
    style P fill:#dbeafe,stroke:#2563eb,color:#1e40af
    style V fill:#d1fae5,stroke:#059669,color:#065f46
```

---

## 📂 Project Structure

The repository is organized around the application source code, Prisma database resources, and project configuration.

```text
StockTrack/
│
├── prisma/
│   └── Database schema and Prisma resources
│
├── src/
│   └── Backend application source code
│
├── .env.example
│   └── Example environment configuration
│
├── .gitignore
│
├── package.json
│   └── Dependencies and project scripts
│
├── package-lock.json
│
└── README.md
```

---

## ⚙️ Requirements

Make sure you have the following installed before running the project:

- **Node.js 22 or newer**
- **PostgreSQL 14 or newer**
- npm (Node Package Manager)
- Git

---

## 🚀 Getting Started

Follow these steps to set up StockTrack locally.

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd StockTrack
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory using `.env.example` as a reference.

```bash
cp .env.example .env
```

Update the environment variables with your local PostgreSQL database credentials and the other configuration values required by the application.

### 5. Configure PostgreSQL

Make sure your PostgreSQL server is running and your database is created.

Configure the database connection using the environment variable expected by your Prisma configuration.

### 6. Generate Prisma Client

```bash
npx prisma generate
```

### 7. Run Database Migrations

If the project includes Prisma migrations, apply them using:

```bash
npx prisma migrate dev
```

### 8. Start the Application

Check the available scripts in `package.json` and run the appropriate development or start command.

For example, if your project defines a `dev` script:

```bash
npm run dev
```

---

## 🔐 Authentication & Authorization

StockTrack uses JWT-based authentication to protect API resources.

### Authentication

- Users authenticate using the application's authentication flow.
- JWT tokens are used to identify authenticated users.
- Protected routes require valid authentication.

### Role-Based Authorization

The application includes two primary user roles:

| Role | Access |
|---|---|
| Admin | Administrative operations and management |
| Staff | Authorized staff-level operations |

Authorization ensures that users can access only the operations permitted by their assigned roles.

---

## 🗄️ Database Management

StockTrack uses **PostgreSQL** as its relational database and **Prisma ORM** for database interactions.

The system covers inventory-related data such as:

- Products
- Categories
- Suppliers
- Orders
- Stock movements

Prisma provides a structured way to interact with the database while maintaining the application's data models.

---

## 🛡️ ExpressGuard Integration

One of the interesting aspects of StockTrack is its integration with the sibling **ExpressGuard middleware package**.

This demonstrates how reusable middleware can be integrated into an Express application to support backend request handling and security workflows.

---

## ⚠️ Project Scope

StockTrack is a backend REST API project.

- No frontend interface is included.
- API interactions can be performed using an API client such as Postman.
- PostgreSQL must be configured locally or through an accessible database service.
- Authentication and authorization depend on the application's configured environment.

---

## 🎯 Learning Outcomes

Working on StockTrack provides practical experience with:

- Building REST APIs using Express.js.
- Understanding backend application architecture.
- Working with PostgreSQL databases.
- Using Prisma ORM for database operations.
- Implementing JWT authentication.
- Understanding role-based authorization.
- Managing inventory and order-related data.
- Integrating reusable Express middleware.
- Configuring environment variables.
- Structuring a backend JavaScript application.

---

## 🔮 Future Improvements

Some potential improvements for future versions include:

- Interactive frontend dashboard.
- Advanced inventory analytics.
- Automated low-stock notifications.
- Detailed sales and inventory reports.
- API documentation using Swagger / OpenAPI.
- Automated testing and validation.
- Docker-based deployment.
- Improved audit logs and activity tracking.

---

## 👨‍💻 Author

**Ayush Rajput**

Backend Development | JavaScript | Node.js

---

## ⭐ Acknowledgement

StockTrack is a practical backend development project focused on understanding how inventory and order management systems work behind the scenes.

It represents an opportunity to explore REST API development, database management, authentication, authorization, and reusable middleware integration.

**Thanks for checking out StockTrack!** 🚀
