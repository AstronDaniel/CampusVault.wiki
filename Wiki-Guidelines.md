# Wiki Guidelines

This page provides guidelines for maintaining and contributing to the CampusVault wiki.

## Content Organization

### Directory Structure
The wiki follows a hierarchical structure with four main sections:

1. **User Documentation** - End-user guides and tutorials
2. **Developer Documentation** - Technical documentation for contributors
3. **Project Information** - About the project, roadmap, and media
4. **Community Resources** - Support, FAQ, and community guidelines

### Page Naming Conventions
- Use descriptive, kebab-case names for pages (e.g., `Getting-Started`, `API-Documentation`)
- Organize related pages in logical groups using forward slashes (e.g., `User-Documentation/Getting-Started`)
- Keep page names concise but descriptive

## Styling Guidelines

### Using Custom Styles
The wiki includes a comprehensive Material Design 3 styling system. Key components include:

#### Hero Sections
```html
<div class="hero-section">
  <div class="hero-content">
    <h1 class="hero-title">Page Title</h1>
    <p class="hero-subtitle">Brief description</p>
  </div>
</div>
```

#### Navigation Cards
```html
<div class="navigation-grid">
  <div class="nav-card">
    <div class="nav-icon">📚</div>
    <h3><a href="link">Title</a></h3>
    <p>Description</p>
  </div>
</div>
```

#### Buttons
```html
<a href="link" class="btn btn-primary">Primary Action</a>
<a href="link" class="btn btn-secondary">Secondary Action</a>
```

### Color Palette
The wiki uses Material Design 3 colors:
- **Primary**: #6750A4 (Purple)
- **Secondary**: #625B71 (Gray-Purple)
- **Tertiary**: #7D5260 (Mauve)
- **Surface**: #FFFBFE (Light background)

## Content Standards

### Writing Style
- Use clear, concise language
- Write in active voice when possible
- Include code examples for technical content
- Add screenshots and visual aids where helpful
- Keep paragraphs short and scannable

### Markdown Best Practices
- Use proper heading hierarchy (H1 for page title, H2 for main sections, etc.)
- Include table of contents for longer pages
- Use code blocks with language specification for syntax highlighting
- Add alt text for images
- Use consistent formatting for links and references

### Page Structure
Each page should include:
1. **Clear title** (H1)
2. **Brief introduction** explaining the page purpose
3. **Table of contents** (for longer pages)
4. **Main content** organized with proper headings
5. **Navigation links** to related pages
6. **Footer** with consistent styling

## Navigation Guidelines

### Cross-References
- Link to related pages within content
- Use descriptive link text (avoid "click here")
- Include "What's Next" suggestions at the end of pages
- Maintain consistent navigation patterns

### Breadcrumbs
Include navigation breadcrumbs at the bottom of pages:
```markdown
---
[← Parent Section](Parent-Page) | [Back to Home](Home) | [Next Section →](Next-Page)
```

## Media Guidelines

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