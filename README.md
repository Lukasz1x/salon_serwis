# 🚗 Dealership & Service — Management System

**A full-stack platform that runs a car dealership and its service workshop from one place — vehicle inventory, sales, appointments, repairs, invoices, and analytics.**

![Java](https://img.shields.io/badge/Java-21-ed8b00?logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?logo=spring-boot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white) ![MUI](https://img.shields.io/badge/Material_UI-9-007FFF?logo=mui&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white) ![Podman](https://img.shields.io/badge/Podman-ready-892CA0?logo=podman&logoColor=white) ![CI](https://github.com/PawelBorowiecki/Dealership-Service/actions/workflows/ci.yml/badge.svg) ![CD](https://github.com/PawelBorowiecki/Dealership-Service/actions/workflows/cd.yml/badge.svg)

---



## Why this project stands out

- **End-to-end ownership** — PostgreSQL schema, Spring Boot REST API, React SPA, containerization, and a GitHub Actions CI/CD pipeline.
- **Real business workflows, not CRUD demos** — vehicle lifecycle from lot → sale → repair bay, with appointments, sales orders, repair orders, PDF invoices, and analytics.
- **Four-role access control** — `CLIENT`, `SALES_REP`, `MECHANIC`, and `ADMIN` each get a dedicated experience, backed by stateless JWT authentication and Spring Security authorization.
- **Production-minded delivery** — multi-stage images, non-root backend container, nginx SPA + API reverse proxy, PostgreSQL health checks, and image publishing to GHCR.

---



## Architecture

```mermaid
flowchart LR
    User[Browser] -->|HTTPS| Frontend["nginx<br/>React SPA + /api proxy"]
    Frontend -->|/api/*| Backend["Spring Boot<br/>REST API + JWT"]
    Backend -->|JPA / SQL| DB[(PostgreSQL)]
    Backend -->|Thymeleaf + OpenHTMLToPDF| PDF[PDF invoices]
    DB -.->|ENUMs + JSONB| Schema[database/schema.sql]
```



The frontend is served by nginx, which also proxies `/api` to Spring Boot. This keeps browser requests same-origin, avoids CORS, and means only the frontend port needs to be public in production.

---



## ✨ Features by role



### 👥 Clients

- Browse available vehicles and view salon/service locations on an interactive Leaflet map
- Schedule viewings, test drives, purchases, and consultations
- Book service appointments (inspection, repair, tire change, oil/filter service)
- Register an account and manage personal vehicles



### 🤝 Sales representatives

- Manage the vehicle fleet — VIN, specifications, equipment, pricing, location, and status
- Create and track salon appointments and sales orders
- Generate invoices linked to completed sales



### 🔧 Mechanics

- View service appointments assigned to their location
- Create repair orders with structured work descriptions
- Track repair progress: scheduled → in progress → ready for pickup



### 🛡️ Administrators

- Manage users and assign roles
- Manage dealership/service locations with GPS coordinates
- View sales and service reports with charts
- Full oversight across all modules

---



## 🛠 Tech stack


| Layer               | Technology                                                                    |
| ------------------- | ----------------------------------------------------------------------------- |
| **Backend**         | Java 21, Spring Boot 3.5, Spring Security, Spring Data JPA, Spring Validation |
| **Authentication**  | JWT (jjwt 0.12.6), stateless sessions                                         |
| **Database**        | PostgreSQL 16, custom ENUM types, JSONB columns, SQL schema                   |
| **PDF / reporting** | Thymeleaf, OpenHTMLToPDF, Recharts                                            |
| **Frontend**        | React 18, TypeScript, Vite 8                                                  |
| **UI**              | Material-UI (MUI) v9, Font Awesome                                            |
| **Data fetching**   | TanStack Query v5, Axios, React Hook Form, React Router DOM v7                |
| **Maps / dates**    | Leaflet + react-leaflet, dayjs                                                |
| **Containers**      | Docker, Podman, nginx, multi-stage builds                                     |
| **CI/CD**           | GitHub Actions, GHCR, Docker Buildx                                           |
| **Build tools**     | Maven, npm, ESLint, TypeScript strict mode                                    |


---



## 🚀 Quick start with Docker

The fastest way to run the whole stack — database, backend, and frontend — is Docker Compose.

```bash
git clone https://github.com/PawelBorowiecki/Dealership-Service.git
cd Dealership-Service
```

Create a local `.env` with a database password and a JWT signing key:

```bash
cat > .env <<EOF
DB_USER=dealership
DB_PASSWORD=$(openssl rand -hex 16)
JWT_SECRET=$(openssl rand -base64 48 | tr '+/' '-_' | tr -d '=\n')
EOF
```

Start the stack:

```bash
docker compose up --build -d
```

Open **[http://localhost:3000](http://localhost:3000)**.

A default administrator is created when the database is initialized for the first time.

Useful commands:

```bash
docker compose logs -f backend
docker compose down          # stop, keep database data
docker compose down -v       # stop and reset the database
```



### Podman

The project also ships `Containerfile`s for both services. If you have a Compose provider:

```bash
podman compose up --build -d
```

Or build the images directly:

```bash
podman build -t dealership-backend  -f backend/Containerfile  backend
podman build -t dealership-frontend -f frontend/Containerfile frontend
```

The Compose stack expects the backend to be reachable as `backend` on the container network; that is how `frontend/nginx.conf` proxies `/api`.

---



## 💻 Local development



### Prerequisites

- JDK 21 + Maven (or the included Maven wrapper)
- Node.js 22 + npm
- PostgreSQL 15+ (local instance, Docker, or a hosted provider such as Neon)



### 1. Configure environment variables


| Variable         | Description                                                  |
| ---------------- | ------------------------------------------------------------ |
| `DB_CONNECT_URL` | JDBC URL, e.g. `jdbc:postgresql://localhost:5432/dealership` |
| `DB_USER`        | Database username                                            |
| `DB_PASSWORD`    | Database password                                            |
| `JWT_SECRET`     | Base64url-encoded signing key (at least 32 bytes)            |


Generate a suitable JWT key:

```bash
openssl rand -base64 48 | tr '+/' '-_' | tr -d '=\n'
```



### 2. Initialize the database

```bash
psql -U <user> -d <database> -f database/schema.sql
```

The schema creates the tables, custom ENUM types, and the default administrator account. For additional sample locations and accounts, see `[database/README.md](database/README.md)`.

### 3. Run the backend

```bash
cd backend
./mvnw spring-boot:run
```

The API starts on **[http://localhost:8080](http://localhost:8080)**.

### 4. Run the frontend

```bash
cd frontend
npm ci
npm run dev
```

The Vite dev server runs on **[http://localhost:3000](http://localhost:3000)** and proxies `/api` to the backend.

---



## 📡 API overview

All endpoints are prefixed with `/api`.


| Module               | Base path                                      | Purpose                              |
| -------------------- | ---------------------------------------------- | ------------------------------------ |
| Auth                 | `/api/auth/**`                                 | Login, registration, JWT issuance    |
| Users                | `/api/users/**`                                | CRUD and role management             |
| Locations            | `/api/location/**`                             | Salon/service locations with GPS     |
| Vehicles             | `/api/vehicles/**`                             | Fleet management and status tracking |
| Salon appointments   | `/api/salonAppointments/**`                    | Viewings, test drives, purchases     |
| Service appointments | `/api/serviceAppointments/**`                  | Repairs and maintenance bookings     |
| Sales orders         | `/api/salesOrder/**`                           | Sales and line items                 |
| Repair orders        | `/api/repairOrder/**`                          | Mechanic work orders                 |
| Invoices             | `/api/invoice/**`                              | PDF invoices for sales and repairs   |
| Reports              | `/api/salonReport/**`, `/api/serviceReport/**` | Sales and service analytics          |


---



## 🗄️ Database design

The schema is designed for both sales and service workflows, with integrity enforced at the database level.

- **9 core tables:** `users`, `locations`, `vehicles`, `salon_appointments`, `sales_orders`, `sales_order_items`, `service_appointments`, `repair_orders`, `invoices`
- **Custom ENUM types** for roles, location types, vehicle states, appointment types/statuses, and service statuses
- **JSONB columns** for flexible vehicle equipment specs and repair work descriptions
- **Foreign keys and constraints** linking clients, employees, vehicles, appointments, orders, and invoices

See `[database/schema.sql](database/schema.sql)` for the full DDL.

---



## 🔄 CI/CD and delivery



### Continuous integration

`.github/workflows/ci.yml` runs on every push and pull request targeting `main`:

1. Starts a temporary PostgreSQL service and applies `database/schema.sql`
2. Runs the Spring Boot build and tests with Maven
3. Installs frontend dependencies and builds the Vite app
4. Verifies that both Docker images build successfully



### Continuous delivery

`.github/workflows/cd.yml` runs after a successful CI run on `main`:

1. Builds and pushes versioned images to GitHub Container Registry:
  - `ghcr.io/<owner>/dealership-backend`
  - `ghcr.io/<owner>/dealership-frontend`
2. Optionally deploys over SSH to a server running Docker Compose, enabled with the repository variable `DEPLOY_ENABLED=true`

Deployment secrets (`DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`) are stored in GitHub, never in the repository. Application secrets such as `DB_PASSWORD` and `JWT_SECRET` stay in the server-side `.env`.

---



## 📁 Project structure

```text
Dealership-Service/
├── backend/                       # Spring Boot / Java 21
│   ├── src/main/java/com/pz/salon_serwis/
│   │   ├── controller/            # REST controllers
│   │   ├── service/               # Business logic
│   │   ├── repository/            # Spring Data JPA repositories
│   │   ├── model/                 # JPA entities
│   │   ├── security/              # JWT authentication & authorization
│   │   └── dto/                   # Request/response objects
│   ├── Dockerfile
│   └── Containerfile
├── frontend/                      # React 18 + TypeScript + Vite
│   ├── src/
│   │   ├── pages/                 # Role-based screens
│   │   ├── components/            # Reusable MUI components, maps, galleries
│   │   ├── api/                   # Axios clients
│   │   ├── hooks/                 # TanStack Query hooks
│   │   ├── context/               # Auth context
│   │   └── router/                # Protected routes
│   ├── nginx.conf                 # SPA fallback + /api reverse proxy
│   ├── Dockerfile
│   └── Containerfile
├── database/
│   ├── schema.sql                 # DDL, ENUMs, JSONB, default admin seed
│   └── README.md
├── .github/workflows/             # CI and CD pipelines
├── docker-compose.yml
└── README.md
```

---



## Future Improvements

- Email notifications for appointment confirmations and repair completion
- Vehicle service-history timeline per client

