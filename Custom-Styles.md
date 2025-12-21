# 🎨 Style Guide

> **Design System & Standards**
>
> *A reference for the visual language and Markdown patterns used across the CampusVault wiki.*

---

## 🧱 Core Components

We use standard Markdown elements enhanced with structural patterns to create a consistent and professional look.

### 1. Page Headers

Every page begins with a Title and a Blockquote Subtitle.

**Markdown:**
```markdown
# 📄 Page Title

> **Subtitle Text**
>
> *A brief, italicized description of the page's purpose.*
```

**Preview:**
# 📄 Page Title

> **Subtitle Text**
>
> *A brief, italicized description of the page's purpose.*

---

### 2. Navigation Grids

We use Markdown tables to create grid-like navigation menus. This ensures compatibility across all Markdown viewers while looking organized.

**Markdown:**
```markdown
| **📚 Section A** | **⚙️ Section B** |
| :--- | :--- |
| **Title A**<br>Description.<br><br>[**Link →**](Link) | **Title B**<br>Description.<br><br>[**Link →**](Link) |
```

**Preview:**
| **📚 Section A** | **⚙️ Section B** |
| :--- | :--- |
| **Title A**<br>Description.<br><br>[**Link →**](Link) | **Title B**<br>Description.<br><br>[**Link →**](Link) |

---

### 3. Iconography

We use a consistent set of emojis to denote different types of content.

*   **📚 Documentation**: User guides, manuals.
*   **⚙️ Technical**: Developer docs, API, configuration.
*   **📋 Information**: Project info, roadmap, changelog.
*   **👥 Community**: Support, FAQ, team.
*   **🚀 Action**: Getting started, deployment, launch.
*   **💡 Feature**: Tutorials, tips, highlights.
*   **⚠️ Warning**: Important notices, troubleshooting.

---

### 4. Call-to-Action Links

Links are styled with bold text and arrows to encourage clicking.

*   Standard Link: `[Link Text](url)`
*   **Action Link**: `[**Link Text →**](url)`

---

[**← Wiki Guidelines**](Wiki-Guidelines) • [**Back to Home**](Home)

  
  /* Typography Scale */
  --md-font-family: 'Roboto', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --md-font-family-mono: 'Roboto Mono', 'Consolas', 'Monaco', monospace;
  
  /* Spacing System */
  --md-spacing-xs: 4px;
  --md-spacing-sm: 8px;
  --md-spacing-md: 16px;
  --md-spacing-lg: 24px;
  --md-spacing-xl: 32px;
  --md-spacing-xxl: 48px;
  
  /* Border Radius */
  --md-radius-xs: 4px;
  --md-radius-sm: 8px;
  --md-radius-md: 12px;
  --md-radius-lg: 16px;
  --md-radius-xl: 28px;
}

/* Base Styles */
body {
  font-family: var(--md-font-family);
  background-color: var(--md-background);
  color: var(--md-on-background);
  line-height: 1.6;
  margin: 0;
  padding: var(--md-spacing-md);
}

/* Typography */
h1, h2, h3, h4, h5, h6 {
  color: var(--md-on-surface);
  font-weight: 500;
  margin-top: var(--md-spacing-xl);
  margin-bottom: var(--md-spacing-md);
}

h1 {
  font-size: 2.5rem;
  font-weight: 400;
  letter-spacing: -0.25px;
}

h2 {
  font-size: 2rem;
  font-weight: 400;
  letter-spacing: 0px;
}

h3 {
  font-size: 1.5rem;
  font-weight: 500;
  letter-spacing: 0.15px;
}

/* Hero Section */
.hero-section {
  background: linear-gradient(135deg, var(--md-primary) 0%, var(--md-secondary) 100%);
  color: var(--md-on-primary);
  padding: var(--md-spacing-xxl) var(--md-spacing-lg);
  border-radius: var(--md-radius-lg);
  margin-bottom: var(--md-spacing-xl);
  text-align: center;
  box-shadow: var(--md-elevation-2);
}

.hero-title {
  font-size: 3rem;
  font-weight: 400;
  margin: 0 0 var(--md-spacing-md) 0;
  letter-spacing: -0.5px;
}

.hero-subtitle {
  font-size: 1.25rem;
  opacity: 0.9;
  margin: 0 0 var(--md-spacing-xl) 0;
  font-weight: 400;
}

.hero-actions {
  display: flex;
  gap: var(--md-spacing-md);
  justify-content: center;
  flex-wrap: wrap;
}

/* Buttons */
.btn {
  display: inline-flex;
  align-items: center;
  padding: var(--md-spacing-md) var(--md-spacing-lg);
  border-radius: var(--md-radius-xl);
  text-decoration: none;
  font-weight: 500;
  font-size: 0.875rem;
  letter-spacing: 0.1px;
  transition: all 0.2s ease;
  border: none;
  cursor: pointer;
  min-height: 40px;
  box-sizing: border-box;
}

.btn-primary {
  background-color: var(--md-on-primary);
  color: var(--md-primary);
  box-shadow: var(--md-elevation-1);
}

.btn-primary:hover {
  box-shadow: var(--md-elevation-2);
  transform: translateY(-1px);
}

.btn-secondary {
  background-color: transparent;
  color: var(--md-on-primary);
  border: 1px solid var(--md-on-primary);
}

