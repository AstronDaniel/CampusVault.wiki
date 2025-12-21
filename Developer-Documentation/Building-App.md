# 🏗️ Building the App

> **Compilation & Build Process**
>
> *How to build CampusVault for production.*

---

## 📦 Frontend Build

To create an optimized production build of the Next.js application:

```bash
cd admin-frontend
npm run build
```

This generates a `.next` folder containing static assets and server-side code.

## 🐍 Backend Build

The backend is Python-based and doesn't require compilation, but you can build a Docker image:

```bash
docker build -t campusvault-backend ./backend
```

---

[**← Back to Developer Docs**](../Developer-Documentation)
