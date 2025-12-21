# 💻 Development Setup

> **Prepare Your Workspace**
>
> *Configure your local environment to start contributing to CampusVault.*

---

## 🛠️ Prerequisites

Ensure you have the following tools installed:

| Tool | Version | Purpose |
| :--- | :--- | :--- |
| **Node.js** | v18+ | Frontend runtime |
| **Python** | v3.10+ | Backend runtime |
| **PostgreSQL** | v14+ | Database |
| **Docker** | Latest | Containerization (Optional) |

## ⚙️ Backend Configuration

1.  **Clone & Enter**:
    ```bash
    git clone https://github.com/AstronDaniel/CampusVault.git
    cd CampusVault/backend
    ```

2.  **Virtual Environment**:
    ```bash
    python -m venv venv
    source venv/bin/activate
    ```

3.  **Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Environment Variables**:
    Copy `.env.example` to `.env` and update database credentials.

## 🎨 Frontend Configuration

1.  **Navigate**:
    ```bash
    cd ../admin-frontend
    ```

2.  **Install**:
    ```bash
    npm install
    ```

3.  **Run**:
    ```bash
    npm run dev
    ```

---

[**← Back to Developer Docs**](../Developer-Documentation) • [**Next: Contributing Guide →**](Contributing-Guide)
