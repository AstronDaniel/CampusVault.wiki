# Custom Styles

This page contains the custom CSS styling for the CampusVault wiki, implementing Material Design 3 theming.

```css
/* Material Design 3 Color Palette */
:root {
  /* Primary Colors */
  --md-primary: #6750A4;
  --md-on-primary: #FFFFFF;
  --md-primary-container: #EADDFF;
  --md-on-primary-container: #21005D;
  
  /* Secondary Colors */
  --md-secondary: #625B71;
  --md-on-secondary: #FFFFFF;
  --md-secondary-container: #E8DEF8;
  --md-on-secondary-container: #1D192B;
  
  /* Tertiary Colors */
  --md-tertiary: #7D5260;
  --md-on-tertiary: #FFFFFF;
  --md-tertiary-container: #FFD8E4;
  --md-on-tertiary-container: #31111D;
  
  /* Surface Colors */
  --md-surface: #FFFBFE;
  --md-on-surface: #1C1B1F;
  --md-surface-variant: #E7E0EC;
  --md-on-surface-variant: #49454F;
  
  /* Background Colors */
  --md-background: #FFFBFE;
  --md-on-background: #1C1B1F;
  
  /* Error Colors */
  --md-error: #BA1A1A;
  --md-on-error: #FFFFFF;
  --md-error-container: #FFDAD6;
  --md-on-error-container: #410002;
  
  /* Outline Colors */
  --md-outline: #79747E;
  --md-outline-variant: #CAC4D0;
  
  /* Shadow and Elevation */
  --md-shadow: #000000;
  --md-elevation-1: 0px 1px 2px 0px rgba(0, 0, 0, 0.3), 0px 1px 3px 1px rgba(0, 0, 0, 0.15);
  --md-elevation-2: 0px 1px 2px 0px rgba(0, 0, 0, 0.3), 0px 2px 6px 2px rgba(0, 0, 0, 0.15);
  --md-elevation-3: 0px 1px 3px 0px rgba(0, 0, 0, 0.3), 0px 4px 8px 3px rgba(0, 0, 0, 0.15);
  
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