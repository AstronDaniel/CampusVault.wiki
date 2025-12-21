# 🚀 Getting Started with CampusVault

> **Installation & Setup Guide**
>
> *Follow these steps to get CampusVault up and running on your local machine or server.*

---

## Prerequisites

Before you begin, ensure you have the following installed:

*   [Node.js](https://nodejs.org/) (v18 or later)
*   [Python](https://www.python.org/) (v3.10 or later)
*   [PostgreSQL](https://www.postgresql.org/)
*   [Git](https://git-scm.com/)

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/AstronDaniel/CampusVault.git
cd CampusVault
```

### 2. Backend Setup

Navigate to the backend directory and set up the virtual environment.

```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Frontend Setup

Navigate to the frontend directory and install dependencies.

```bash
cd ../admin-frontend
npm install
```

### 4. Configuration

Create a `.env` file in both backend and frontend directories based on the `.env.example` files provided.

### 5. Running the Application

Start the backend server:
```bash
# In backend terminal
uvicorn app.main:app --reload
```

Start the frontend development server:
```bash
# In frontend terminal
npm run dev
```

Visit `http://localhost:3000` to see the application.

---

[**← Back to User Documentation**](../User-Documentation) • [**Next: First Steps →**](First-Steps)
