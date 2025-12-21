# 📖 Wiki Guidelines

> **Maintaining Excellence in Documentation**
>
> *Standards and best practices for contributing to the CampusVault wiki.*

---

## 🗂️ Content Organization

We maintain a strict hierarchical structure to ensure easy navigation.

### Directory Structure

1.  **📚 User Documentation** — *End-user guides and tutorials.*
2.  **⚙️ Developer Documentation** — *Technical docs for contributors.*
3.  **📋 Project Information** — *About the project, roadmap, and media.*
4.  **👥 Community Resources** — *Support, FAQ, and guidelines.*

### Naming Conventions

*   **Kebab-Case**: Use `kebab-case` for all filenames (e.g., `Getting-Started`, `API-Documentation`).
*   **Logical Grouping**: Use forward slashes to group related pages (e.g., `User-Documentation/Getting-Started`).
*   **Descriptive**: Names should be concise but clearly indicate the page content.

## 🎨 Styling Guidelines

We prioritize standard Markdown for compatibility and accessibility, enhanced with structural elements.

### Key Components

#### Headers & Blockquotes
Every page starts with a clear H1 title and a blockquote description.

```markdown
# 📄 Page Title

> **Subtitle or Tagline**
>
> *Brief description of the page content.*
```

#### Navigation Tables
Use Markdown tables for main navigation sections to create a grid-like layout.

```markdown
| **Section 1** | **Section 2** |
| :--- | :--- |
| Description...<br>[**Link →**](Link) | Description...<br>[**Link →**](Link) |
```

#### Icons
Use emojis to add visual cues to headers and lists (e.g., 🚀, 📚, ⚙️).

## 📝 Content Standards

### Writing Style
*   **Clear & Concise**: Avoid jargon where possible.
*   **Active Voice**: "Click the button" instead of "The button should be clicked."
*   **Visuals**: Use screenshots and code blocks generously.

### Markdown Best Practices
*   **Hierarchy**: Use H1, H2, H3 correctly.
*   **Code Blocks**: Always specify the language for syntax highlighting.
    ```markdown
    ```python
    print("Hello World")
    ```
    ```
*   **Links**: Use relative links for internal wiki pages.

## 🧭 Navigation

### Footer Navigation
Every page must end with a navigation footer.

```markdown
---

[**← Previous Section**](Previous-Page) • [**Back to Home**](Home) • [**Next Section →**](Next-Page)
```

---

[**← Back to Home**](Home)


### Images
- Use high-quality images from Unsplash or original screenshots
- Optimize images for web (compress without losing quality)
- Include descriptive alt text for accessibility
- Use consistent image sizing and alignment

### Code Examples
- Include syntax highlighting with language specification
- Keep code examples concise and focused
- Add comments to explain complex code
- Test all code examples before publishing

## Maintenance

### Regular Updates
- Review and update content quarterly
- Check for broken links monthly
- Update screenshots when UI changes
- Keep version information current

### Quality Assurance
- Proofread all content before publishing
- Test all links and interactive elements
- Verify code examples work correctly
- Ensure mobile responsiveness

## Contributing

### Making Changes
1. Follow the established directory structure
2. Use the provided style components and classes
3. Maintain consistency with existing content
4. Test changes across different devices
5. Update navigation links as needed

### Review Process
- All changes should be reviewed for accuracy
- Check for consistency with style guidelines
- Verify all links work correctly
- Test responsive design on mobile devices

---
[← Back to Home](Home) | [Custom Styles →](Custom-Styles)