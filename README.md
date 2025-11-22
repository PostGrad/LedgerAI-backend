# LedgerAI - AI-Powered Finance Insights & Transactions Platform

A production-grade backend system built with NestJS, TypeScript, PostgreSQL, Redis, and AI integration for financial transaction management and insights generation.

## 🎯 Project Overview

LedgerAI is a comprehensive financial platform designed to demonstrate enterprise-level backend development skills, featuring:

- **Scalable Architecture**: Modular monolith design, easily convertible to microservices
- **Advanced Authentication**: JWT with refresh token rotation and RBAC
- **AI Integration**: OpenAI-powered financial insights and analysis
- **Background Processing**: BullMQ for async task handling
- **Production-Ready**: Docker, caching, rate limiting, logging, and monitoring

## 🚀 Features

### ✅ Day 1 - Completed
- [x] User authentication with JWT
- [x] Signup and login endpoints
- [x] Protected routes with guards
- [x] User profile management
- [x] PostgreSQL database integration
- [x] Docker setup

### 🔜 Coming Next (Days 2-10)
- [ ] Accounts management
- [ ] Transaction CRUD operations
- [ ] CSV import with background processing
- [ ] AI-powered insights generation
- [ ] Report generation (PDF)
- [ ] Redis caching & rate limiting
- [ ] Swagger documentation
- [ ] Comprehensive testing

## 🛠 Tech Stack

- **Framework**: NestJS (Node.js + TypeScript)
- **Database**: PostgreSQL with TypeORM
- **Cache/Queue**: Redis + BullMQ
- **Authentication**: JWT + Passport
- **Validation**: Class Validator
- **Containerization**: Docker & Docker Compose
- **AI**: OpenAI API (planned)

## 📦 Installation & Setup

### Prerequisites
- Node.js 18+ 
- Docker & Docker Compose (optional but recommended)
- PostgreSQL 14+ (if not using Docker)

### Local Development Setup

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd LedgerAI
```

2. **Install dependencies**
```bash
npm install
```

3. **Environment Setup**
Create a `.env` file in the root directory:
```env
NODE_ENV=development
PORT=3000
API_PREFIX=api/v1

# Database
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=postgres
DB_DATABASE=ledgerai

# JWT
JWT_SECRET=your-super-secret-jwt-key-change-this
JWT_EXPIRATION=15m
JWT_REFRESH_SECRET=your-super-secret-refresh-key-change-this
JWT_REFRESH_EXPIRATION=7d

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
```

4. **Start PostgreSQL** (if not using Docker)
```bash
# Using Docker
docker run --name ledgerai-postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=ledgerai -p 5432:5432 -d postgres:16-alpine
```

5. **Run the application**
```bash
npm run start:dev
```

The API will be available at `http://localhost:3000/api/v1`

### Docker Setup (Recommended)

```bash
# Start all services (PostgreSQL, Redis, App)
docker-compose up -d

# View logs
docker-compose logs -f app

# Stop all services
docker-compose down
```

## 📚 API Endpoints

### Authentication

#### POST /api/v1/auth/signup
Register a new user
```json
{
  "email": "user@example.com",
  "password": "securePassword123",
  "fullName": "John Doe"
}
```

**Response:**
```json
{
  "accessToken": "eyJhbGc...",
  "refreshToken": "eyJhbGc...",
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "fullName": "John Doe",
    "role": "OWNER"
  }
}
```

#### POST /api/v1/auth/login
Login with existing credentials
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

#### POST /api/v1/auth/refresh
Get new access token using refresh token
```json
{
  "refreshToken": "eyJhbGc..."
}
```

#### POST /api/v1/auth/logout
Logout user (requires authentication)

### User Management

#### GET /api/v1/users/me
Get current user profile (requires authentication)

**Headers:**
```
Authorization: Bearer <access_token>
```

#### PATCH /api/v1/users/me
Update current user profile (requires authentication)
```json
{
  "fullName": "Jane Doe"
}
```

## 🧪 Testing

```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Test coverage
npm run test:cov
```

## 🔍 Testing the API

### Using cURL

```bash
# Signup
curl -X POST http://localhost:3000/api/v1/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123",
    "fullName": "Test User"
  }'

# Login
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "password123"
  }'

# Get Profile (replace <TOKEN> with your access token)
curl -X GET http://localhost:3000/api/v1/users/me \
  -H "Authorization: Bearer <TOKEN>"
```

### Using Postman/Insomnia
1. Import the API endpoints listed above
2. Create a signup request
3. Use the returned `accessToken` in Authorization header for protected routes

## 📁 Project Structure

```
ledger-ai/
├── src/
│   ├── main.ts                 # Application entry point
│   ├── app.module.ts           # Root module
│   ├── config/                 # Configuration module
│   │   ├── config.module.ts
│   │   └── validation.schema.ts
│   ├── database/               # Database configuration
│   │   └── database.module.ts
│   ├── common/                 # Shared utilities
│   │   ├── constants.ts
│   │   └── decorators/
│   ├── auth/                   # Authentication module
│   │   ├── auth.module.ts
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   ├── strategies/
│   │   ├── guards/
│   │   └── dtos/
│   └── users/                  # Users module
│       ├── users.module.ts
│       ├── users.controller.ts
│       ├── users.service.ts
│       ├── entities/
│       └── dtos/
├── docker/
│   └── nginx.conf
├── Dockerfile
├── docker-compose.yml
└── package.json
```

## 🎯 Learning Outcomes & Interview Talking Points

This project demonstrates:

1. **Backend Architecture**: Clean, modular architecture with separation of concerns
2. **Security**: JWT authentication, password hashing, refresh token rotation
3. **Database Design**: Proper entity relationships, migrations, and TypeORM
4. **API Design**: RESTful principles, proper HTTP methods and status codes
5. **Validation**: Request validation using DTOs and class-validator
6. **Error Handling**: Proper exception handling and custom error responses
7. **Docker**: Containerization and multi-stage builds
8. **Type Safety**: Full TypeScript implementation with strict typing
9. **Scalability**: Ready to scale with Redis caching and background jobs

## 🔜 Next Steps (Days 2-10)

- **Day 2**: Accounts module with RBAC
- **Day 3**: Transaction CRUD operations
- **Day 4**: CSV import with BullMQ background processing
- **Day 5**: AI insights generation with OpenAI
- **Day 6**: PDF report generation
- **Day 7**: Caching, rate limiting, Winston logging
- **Day 8**: AWS deployment (EC2, RDS, S3)
- **Day 9**: Swagger documentation
- **Day 10**: Testing and interview prep

## 📝 License

ISC

## 👤 Author

Built as a portfolio project to demonstrate production-ready backend development skills for remote job opportunities.