.btn-secondary:hover {
  background-color: rgba(255, 255, 255, 0.1);
}

/* Navigation Grid */
.navigation-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--md-spacing-lg);
  margin: var(--md-spacing-xl) 0;
}

.nav-card {
  background-color: var(--md-surface);
  border: 1px solid var(--md-outline-variant);
  border-radius: var(--md-radius-md);
  padding: var(--md-spacing-lg);
  text-align: center;
  transition: all 0.3s ease;
  box-shadow: var(--md-elevation-1);
}

.nav-card:hover {
  box-shadow: var(--md-elevation-3);
  transform: translateY(-2px);
  border-color: var(--md-primary);
}

.nav-icon {
  font-size: 2.5rem;
  margin-bottom: var(--md-spacing-md);
  display: block;
}

.nav-card h3 {
  margin: 0 0 var(--md-spacing-sm) 0;
  font-size: 1.25rem;
}

.nav-card h3 a {
  color: var(--md-primary);
  text-decoration: none;
}

.nav-card h3 a:hover {
  text-decoration: underline;
}

.nav-card p {
  color: var(--md-on-surface-variant);
  margin: 0;
  font-size: 0.875rem;
}

/* Links */
a {
  color: var(--md-primary);
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}

/* Code Blocks */
code {
  font-family: var(--md-font-family-mono);
  background-color: var(--md-surface-variant);
  color: var(--md-on-surface-variant);
  padding: 2px 6px;
  border-radius: var(--md-radius-xs);
  font-size: 0.875rem;
}

pre {
  background-color: var(--md-surface-variant);
  color: var(--md-on-surface-variant);
  padding: var(--md-spacing-md);
  border-radius: var(--md-radius-sm);
  overflow-x: auto;
  font-family: var(--md-font-family-mono);
  font-size: 0.875rem;
  line-height: 1.4;
}

pre code {
  background: none;
  padding: 0;
}

/* Lists */
ul, ol {
  padding-left: var(--md-spacing-lg);
}

li {
  margin-bottom: var(--md-spacing-xs);
}

/* Tables */
table {
  width: 100%;
  border-collapse: collapse;
  margin: var(--md-spacing-lg) 0;
  background-color: var(--md-surface);
  border-radius: var(--md-radius-sm);
  overflow: hidden;
  box-shadow: var(--md-elevation-1);
}

th, td {
  padding: var(--md-spacing-md);
  text-align: left;
  border-bottom: 1px solid var(--md-outline-variant);
}

th {
  background-color: var(--md-surface-variant);
  color: var(--md-on-surface-variant);
  font-weight: 500;
}

/* Blockquotes */
blockquote {
  border-left: 4px solid var(--md-primary);
  background-color: var(--md-primary-container);
  color: var(--md-on-primary-container);
  padding: var(--md-spacing-md);
  margin: var(--md-spacing-lg) 0;
  border-radius: 0 var(--md-radius-sm) var(--md-radius-sm) 0;
}

/* Horizontal Rule */
hr {
  border: none;
  height: 1px;
  background-color: var(--md-outline-variant);
  margin: var(--md-spacing-xl) 0;
}

/* Responsive Design */
@media (max-width: 768px) {
  body {
    padding: var(--md-spacing-sm);
  }
  
  .hero-section {
    padding: var(--md-spacing-lg) var(--md-spacing-md);
  }
  
  .hero-title {
    font-size: 2rem;
  }
  
  .hero-actions {
    flex-direction: column;
    align-items: center;
  }
  
  .btn {
    width: 100%;
    max-width: 200px;
    justify-content: center;
  }
  
  .navigation-grid {
    grid-template-columns: 1fr;
    gap: var(--md-spacing-md);
  }
}

/* Utility Classes */
.text-center { text-align: center; }
.text-left { text-align: left; }
.text-right { text-align: right; }

.mt-sm { margin-top: var(--md-spacing-sm); }
.mt-md { margin-top: var(--md-spacing-md); }
.mt-lg { margin-top: var(--md-spacing-lg); }
.mt-xl { margin-top: var(--md-spacing-xl); }

.mb-sm { margin-bottom: var(--md-spacing-sm); }
.mb-md { margin-bottom: var(--md-spacing-md); }
.mb-lg { margin-bottom: var(--md-spacing-lg); }
.mb-xl { margin-bottom: var(--md-spacing-xl); }

.p-sm { padding: var(--md-spacing-sm); }
.p-md { padding: var(--md-spacing-md); }
.p-lg { padding: var(--md-spacing-lg); }
.p-xl { padding: var(--md-spacing-xl); }
```

## Usage Instructions

To apply these styles to your wiki pages, you can either:

1. **Include in individual pages**: Add the CSS within `<style>` tags at the top of each markdown file
2. **Use as reference**: Copy specific style rules as needed for individual pages
3. **GitHub Wiki Styling**: Some GitHub wikis support custom CSS through repository settings

## Style Components

The CSS includes:
- **Material Design 3 color system** with CSS custom properties
- **Typography scale** following Material Design guidelines
- **Component styles** for buttons, cards, and navigation elements
- **Responsive design** with mobile-first approach
- **Utility classes** for common spacing and alignment needs

## Customization

You can customize the theme by modifying the CSS custom properties in the `:root` selector. The color palette follows Material Design 3 specifications but can be adjusted to match your brand colors.