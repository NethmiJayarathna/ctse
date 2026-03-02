# CTSE Microservice Application - E-Commerce Prototype

This repository contains the source code for a 4-part microservice architecture built for the **CTSE Cloud Computing Assignment (SE4010)**.

The project models a clean, cohesive e-commerce backend utilizing Docker containerization, a shared API Gateway, and independent MongoDB databases per service.

## Architecture Outline
- **API Gateway (Port 3000)**: Routes incoming frontend traffic to the internal microservices cleanly.
- **Auth/User Service (Port 3001)**: Handles authentication, JWT creation, user roles, and profile retrieval.
- **Product Service (Port 3002)**: Handles stock management, categories, and inventory.
- **Order Service (Port 3003)**: Tracks purchases, quantities, amounts, and statuses.
- **Delivery Service (Port 3004)**: Tracks shipping progress and location details post-purchase.

---

## Prerequisites
To run this application, ensure you have installed:
1. **Docker Desktop** (or Docker Daemon running locally).
2. **Git**
3. **Node.js** v20+ (if running services manually without Docker).

---

## Setup & Running the Project via Docker (Recommended)

This project orchestrates 5 independent containers and networks them seamlessly so they can communicate together using a single `docker-compose.yml`.

### 1. Start the Containers
Open your terminal and navigate to the root directory of this project:
```bash
# Build the images and start all containers in detached mode
docker-compose up -d --build
```
*Note: The first time you run this, it will take ~2-3 minutes to download the node images and install npm packages inside the containers.*

### 2. Verify Service Health
Check that all 5 services successfully spun up by hitting their health endpoints through the Gateway:
```bash
curl http://localhost:3000/health
curl http://localhost:3000/auth/health
curl http://localhost:3000/products/health
curl http://localhost:3000/orders/health
curl http://localhost:3000/deliveries/health
```
Every response should return `{"status":"OK", "service":"..."}`.

### 3. Accessing the APIs
Instead of hitting port `3001`, `3002`, etc., you should only communicate through the API gateway on `localhost:3000`.

- **Auth endpoints:** `POST http://localhost:3000/auth/login`
- **Product endpoints:** `GET http://localhost:3000/products`
- **Order endpoints:** `POST http://localhost:3000/orders`
- **Delivery endpoints:** `GET http://localhost:3000/deliveries`

### 4. Stopping the Services
To shut down the containers cleanly, run:
```bash
docker-compose down
```

---

## Setup Manually (Without Docker)
If you prefer to run a single service for debugging (e.g. `auth-service`):

1. Navigate to the service folder:
   ```bash
   cd auth-service
   ```
2. Create your `.env` file (copy from `.env.example`).
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the service:
   ```bash
   npm run start
   # or natively using node:
   node server.js
   ```

---

## Assignment Modules Addressed:
1. **Containerization:** Handled via multi-stage `Dockerfile` and `docker-compose.yml`.
2. **DevOps CI/CD:** Defined in `.github/workflows/ci-cd.yml` (Handles automated Snyk security scanning and Docker pushing).
3. **Security:** JWT Authentication, Joi validation, Helmet headers, CORS.
4. **Service-To-Service Communication:** Explicit inter-service `axios` network mapping internally.
