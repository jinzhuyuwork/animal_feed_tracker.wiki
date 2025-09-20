# 🐾 Animal Feed Tracker API — API Documentation

The Animal Feed Tracker API lets you manage animals, feeds, and formulations.
It uses JWT authentication (via Devise + devise-jwt) and enforces authorization (only admins can create/update/delete).
All responses are in JSON.

## 🌐 Base URL
https://animal-feed-tracker.onrender.com/

## 🔒 Authentication
### Sign Up
**POST** /users

Request:
```
{
  "user": {
    "email": "user@example.com",
    "password": "password123",
    "password_confirmation": "password123"
  }
}
```

Response:
```
{
  "user": {
    "id": 1,
    "email": "user@example.com",
    "created_at": "2025-09-19T14:26:50.723Z",
    "updated_at":"2025-09-19T14:26:50.723Z",
    "admin":false
  },
  "message": "Signed up successfully."
}
```

### Sign In

**POST** /users/sign_in

Request:
```
{
  "user": {
    "email": "user@example.com",
    "password": "password123"
  }
}
```
Response Headers:
```
Authorization: Bearer <jwt_token>
```
Body:
```
{
  "message": "Logged in successfully."
}
```

### Show user

**GET** /ap1/v1/users/me

Headers:
```
Authorization: Bearer <jwt_token>
```

Response:
```
{
  "id": 1,
  "email": "user@example.com",
  "created_at": "2025-09-19T14:26:50.723Z",
  "updated_at":"2025-09-19T14:26:50.723Z",
  "admin":false
}
```
## 🐕 Animals API
### List Animals With Feeds

**GET** /api/v1/animals

Headers:
```
Authorization: Bearer <jwt_token>
```

Response:
```
[
  {
    "id": 1,
    "name": "Bessie",
    "species": "Cow",
    "age": 4,
    "weight": "450.5",
    "formulations": [
      {
        "id": 1,
        "name": "High Protein",
        "description": "High protein formula",
        "quantity": "5.0",
        "feed": {
          "id": 7,
          "name": "Corn Mix",
          "category": "feed",
          "protein": "8.0",
          "fiber": "5.0",
          "fat": "3.5",
          "vitamins": "A,D,E",
          "minerals": "Ca,P"
        }
      },
      {
        "id": 2,
        "name": "Minerals and other nutrients",
        "description": "Supply of essential trace minerals and other nutrients.",
        "quantity": "0.1",
        "feed": {
          "id": 12,
          "name": "Zinpro ProFusion",
          "category": "supplement",
          "protein": null,
          "fiber": null,
          "fat": null,
          "vitamins": null,
          "minerals": "Zn,Mg,Cu,Caru,KI"
        }
      }
    ]
  }
]
```
### List Animals

**GET** /api/v1/animals

Headers:
```
Authorization: Bearer <jwt_token>
```

Response:
```
[
  {
    "id": 1,
    "name": "Bessie",
    "species": "Cow",
    "age": 4,
    "weight": "450.5",
    "created_at": "2025-09-19T05:09:19.835Z",
    "updated_at": "2025-09-19T05:09:19.835Z"
  },
  {
    "id": 2,
    "name": "Clucky",
    "species": "Chicken",
    "age": 1,
    "weight": "2.3",
    "created_at": "2025-09-19T05:09:19.837Z",
    "updated_at": "2025-09-19T05:09:19.837Z"
  }
]
```
### Show One Animal

**GET** /api/v1/animal/:id

Headers:
```
Authorization: Bearer <jwt_token>
```

Response:
```
{
  "id": 1,
  "name": "Bessie",
  "species": "Cow",
  "age": 4,
  "weight": "450.5",
  "created_at": "2025-09-19T05:09:19.835Z",
  "updated_at": "2025-09-19T05:09:19.835Z"
}
```
### Create Animal (Admin Only)

**POST** /api/v1/animals

Headers:
```
Authorization: Bearer <jwt_token>
```

Request:
```
{
  "animal": {
    "name": "Chicken",
    "species": "Poultry",
    "age": 1,
    "weight": "2.3"
  }
}
```

Response:
```
{
  "id": 2,
  "name": "Clucky",
  "species": "Chicken",
  "age": 1,
  "weight": "2.3",
  "created_at": "2025-09-19T05:09:19.837Z",
  "updated_at": "2025-09-19T05:09:19.837Z"
}
```
### Update Animal (Admin Only)

**PATCH/PUT** /api/v1/animals/:id

Headers:
```
Authorization: Bearer <jwt_token>
```

Request:
```
{
  "animal": {
    "name": "Updated Animal Name"
  }
}
```

Response:
```
{
  "id": 1,
  "name": "Updated Animal Name",
  "species": "Bovine",
  "age": 1,
  "weight": "2.3",
  "created_at": "2025-09-19T05:09:19.837Z",
  "updated_at": "2025-09-19T05:09:19.837Z"
}
```

## 🌾 Feeds API
### List Feeds

**GET** /api/v1/feeds

Headers:
```
Authorization: Bearer <jwt_token>
```

