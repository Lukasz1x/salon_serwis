# 🚗 Dealership & Service — Management System

> A modular, role-based full-stack application for managing sales and service operations at a car dealership and authorized service center. Built for dealership staff, mechanics, clients, and administrators.

[![Java](https://img.shields.io/badge/Java-21-ed8b00?logo=openjdk&logoColor=white)](https://openjdk.org/) [![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?logo=spring-boot&logoColor=white)](https://spring.io/projects/spring-boot) [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?logo=postgresql&logoColor=white)](https://www.postgresql.org/) [![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://reactjs.org/) [![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/) [![MUI](https://img.shields.io/badge/Material_UI-9-007FFF?logo=mui&logoColor=white)](https://mui.com/) [![Vite](https://img.shields.io/badge/Vite-Latest-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)

---

## 👋 About the project

**Dealership & Service** is a complete business-management platform that unifies a car dealership's sales floor with its authorized service workshop in a single system. Instead of juggling separate spreadsheets and paper logs, staff can manage the entire vehicle lifecycle — from lot to sale to repair bay — through one secure web application.

The system enforces strict role-based access so that clients, sales representatives, mechanics, and administrators each see only the screens and actions relevant to them, while admins retain full oversight and reporting.

---

## ✨ Key features

### 👥 Clients
- Browse available vehicles and view salon locations on an interactive map (Leaflet)
- Schedule viewings, test drives, purchases, and consultations
- Book service appointments (inspection, repair, tire change, oil/filter service)
- Register a new account and manage personal vehicles

### 🤝 Sales representatives
- Manage the vehicle fleet (add, edit, track VIN, specs, equipment, pricing, status)
- Create and track salon appointments and sales orders
- Generate invoices linked to completed sales

### 🔧 Mechanics
- View scheduled service appointments assigned to their location
- Create repair orders with structured work descriptions
- Track repair progress from scheduled → in progress → ready for pickup

### 🛡️ Administrators
- Manage users and assign roles (ADMIN, SALES_REP, MECHANIC, CLIENT)
- Manage dealership/service locations with GPS coordinates
- View sales and service reports with charts (Recharts)
- Full system oversight across all modules

### 🧩 Core capabilities
- **JWT authentication** with role-based authorization (Spring Security)
- **PostgreSQL schema** with custom ENUM types and JSONB columns for flexible equipment specs and repair notes
- **PDF invoice generation** (Thymeleaf + OpenHTMLToPDF)
- **Interactive maps** for salon/service locations (Leaflet + react-leaflet)
- **Optimistic data fetching & caching** with TanStack Query
- **Reactive forms** with React Hook Form and validation
- **Responsive UI** built with Material-UI (MUI) and Font Awesome icons

---

## 🛠 Tech stack

| Layer | Technology |
|-------|------------|
| **Backend** | Java 21, Spring Boot 3.5, Spring Security, Spring Data JPA, Spring Validation |
| **Authentication** | JWT (jjwt 0.12.6) |
| **Database** | PostgreSQL (hosted on Neon), Flyway-style schema (`schema.sql`) |
| **PDF / reporting** | Thymeleaf, OpenHTMLToPDF |
| **Frontend** | React 18, TypeScript, Vite |
| **UI library** | Material-UI (MUI) v9, Font Awesome |
| **State / data** | TanStack Query v5, Axios, React Hook Form, React Router DOM v7 |
| **Visuals** | Recharts (charts), Leaflet + react-leaflet (maps), dayjs (dates) |
| **Build & tooling** | Maven, npm, ESLint, TypeScript strict mode |

---

## 🗄️ Database at a glance

Designed for both sales and service workflows, with data integrity enforced through PostgreSQL `ENUM` types and flexible `JSONB` columns.

**Core tables:** `users` • `locations` • `vehicles` • `salon_appointments` • `sales_orders` / `sales_order_items` • `service_appointments` • `repair_orders` • `invoices`

**Custom types:** `user_role` (CLIENT / ADMIN / SALES_REP / MECHANIC), `location_type` (SALON / SERVICE / HYBRID), `vehicle_status` (8 states), `salon_appointment_type/status`, `service_type/status`.

See [`database/schema.sql`](database/schema.sql) for the full DDL and seed-data instructions.

---

## 🚀 Getting started locally

### Prerequisites

- **JDK 21** + **Maven** (or IntelliJ IDEA with integrated build)
- **Node.js** + **npm**
- A **PostgreSQL** database (e.g. [Neon](https://neon.com) or local)

### 1. Clone the repository

```bash
git clone https://github.com/PawelBorowiecki/Dealership-Service.git
cd Dealership-Service
```

### 2. Configure environment variables

Set these before running the backend (recommended via your IDE run configuration so secrets stay out of source control):

| Variable | Example | Description |
|----------|---------|-------------|
| `DB_CONNECT_URL` | `jdbc:postgresql://<host>:<port>/<dbname>` | PostgreSQL connection URL |
| `DB_USER` | `dealership_user` | Database username |
| `DB_PASSWORD` | `your_password` | Database password |
| `JWT_SECRET` | `a-long-random-secret-string` | Secret for signing JWT tokens |

### 3. Set up the database

```bash
# 1. Run the schema against your PostgreSQL instance
psql -U <user> -d <dbname> -f database/schema.sql

# 2. (Recommended) Insert at least one ADMIN account and one SALON + one SERVICE location
# See database/README.md for sample INSERT statements
```

### 4. Run the backend

```bash
cd backend

# Using Maven directly
mvn spring-boot:run

# Or via the wrapper (Linux/Mac)
./mvnw spring-boot:run

# Or via the wrapper (Windows PowerShell)
.\mvnw spring-boot:run
```

The API starts on **`http://localhost:8080`**.

### 5. Run the frontend

```bash
cd frontend

# Install dependencies
npm install

# Type-check
npx tsc --noEmit

# Start dev server (runs on localhost:3000)
npm run dev
```

Open **`http://localhost:3000`**. Registration is open for `CLIENT` accounts; an admin can promote users to `SALES_REP` or `MECHANIC` roles after sign-up.

---

## 📡 API overview

| Module | Endpoints (prefix: `/api`) | Purpose |
|--------|---------------------------|---------|
| Auth | `/auth/**` | Login, registration, JWT issuance |
| Users | `/users/**` | CRUD + role management (admin) |
| Locations | `/locations/**` | Salon/service locations with GPS |
| Vehicles | `/vehicles/**` | Fleet management & status tracking |
| Salon appointments | `/salon-appointments/**` | Viewings, test drives, purchases |
| Sales orders | `/sales-orders/**` | Sales & line items |
| Service appointments | `/service-appointments/**` | Repairs & maintenance bookings |
| Repair orders | `/repair-orders/**` | Mechanic work orders |
| Invoices | `/invoices/**` | PDF invoicing for sales & repairs |
| Reports | `/reports/**` | Sales & service analytics |

---

## 📁 Project structure

```
Dealership-Service/
├── backend/                  # Spring Boot Java 21 application
│   └── src/main/java/com/pz/salon_serwis/
│       ├── controller/       # REST controllers (11 modules)
│       ├── service/          # Business logic
│       ├── repository/       # Spring Data JPA repositories
│       ├── entity/           # JPA entities
│       ├── security/         # JWT auth & role-based access
│       └── dto/              # Request/response objects
├── frontend/                 # React 18 + TypeScript + Vite
│   └── src/
│       ├── pages/            # Role-based pages (admin, salesrep, mechanic, client, auth)
│       ├── components/       # Reusable MUI components (forms, maps, galleries)
│       ├── context/          # Auth context
│       └── router/           # AppRouter with protected routes
├── database/                 # PostgreSQL schema + seed instructions
│   └── schema.sql            # Full DDL with ENUMs & JSONB
└── README.md
```

---

## Future Improvements

- Email notifications for appointment confirmations and repair completion
- Vehicle service-history timeline per client
