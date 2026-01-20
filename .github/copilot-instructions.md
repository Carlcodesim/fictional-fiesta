# AI Coding Instructions - Landing Page

## Project Overview

This is a **Portfolio Landing Page** showcasing completed projects with three core files:
- **index.html** - Navigation header + project sections
- **style.css** - Visual styling with gradient backgrounds and flex layouts
- **script.js** - Reserved for navigation and interactivity

**Purpose**: Central hub to navigate and display all completed projects. Each section represents a project category or individual project with description, links, and visuals.

## Architecture & Key Patterns

### Document Structure
- HTML follows semantic structure: `<header>` → `<main>` → `<footer>`
- Classes use PascalCase with hyphens: `.Fondo`, `.Primer-proyecto`
- The primary title (#titulo-principal) uses inline styles; future styling should move to CSS

### Styling Conventions
- Gradient backgrounds use linear-gradient with RGB color values
- Flexbox is the primary layout tool (`display: flex; justify-content: center`)
- Color scheme: blues, purples, darks (see style.css gradient)
- Border radius (10px) preferred for modern rounded corners

### JavaScript Usage
- script.js should handle:
  - Navigation links (smooth scroll to project sections)
  - Section highlighting based on scroll position
  - Optional: filter/toggle between project categories

## Development Workflows

### Local Testing
No build system configured. Test locally by:
```
1. Open index.html directly in browser
2. Use browser DevTools (F12) for debugging CSS and JS
```

### Adding Features
- Update index.html structure
- Add corresponding CSS classes to style.css
- Add event listeners to script.js for interactivity

## Common Task Patterns

**Adding New Projects**: 
1. Create new `<section id="project-name">` in main
2. Add `<li><a href="#project-name">Project Name</a></li>` to nav
3. Structure projects with consistent card/container classes
4. Apply `.Primer-proyecto` pattern or similar flex layout

**Styling**: Add to style.css, not inline attributes. Move inline styles from #titulo-principal to a CSS class.

**Navigation**: Each nav link should target a section ID with smooth scroll behavior via script.js

## File Locations & Key Elements

- **Header styling**: inline styles on #titulo-principal (candidate for refactoring)
- **Gradient definition**: `.Fondo` class in style.css
- **Portfolio design**: Each project section is self-contained with its own styling/layout
- **No external dependencies** - vanilla HTML/CSS/JS only
- **No build tools** - keep it simple
- **Styling first approach**: Visual consistency is priority (dark blues/purples gradient theme)
- **Navigation priority**: Ensure all nav links work and sections are easily discoverable
- **Reusable patterns**: Use `.Primer-proyecto` and similar flex containers for consistent project cards
-** - expect many empty/placeholder elements
- **No external dependencies** - vanilla HTML/CSS/JS only
- **No build tools** - keep it simple
- **Styling first approach**: Visual consistency is priority (dark blues/purples gradient theme)
- **No version control patterns**: Keep file structure flat; no module system
