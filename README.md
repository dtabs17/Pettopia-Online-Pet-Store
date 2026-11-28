# Pettopia Online Pet Store

Pettopia is a full-stack pet supplies store built with React, Spring Boot and MariaDB.

Customers can browse products, manage their cart and wishlist, place orders and use loyalty points. A separate admin interface supports product management, image uploads and discount codes.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | React, React Router, Axios, Bootstrap, Vite |
| Backend | Java 25, Spring Boot, Spring Security, Spring Data JPA, Maven |
| Database | MariaDB, accessed through JDBC/JPA |
| Authentication | JWT bearer tokens, BCrypt password hashing |
| Testing | JUnit 5, Mockito, Spring Boot Test |

## Features

**Customer**

- Register and log in; change passwords and use a local-only demo password-reset flow.
- Search products by keyword, category and price, then view images, reviews, stock and discounts.
- Add, update and remove cart items, and place orders with stock checks at checkout.
- View order history and save products to a wishlist.
- Earn loyalty points, redeem them at checkout and view reward transactions.

**Admin**

- Separate login with admin and manager roles.
- Create, update and manage products, including thumbnail and gallery images.
- Archive or restore products. Products associated with past orders are archived rather than deleted, preserving order history.
- Retrieve categories for product assignment and manage discount codes.

## Architecture

The React frontend communicates with the Spring Boot REST API through service modules. Spring Data JPA handles database access to MariaDB. The backend is organised by feature, while the frontend separates pages/components from API services:

```text
Pettopia-Online-Pet-Store/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/pettopia/com/
│   │   │   │   ├── admin/        cart/       category/    customer/
│   │   │   │   ├── discount/     order/      product/     review/
│   │   │   │   ├── reward/       security/   wishlist/    config/
│   │   │   │   └── AssignmentTwoStarterApplication.java
│   │   │   └── resources/
│   │   └── test/java/
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── admin/            # Admin login and product management
│   │   │   ├── Home.jsx          # Storefront
│   │   │   ├── ProductSearch.jsx # Product browsing
│   │   │   ├── Cart.jsx          # Shopping cart
│   │   │   ├── Orders.jsx        # Order history
│   │   │   └── ...               # Account, wishlist, rewards and other views
│   │   ├── services/             # API clients and feature-specific requests
│   │   ├── App.jsx               # Routes and application layout
│   │   └── main.jsx              # React entry point
│   ├── public/
│   └── package.json
└── .env.example
```

Backend feature packages contain their relevant controllers, services, repositories, entities and DTOs. JWT authentication lives under `security/`, and shared web configuration under `config/`. The React components cover customer and admin screens, with HTTP requests handled in `frontend/src/services/`.

Product images are saved on the backend's local filesystem and served through `/images/...` URLs. The project is configured for local development rather than production deployment.

## Run Locally

### Prerequisites

