# 🔌 API Documentation

> **Endpoint Reference**
>
> *Complete guide to the CampusVault REST API.*

---

## 🔐 Authentication

### Login
*   **POST** `/api/v1/auth/login`
*   **Body**: `{ "email": "user@edu.com", "password": "***" }`
*   **Response**: `{ "access_token": "eyJ...", "token_type": "bearer" }`

## 👤 Users

### Get Current User
*   **GET** `/api/v1/users/me`
*   **Headers**: `Authorization: Bearer <token>`
*   **Response**: User profile object.

## 📚 Courses

### List Courses
*   **GET** `/api/v1/courses`
*   **Query Params**: `?limit=10&skip=0`
*   **Response**: List of course objects.

### Create Course (Admin)
*   **POST** `/api/v1/courses`
*   **Body**: `{ "title": "Intro to CS", "code": "CS101" }`

---

*For interactive documentation, visit `/docs` on your local backend server (Swagger UI).*

---

[**← Previous: System Architecture**](System-Architecture) • [**Back to Developer Docs**](../Developer-Documentation)
