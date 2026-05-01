# Hidden Life Predictor - System Architecture

## Overview
Hidden Life Predictor is a full-stack web application that predicts biological species presence using machine learning based on environmental data.

---

## Architecture Diagram

    ┌───────────────────────────────────────────────────────────────┐
    │ Client Browser (React SPA / HTML Frontend)                    │
    └───────────────────────────────────────────────────────────────┘
                              │
                              │ HTTP/HTTPS
                              ▼
    ┌───────────────────────────────────────────────────────────────┐
    │ Nginx / Reverse Proxy (Port 80/443)                           │
    └───────────────────────────────────────────────────────────────┘
               │                  │                  │
               ▼                  ▼                  ▼
    ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
    │ Backend API     │  │ ML Service      │  │ Frontend        │
    │ Node.js/Express │  │ Python/FastAPI  │  │ Static Files    │
    │ Port 5000       │  │ Port 8000       │  │ Port 5173       │
    └─────────────────┘  └─────────────────┘  └─────────────────┘
               │
               ▼
    ┌─────────────────┐
    │ PostgreSQL      │
    │ Database        │
    │ Port 5432       │
    └─────────────────┘
               │
               ▼
    ┌─────────────────┐
    │ ML Models       │
    │ (Scikit-learn)  │
    └─────────────────┘

---

## Technology Stack

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| React | 18.2.0 | UI Framework |
| React Router DOM | 6.20.0 | Navigation |
| Axios | 1.6.2 | API Client |
| Tailwind CSS | 3.3.6 | Styling |
| Vite | 5.0.8 | Build Tool |

### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| Node.js | 18+ | Runtime |
| Express.js | 4.18.2 | Web Framework |
| PostgreSQL | 15 | Database |
| JWT | 9.0.2 | Authentication |
| Bcrypt | 5.1.1 | Password Hashing |

### ML Service
| Technology | Version | Purpose |
|------------|---------|---------|
| Python | 3.10+ | Runtime |
| FastAPI | 0.104.1 | API Framework |
| Scikit-learn | 1.3.2 | ML Algorithms |
| XGBoost | 2.0.3 | Gradient Boosting |
| Pandas | 2.1.4 | Data Processing |

---

## Component Details

### 1. Frontend Architecture

    src/
    ├── components/
    │   ├── Auth/
    │   ├── Dashboard/
    │   ├── Layout/
    │   └── Predictions/
    ├── contexts/
    ├── services/
    └── utils/

---

### 2. Backend Architecture

    src/
    ├── controllers/
    ├── models/
    ├── middleware/
    ├── routes/
    └── utils/

---

### 3. Database Schema

    users              predictions          activity_logs
    ├─ id (PK)         ├─ id (PK)           ├─ id (PK)
    ├─ email           ├─ user_id (FK)      ├─ user_id (FK)
    ├─ password_hash   ├─ temperature       ├─ action
    ├─ name            ├─ humidity          ├─ details
    ├─ role            ├─ latitude          ├─ ip_address
    ├─ reset_token     ├─ longitude         └─ created_at
    ├─ created_at      ├─ soil_type
    └─ last_login      ├─ season
                       ├─ predicted_species
                       ├─ probability
                       ├─ discovery_score
                       └─ created_at

---

## Data Flow

### Authentication Flow

    User submits credentials → Backend validates
    Password hashed with bcrypt → Compare with database
    JWT token generated → Returned to client
    Client stores token in localStorage
    Token sent in Authorization header

---

### Prediction Flow

    User submits environmental data
    Frontend validates input
    Backend receives data with JWT
    Prediction calculated (ML service or local algorithm)
    Result saved to database
    Response returned to frontend

---

## Security Features

Implemented:

    ✅ JWT-based authentication
    ✅ Password hashing (bcrypt)
    ✅ Input validation
    ✅ SQL injection prevention
    ✅ Rate limiting (100 requests/15 minutes)
    ✅ CORS configuration
    ✅ Role-based access control

---

## Environment Variables Required

    # Backend
    PORT=5000
    DB_HOST=localhost
    DB_PORT=5432
    DB_NAME=hidden_life_db
    DB_USER=postgres
    DB_PASSWORD=your_password
    JWT_SECRET=your_secret_key
    JWT_EXPIRES_IN=7d

    # ML Service
    ML_SERVICE_URL=http://localhost:8000

    # Email (optional)
    EMAIL_HOST=smtp.gmail.com
    EMAIL_PORT=587
    EMAIL_USER=your_email
    EMAIL_PASS=your_password

---

## Deployment Architecture

### Development Environment

    Backend: http://localhost:5000
    Frontend: http://localhost:5173
    ML Service: http://localhost:8000
    Database: localhost:5432

---

### Production Environment

    Container orchestration with Docker Compose
    Reverse proxy with Nginx
    Load balancing for ML service
    Database replication (optional)

---

## Monitoring & Logging

    Winston for backend logging
    Activity logs in database
    Health check endpoints
    Error tracking integration

---

## Performance Considerations

    Database indexing on frequently queried columns
    JWT expiration (7 days)
    Rate limiting to prevent abuse
    ML service timeout (30 seconds)
    Frontend lazy loading

---

## Scalability Options

    Horizontal scaling of backend
    Database read replicas
    Redis for session management
    Message queue for async ML predictions
    CDN for frontend assets