Response:
```
[
  {
    "id": 9,
    "name": "Barley Feed",
    "protein": "10.0",
    "fat": "2.0",
    "fiber": "8.0",
    "vitamins": "E",
    "minerals": "K,Fe",
    "created_at": "2025-09-19T05:09:19.846Z",
    "updated_at": "2025-09-19T05:09:19.846Z",
    "category": "feed"
  },
  {
    "id": 10,
    "name": "Zinpro Availa Zn",
    "protein": null,
    "fat": null,
    "fiber": null,
    "vitamins": null,
    "minerals": "Zn",
    "created_at": "2025-09-19T05:09:19.848Z",
    "updated_at": "2025-09-19T05:09:19.848Z",
    "category": "mineral"
  }
]
```

### Filter Feeds By Category
**Example category names:** feed, mineral, supplement

**GET** /api/v1/feeds?category=<category_name>

Headers:
```
Authorization: Bearer <jwt_token>
```

Response:
```
[
  {
    "id": 10,
    "name": "Zinpro Availa Zn",
    "protein": null,
    "fat": null,
    "fiber": null,
    "vitamins": null,
    "minerals": "Zn",
    "created_at": "2025-09-19T05:09:19.848Z",
    "updated_at": "2025-09-19T05:09:19.848Z",
    "category": "mineral"
  }
]
```

### Show One Feed

**GET** /api/v1/feeds/:id

Headers:
```
Authorization: Bearer <jwt_token>
```

Response:
```
{
  "id": 9,
  "name": "Barley Feed",
  "protein": "10.0",
  "fat": "2.0",
  "fiber": "8.0",
  "vitamins": "E",
  "minerals": "K,Fe",
  "created_at": "2025-09-19T05:09:19.846Z",
  "updated_at": "2025-09-19T05:09:19.846Z",
  "category": "feed"
}
```
### Create Feed (Admin Only)

**POST** /api/v1/feeds

Headers:
```
Authorization: Bearer <jwt_token>
```
Request:
```
{
  "feed": {
    "name": "Soybean Meal",
    "unit": "kg",
    "description": "High-protein supplement"
  }
}
```
### Update Feed (Admin Only)

**PATCH/PUT** /api/v1/feeds/:id

Headers:
```
Authorization: Bearer <jwt_token>
```
Request:
```
{
  "feed": {
    "description": "Updated feed description"
  }
}
```

## ⚗️ Formulations API
### List Formulations

**GET** /api/v1/formulations

Headers:
```
Authorization: Bearer <jwt_token>
```
Response:
```
[
  {
    "id": 1,
    "animal_id": 7,
    "feed_id": 8,
    "quantity": "2.0",
    "created_at": "2025-09-19T05:09:19.858Z",
    "updated_at": "2025-09-19T05:09:19.858Z",
    "name": "Low fat",
    "description": "Low fat formula"
  },
  {
    "id": 2,
    "animal_id": 7,
    "feed_id": 12,
    "quantity": "0.1",
    "created_at": "2025-09-19T05:09:19.859Z",
    "updated_at": "2025-09-19T05:09:19.859Z",
    "name": "Minerals and other nutrients",
    "description": "Supply of essential trace minerals and other nutrients."
  }
]
```
### Show One Formulation

**GET** /api/v1/formulations/:id

Headers:
```
Authorization: Bearer <jwt_token>
```
Response:
```
{
  "id": 1,
  "animal_id": 7,
  "feed_id": 8,
  "quantity": "2.0",
  "created_at": "2025-09-19T05:09:19.858Z",
  "updated_at": "2025-09-19T05:09:19.858Z",
  "name": "Low fat",
  "description": "Low fat formula"
}
```
### Create Formulation (Admin Only)

**POST** /api/v1/formulations

Headers:
```
Authorization: Bearer <jwt_token>
```
Request:
```
{
  "formulation": {
    "animal_id": 1,
    "feed_id": 2,
    "quantity": 3.5,
    "name": "Zinc supplements"
  }
}
```

### Update Formulation (Admin Only)

**PATCH/PUT** /api/v1/formulations/:id

Request:
```
{
  "formulation": {
    "quantity": 4.0
  }
}
```

## 🔐 Authorization Rules

- Admin users can create and update.
- Regular users can only view (GET endpoints).
- Admin is determined by the admin boolean column in users table.

## ⚠️ Rate Limiting

- Rack::Attack enforces 60 requests per minute and 5 login requests per 20 seconds by default
- When the limit is exceeded:
```
{
  "error": "Rate limit exceeded. Please try again later"
}
```
## 📝 Success Responses

- 200 OK - Successful GET/UPDATE.
- 201 Created - Successful PATCH/PUT.

## 📝 Error Responses

- 401 Unauthorized – Missing or invalid token.
- 403 Forbidden – Insufficient permissions (not admin).
- 404 Not Found – Resource not found.
- 422 Unprocessable Content – Validation errors.
- 429 Too Many Requests - Rate Limit exceeds.

## 🛠 Example cURL Usage
### Login
```
curl -X POST https://animal-feed-tracker.onrender.com/users/sign_in \
-H "Content-Type: application/json" \
-d '{"user":{"email":"user@example.com","password":"password123"}}'
```
### Use token
```
curl https://animal-feed-tracker.onrender.com/api/v1/animals \
-H "Authorization: Bearer <token>"
```
