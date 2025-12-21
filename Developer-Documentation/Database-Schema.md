# 🗄️ Database Schema

> **Data Models & Relationships**
>
> *Structure of the PostgreSQL database powering CampusVault.*

---

## 📊 ER Diagram Overview

The database centers around **Users**, **Courses**, and **Resources**.

## 📝 Tables

### `users`
Stores account information.
*   `id` (UUID, PK)
*   `email` (String, Unique)
*   `hashed_password` (String)
*   `role` (Enum: STUDENT, FACULTY, ADMIN)

### `courses`
Academic courses available.
*   `id` (UUID, PK)
*   `code` (String, Unique) - e.g., "CS101"
*   `title` (String)
*   `instructor_id` (UUID, FK -> users.id)

### `resources`
Files and links uploaded to courses.
*   `id` (UUID, PK)
*   `title` (String)
*   `file_url` (String)
*   `course_id` (UUID, FK -> courses.id)
*   `uploader_id` (UUID, FK -> users.id)

---

[**← Back to Developer Docs**](../Developer-Documentation)
