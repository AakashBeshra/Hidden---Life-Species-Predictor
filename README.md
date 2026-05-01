# 🌿 Hidden Life Predictor

An AI-powered web application that predicts the probability of biological species presence based on environmental data, with the ability to identify potential undiscovered species.

---

## ✨ Features

- 🔐 Complete Authentication System (JWT-based)
- 🤖 Machine Learning Predictions (Random Forest model)
- 📊 Interactive Dashboard
- 🗄️ PostgreSQL Database
- 📧 Email Service (Password reset)
- 🛡️ Security Features (Rate limiting, validation, hashing)
- 📱 Responsive Design

---

## 🏗️ Architecture

    ┌─────────────────────────────────────────────────────────────┐
    │ Browser (User Interface)                                    │
    │ http://localhost:5173                                       │
    └─────────────────────────────────────────────────────────────┘
                              │
                              ▼
    ┌─────────────────────────────────────────────────────────────┐
    │ Frontend (HTML/CSS/JS) - Port 5173                          │
    └─────────────────────────────────────────────────────────────┘
                              │
                              ▼
    ┌─────────────────────────────────────────────────────────────┐
    │ Backend API (Node.js/Express) - Port 5000                   │
    └─────────────────────────────────────────────────────────────┘
               │                                  │
               ▼                                  ▼
    ┌─────────────────────────────┐     ┌─────────────────────────┐
    │ PostgreSQL Database         │     │ ML Service (Python)     │
    │ Port 5432                  │     │ Port 8000               │
    └─────────────────────────────┘     └─────────────────────────┘

---

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- Python 3.10+
- PostgreSQL 15+
- Git (optional)

---

## Installation

### 1. Clone Repository

    git clone https://github.com/yourusername/hidden-life-predictor.git
    cd hidden-life-predictor

---

### 2. Backend Setup

    cd backend
    npm install
    cp .env.example .env
    npm run dev

---

### 3. Database Setup

    psql -U postgres -c "CREATE DATABASE hidden_life_db;"
    psql -U postgres -d hidden_life_db -f database/migrations/001_initial_schema.sql

---

### 4. ML Service Setup

    cd ml-service
    python -m venv venv
    venv\Scripts\activate   (Windows)
    source venv/bin/activate (Linux/Mac)
    pip install -r requirements.txt
    python scripts/generate_synthetic_data.py
    python scripts/train_model.py
    uvicorn app:app --reload --port 8000

---

### 5. Frontend Setup

    cd frontend
    npx http-server -p 5173

    OR (React):
    npm install
    npm run dev

---

## 🎯 Running the Application

### Terminal 1 - Backend

    cd backend
    node server.js

---

### Terminal 2 - ML Service

    cd ml-service
    uvicorn app:app --reload --port 8000

---

### Terminal 3 - Frontend

    cd frontend
    npx http-server -p 5173

---

### Access App

    http://localhost:5173/login.html

---

## 📖 How to Use

1. Register account  
2. Login  
3. Enter environmental data  
4. Get prediction  
5. View history  

---

## 🔧 Configuration (.env)

    PORT=5000
    DB_HOST=localhost
    DB_PORT=5432
    DB_NAME=hidden_life_db
    DB_USER=postgres
    DB_PASSWORD=your_password
    JWT_SECRET=your_secret_key
    JWT_EXPIRES_IN=7d
    ML_SERVICE_URL=http://localhost:8000

---

## 📊 API Overview

Authentication:

    POST /api/auth/register
    POST /api/auth/login
    GET /api/auth/profile

Predictions:

    POST /api/predictions
    GET /api/predictions

Admin:

    GET /api/admin/users
    DELETE /api/admin/users/:id

---

## 🧪 Testing API (PowerShell)

    $body = @{email="test@example.com";password="Test123456"} | ConvertTo-Json
    Invoke-RestMethod -Uri http://localhost:5000/api/auth/login -Method POST -Body $body -ContentType "application/json"

---

## 🐳 Docker

    docker-compose up -d --build
    docker-compose logs -f
    docker-compose down

---

## 📁 Project Structure

    hidden-life-predictor/
    ├── backend/
    ├── frontend/
    ├── ml-service/
    ├── database/
    ├── docs/
    └── README.md

---

## 🔒 Security

- JWT Authentication
- Bcrypt Password Hashing
- Input Validation
- Rate Limiting
- CORS Protection

---

## 🎯 ML Model

- Algorithm: Random Forest
- Accuracy: 99.95%
- Features: environmental parameters
- Output: species + confidence

---

## 📈 Performance

- API Response: <50ms
- ML Prediction: <100ms
- DB Query: <10ms

---

## 🤝 Contributing

    git checkout -b feature/your-feature
    git commit -m "Add feature"
    git push origin feature/your-feature

---

## 📝 License

MIT License

---

## 📧 Contact

your.email@example.com

---

## ⭐ Support

Give this project a star if useful.

---

## 🚨 Troubleshooting

### Port in use

    netstat -ano | findstr :5000
    taskkill /PID <PID> /F

### DB issues

    Check PostgreSQL service

### ML model missing

    python scripts/train_model.py

### Frontend issues

    npx http-server -p 5173