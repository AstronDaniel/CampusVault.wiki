# 🧪 Testing Guidelines

> **Ensuring Quality**
>
> *Strategies and tools for testing CampusVault.*

---

## ✅ Unit Testing

### Backend
We use `pytest` for backend logic.
```bash
cd backend
pytest
```

### Frontend
We use `Jest` and `React Testing Library`.
```bash
cd admin-frontend
npm test
```

## 🔄 Integration Testing

Test the interaction between API and Database.
*   Use a separate test database.
*   Mock external services (e.g., S3, Email).

## 🎭 End-to-End (E2E) Testing

We use **Cypress** for E2E tests.
```bash
npm run cypress:open
```

---

[**← Back to Developer Docs**](../Developer-Documentation)
