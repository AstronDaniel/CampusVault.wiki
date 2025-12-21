# 📦 Release Process

> **Managing Versions**
>
> *How we package and release new updates.*

---

## 🏷️ Versioning

We follow **Semantic Versioning** (SemVer): `MAJOR.MINOR.PATCH`.

*   **MAJOR**: Incompatible API changes.
*   **MINOR**: Backwards-compatible functionality.
*   **PATCH**: Backwards-compatible bug fixes.

## 📝 Release Steps

1.  **Update Changelog**: Document all changes in `Project-Information/Changelog`.
2.  **Bump Version**: Update version numbers in `package.json` and `pyproject.toml`.
3.  **Tag Release**: Create a git tag (e.g., `v1.2.0`).
4.  **Draft Release**: Create a GitHub Release with release notes.

---

[**← Back to Developer Docs**](../Developer-Documentation)
