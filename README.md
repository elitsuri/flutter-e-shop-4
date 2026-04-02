# flutter-e-shop-4

> Flutter E-Shop 4: Mobile e-commerce with Flutter, Supabase, and Stripe

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
Flutter, Dart, FastAPI, PostgreSQL, Firebase

## 🏗️ Architecture
Three-tier architecture: Flutter, Dart backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/flutter-e-shop-4
cd flutter-e-shop-4

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
