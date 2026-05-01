# Hidden Life Predictor API Documentation

## Base URL
http://localhost:5000/api

---

## Authentication Endpoints

### Register User
POST /auth/register

Body:

    {
      "email": "user@example.com",
      "password": "password123",
      "name": "John Doe"
    }

Response:

    {
      "success": true,
      "message": "User created successfully",
      "token": "jwt_token_here",
      "user": {
        "id": 1,
        "email": "user@example.com",
        "name": "John Doe",
        "role": "user"
      }
    }

---

### Login
POST /auth/login

Body:

    {
      "email": "user@example.com",
      "password": "password123"
    }

Response:

    {
      "success": true,
      "message": "Login successful",
      "token": "jwt_token_here",
      "user": {
        "id": 1,
        "email": "user@example.com",
        "name": "John Doe",
        "role": "user"
      }
    }

---

### Forgot Password
POST /auth/forgot-password

Body:

    {
      "email": "user@example.com"
    }

Response:

    {
      "success": true,
      "message": "If email exists, password reset link has been sent"
    }

---

### Reset Password
POST /auth/reset-password

Body:

    {
      "token": "reset_token_here",
      "newPassword": "newpassword123"
    }

Response:

    {
      "success": true,
      "message": "Password reset successful"
    }

---

### Get Profile (Protected)
GET /auth/profile

Headers:

    Authorization: Bearer <token>

Response:

    {
      "success": true,
      "user": {
        "id": 1,
        "email": "user@example.com",
        "name": "John Doe",
        "role": "user",
        "created_at": "2024-01-01T00:00:00.000Z",
        "last_login": "2024-01-01T00:00:00.000Z"
      }
    }

---

## Prediction Endpoints (Protected)

### Create Prediction
POST /predictions

Headers:

    Authorization: Bearer <token>

Body:

    {
      "temperature": 22.5,
      "humidity": 65,
      "latitude": 40.7128,
      "longitude": -74.0060,
      "soilType": "loamy",
      "season": "spring",
      "predicted_species": "Common Forest Species",
      "probability": 0.85,
      "discovery_score": 0.45
    }

Response:

    {
      "success": true,
      "prediction": {
        "id": 1,
        "user_id": 1,
        "temperature": 22.5,
        "humidity": 65,
        "latitude": 40.7128,
        "longitude": -74.0060,
        "soil_type": "loamy",
        "season": "spring",
        "predicted_species": "Common Forest Species",
        "probability": 0.85,
        "discovery_score": 0.45,
        "created_at": "2024-01-01T00:00:00.000Z"
      }
    }

---

### Get User Predictions
GET /predictions

Headers:

    Authorization: Bearer <token>

Response:

    {
      "success": true,
      "predictions": [
        {
          "id": 1,
          "temperature": 22.5,
          "humidity": 65,
          "predicted_species": "Common Forest Species",
          "probability": 0.85,
          "created_at": "2024-01-01T00:00:00.000Z"
        }
      ]
    }

---

### Get Single Prediction
GET /predictions/:id

Headers:

    Authorization: Bearer <token>

Response:

    {
      "success": true,
      "prediction": {
        "id": 1,
        "user_id": 1,
        "temperature": 22.5,
        "humidity": 65,
        "latitude": 40.7128,
        "longitude": -74.0060,
        "soil_type": "loamy",
        "season": "spring",
        "predicted_species": "Common Forest Species",
        "probability": 0.85,
        "discovery_score": 0.45,
        "created_at": "2024-01-01T00:00:00.000Z"
      }
    }

---

## User Endpoints (Protected)

### Get User Statistics
GET /user/stats

Headers:

    Authorization: Bearer <token>

Response:

    {
      "success": true,
      "stats": {
        "total_predictions": 10,
        "avg_confidence": 0.75,
        "avg_discovery_score": 0.52
      }
    }

---

### Update User Profile
PUT /user/profile

Headers:

    Authorization: Bearer <token>

Body:

    {
      "name": "John Updated"
    }

Response:

    {
      "success": true,
      "user": {
        "id": 1,
        "email": "user@example.com",
        "name": "John Updated",
        "role": "user"
      }
    }

---

## Admin Endpoints (Admin Only)

### Get All Users
GET /admin/users

Headers:

    Authorization: Bearer <token>

Response:

    {
      "success": true,
      "users": [
        {
          "id": 1,
          "email": "user@example.com",
          "name": "John Doe",
          "role": "user",
          "created_at": "2024-01-01T00:00:00.000Z",
          "last_login": "2024-01-01T00:00:00.000Z",
          "prediction_count": 10
        }
      ]
    }

---

### Update User Role
PUT /admin/users/:id/role

Headers:

    Authorization: Bearer <token>

Body:

    {
      "role": "admin"
    }

Response:

    {
      "success": true,
      "user": {
        "id": 2,
        "email": "user2@example.com",
        "name": "Jane Doe",
        "role": "admin"
      }
    }

---

### Delete User
DELETE /admin/users/:id

Headers:

    Authorization: Bearer <token>

Response:

    {
      "success": true,
      "message": "User deleted"
    }

---

### Get Activity Logs
GET /admin/logs

Headers:

    Authorization: Bearer <token>

Response:

    {
      "success": true,
      "logs": [
        {
          "id": 1,
          "user_id": 1,
          "user_email": "user@example.com",
          "user_name": "John Doe",
          "action": "USER_LOGIN",
          "details": {},
          "created_at": "2024-01-01T00:00:00.000Z"
        }
      ]
    }

---

## Health Check

### Check API Status
GET /health

Response:

    {
      "status": "healthy",
      "timestamp": "2024-01-01T00:00:00.000Z"
    }

---

## Error Responses

### 400 Bad Request

    {
      "errors": [
        {
          "msg": "Valid email is required",
          "param": "email",
          "location": "body"
        }
      ]
    }

### 401 Unauthorized

    {
      "message": "Access token required"
    }

### 403 Forbidden

    {
      "message": "Admin access required"
    }

### 404 Not Found

    {
      "message": "Prediction not found"
    }

### 500 Server Error

    {
      "message": "Server error"
    }

---

## Rate Limiting

Default: 100 requests per 15 minutes per IP  
Admin endpoints: 200 requests per 15 minutes  

---

## Authentication

All protected endpoints require a JWT token:

    Authorization: Bearer <your_jwt_token>