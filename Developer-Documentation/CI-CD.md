# 🚀 CI/CD

> **Continuous Integration & Deployment**
>
> *Automating the path from code to production.*

---

## 🤖 GitHub Actions

We use GitHub Actions for our CI pipeline.

### Workflows
*   **`test.yml`**: Runs on every PR. Executes unit tests and linting.
*   **`deploy.yml`**: Runs on push to `main`. Builds Docker images and deploys to staging.

## ☁️ Deployment

*   **Staging**: Automatically deployed from `main` branch.
*   **Production**: Deployed via manual trigger or release tag.

---

[**← Back to Developer Docs**](../Developer-Documentation)
