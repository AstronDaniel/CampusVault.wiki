# 📐 System Architecture

> **Under the Hood**
>
> *High-level overview of the CampusVault technical design.*

---

## 🏗️ High-Level Design

CampusVault follows a modern **Microservices-ready Monolithic** architecture.

### Components

1.  **Frontend Client** (`admin-frontend`)
    *   **Tech**: Next.js, React, Tailwind CSS.
    *   **Role**: User interface for students and admins.

2.  **Backend API** (`backend`)
    *   **Tech**: FastAPI (Python), SQLAlchemy.
    *   **Role**: Business logic, data validation, authentication.

3.  **Database**
    *   **Tech**: PostgreSQL.
    *   **Role**: Persistent storage for users, courses, and resources.

4.  **Object Storage**
    *   **Tech**: Local FS / S3-compatible.
    *   **Role**: Storing uploaded files (PDFs, images).

## 🔄 Data Flow

1.  User makes a request via **Frontend**.
2.  Request is sent to **Backend API** via REST.
3.  Backend authenticates via **JWT**.
4.  Backend queries **PostgreSQL** or **Object Storage**.
5.  Response is returned to Frontend.

---

[**← Previous: Contributing Guide**](Contributing-Guide) • [**Back to Developer Docs**](../Developer-Documentation) • [**Next: API Documentation →**](API-Documentation)
