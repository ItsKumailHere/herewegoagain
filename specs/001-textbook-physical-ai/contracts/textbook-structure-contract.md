# API Contract: Static Textbook Structure

## Purpose
This contract defines the structure, navigation, and content organization for the static textbook. While this is a static site with no server-side API, we define the interface contracts for content consumption and navigation.

## Content Structure Contract

### Chapter Structure
- **Path Pattern**: `/docs/chapter-{number}-{name}/index.md`
- **Required Fields**:
  - `title`: String - Display title of the chapter
  - `sidebar_label`: String - Label used in sidebar navigation
  - `description`: String - Brief description for SEO
  - `keywords`: Array<String> - Keywords for search functionality
  - `learning_outcomes`: Array<String> - What students will learn
  - `prerequisites`: Array<String> - Knowledge required before reading

### Section Structure
- **Path Pattern**: `/docs/chapter-{number}-{name}/{section-name}.md`
- **Required Fields**:
  - `title`: String - Display title of the section
  - `sidebar_label`: String - Label used in sidebar navigation
  - `description`: String - Brief description for SEO
  - `parent`: String - Reference to parent chapter

## Navigation Contract

### Sidebar Structure
The `sidebars.js` file must follow this structure:

```javascript
module.exports = {
  textbook: [
    {
      type: 'category',
      label: 'Chapter Title',
      items: [
        'chapter-{number}-{name}/index',
        'chapter-{number}-{name}/{section-name}',
        // ... additional sections
      ],
    },
    // ... additional chapters
  ],
};
```

### Navigation Links
All internal navigation must use Docusaurus's relative linking:
- Format: `[link text](../path/to/target.md)`
- All links must point to valid content files
- Cross-chapter links must respect the content hierarchy

## Content Interface Contract

### Frontmatter Schema
All content files must include valid frontmatter with the following schema:

```yaml
title: {type: string, required: true}
sidebar_label: {type: string, required: true}
description: {type: string, required: true}
keywords: {type: array, items: {type: string}, required: true}
authors: {type: array, items: {type: string}, required: false}
tags: {type: array, items: {type: string}, required: false}
```

### Content Organization
- Each chapter must have an `index.md` file as the entry point
- Sections within chapters should follow a logical sequence
- All content must be accessible through the navigation hierarchy
- Images must be stored in `static/img/` directory

## Build Process Contract

### Build Configuration
- Source directory: `docs/`
- Static assets: `static/`
- Output directory: `build/` (for local builds)
- Configuration file: `docusaurus.config.js`

### Build Requirements
- All internal links must resolve correctly
- All images must be accessible
- All cross-references must point to valid content
- Site must build without errors

## Deployment Contract

### GitHub Pages Deployment
- Branch: `gh-pages`
- Base URL: Set according to repository name
- Deployment trigger: `npm run deploy` command
- Validation: Site must be accessible at the configured URL

### Performance Requirements
- Initial page load time: Under 3 seconds
- Subsequent page loads: Under 1 second (with browser caching)
- Mobile responsiveness: All pages must be accessible on mobile devices
- Accessibility compliance: Must meet WCAG 2.1 AA standards

## Search Interface Contract

### Search Capabilities
- Search must index all content in the `docs/` directory
- Search results must include page titles and content snippets
- Search must be case-insensitive
- Search must return relevant results based on content and metadata

## Content Validation Contract

### Validation Requirements
- All content files must have valid frontmatter
- All image references must point to existing files
- All internal links must resolve to existing content
- Content must not exceed 1500 words per page without proper sectioning
- All code examples must be properly formatted with language identifiers