- **JDK 25** (the backend's configured Java target)
- **Node.js and npm**
- **MySQL or MariaDB** running locally

The backend includes the Maven Wrapper, so you don't need to install Maven separately.

### 1. Clone the repository

```bash
git clone https://github.com/dtabs17/Pettopia-Online-Pet-Store.git
cd Pettopia-Online-Pet-Store
```

### 2. Import the database

The included SQL dump contains the database schema and sample data:

```text
backend/src/main/resources/static/sql/pettopia.sql
```

Import it using phpMyAdmin or a compatible MySQL/MariaDB client. **The dump already contains `CREATE DATABASE pettopia` and `USE pettopia`**, so import it on a server where the `pettopia` database does not already exist. If you've already created the database, adjust the dump accordingly before importing.

### 3. Configure the backend

Copy `.env.example` to `.env` **in the repository root**, then enter your local database credentials and a JWT secret:

```dotenv
DB_URL=jdbc:mysql://localhost:3306/pettopia
DB_USERNAME=your_database_username
DB_PASSWORD=your_database_password
SERVER_PORT=8080
JWT_SECRET=replace_with_a_secure_random_secret
JWT_EXPIRATION_MS=3600000
DEMO_PASSWORD_RESET_ENABLED=false
```

The Spring Boot configuration imports this root `.env` file when the backend is launched from its `backend/` directory. The `.env` file is Git-ignored and must not be committed.

Uploaded images are stored under `${user.home}/pettopia-images` by default. To use a different location, set the Spring property `app.upload.dir` in your local configuration.

### 4. Start the backend

From the repository root, on **Windows PowerShell**:

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

On Linux or macOS, use `./mvnw spring-boot:run` from `backend/` instead.

The backend runs at `http://localhost:8080` with the example configuration.

### 5. Start the frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

**Local configuration note:** The frontend currently references `http://localhost:8080` in its API calls, and backend CORS permits `http://localhost:5173`. If you change either port, update those references and the CORS configuration accordingly.

## API Overview

Selected routes from the Spring Boot API:

| Area | Endpoints |
| --- | --- |
| Customer account | `POST /api/customers/register`, `/login`, `/change-password` |
| Demo password reset | `POST /api/customers/forgot-password`, `/reset-password` |
| Product catalogue | `GET /api/products/search`, `/api/products/{id}` |
| Cart | `GET /api/cart`, `POST /api/cart/add`, `PUT /api/cart/update`, `DELETE /api/cart/remove/{productId}`, `/api/cart/clear` |
| Orders | `POST /api/orders/finalize`, `GET /api/orders/my-orders` |
| Wishlist | `GET /api/wishlist`, `/api/wishlist/check`; `POST /api/wishlist/add`; `DELETE /api/wishlist/remove` |
| Rewards | `GET /api/customers/rewards`, `POST /api/customers/rewards/redeem` |
| Admin | `POST /api/admin/login`; product, category and discount-code management under `/api/admin/` |

The API uses stateless JWT authentication. Protected requests send an `Authorization: Bearer <token>` header. Admin routes require the appropriate admin or manager role. The frontend stores its JWT in `localStorage` and attaches it to requests through Axios.

## Implementation Notes

### Rewards and checkout

- Customers earn **1 point for each €50 spent**.
- Reward transactions record points earned and redeemed; the total is calculated from this history.
- Customers can redeem points at checkout, which reduces the saved order total.
- Checkout checks available stock and updates product quantities when an order is finalised.

### Product archiving

Archiving marks products as unavailable to customer flows. Archived products cannot be added to the cart, and archived items already in a cart are removed when the cart is retrieved. Products with historic order records are archived instead of hard-deleted.

### Demo password reset

Pettopia does not send password-reset emails. For **local testing with test accounts only**, set `DEMO_PASSWORD_RESET_ENABLED=true` in the root `.env` file and **restart the backend**.

When enabled, the forgot-password page displays a reset link containing an expiring, single-use token. The token is stored in the database and used to complete the reset. Both reset endpoints are disabled by default when the setting is `false`.

**This is not suitable for production:** the demo flow does not verify ownership of the email address. A real deployment would need a secure, private reset-token delivery mechanism.

### Authentication

Passwords are hashed with BCrypt. The backend also tracks failed login attempts and applies a temporary lockout after repeated failures. The password policy currently allows passwords of 10 to 64 characters.

## Tests

Run the backend test suite from `backend/`:

```powershell
.\mvnw.cmd clean test
```

On Linux or macOS, use `./mvnw clean test`. The suite covers Spring application startup, product service responses, demo password-reset controller behaviour and reward operations. The application-context test requires a locally available database with the configured connection details.

## Related Engineering Project

### [Pettopia Docker Optimisation](https://github.com/dtabs17/pettopia-docker-optimisation)

A separate project that investigated Docker image size and build performance using an earlier version of Pettopia's Spring Boot backend.

In the November 2026 experiment, Docker image disk usage decreased by **39.3%** (917 MB to 557 MB), and average no-cache build time was **31.5% lower** across five runs per configuration. These measurements relate to the earlier backend version and should not be assumed to apply to the current codebase.

## Author

David Adebanwo
