# AGENTS.md

## Overview

This document tracks significant changes and improvements made to the git-scm.com repository through AI-assisted development sessions.

## Recent Changes

### October 14, 2025 - Initial Project Setup

**Commit:** `b2c8bb3` - "Test: added developer note for integration"

This commit represents the initial project setup for the Git homepage website (git-scm.com). The following major components were added:

#### Core Infrastructure
- **Hugo Site Structure**: Complete Hugo static site generator setup with layouts, content, and assets
- **GitHub Actions Workflows**: CI/CD pipelines for automated deployment and content updates
  - Continuous integration workflow
  - Deployment to GitHub Pages
  - Playwright testing
  - Automated book content updates
  - Download data updates
  - Git version and manual page updates
  - Translated manual page updates

#### Content & Documentation
- **Website Content**: Full content structure including:
  - About pages (branching, merging, distributed, staging area, trademark)
  - Downloads pages (Linux, Mac, Windows, GUI clients)
  - Learning resources and videos
  - Community pages
  - Cheat sheets
  - Search functionality
- **ProGit Book**: External book content structure (multiple language translations)
- **Manual Pages**: Git command documentation and reference materials
- **Data Files**: GUI client listings, book structure, documentation categories

#### Development Setup
- **Build Tools**: 
  - Ruby dependencies (Gemfile, Gemfile.lock)
  - Asset pipeline (SASS/SCSS stylesheets)
  - JavaScript application code
- **Configuration Files**:
  - `.ruby-version` for Ruby version management
  - `.gitignore` for version control
  - `CNAME` for custom domain
  - `ARCHITECTURE.md` for project architecture documentation
  
#### Styling & Assets
- Comprehensive SASS/SCSS stylesheet organization:
  - Layout and typography
  - Component styles (forms, lists, sidebar)
  - Page-specific styles (front-page, downloads, book, reference)
  - Dark mode support
  - Print styles
  - Responsive design mixins

#### Testing & Quality
- Issue templates for bug reports and feature requests
- Pull request template
- Playwright test configuration

## Purpose

The git-scm.com website serves as:
1. The official landing page for Git
2. Primary documentation source for Git commands
3. Distribution point for Git downloads across platforms
4. Host for the ProGit book in multiple languages
5. Showcase for Git GUI clients and tools

## Technical Stack

- **Static Site Generator**: Hugo (extended version)
- **Styling**: SASS/SCSS
- **Search**: Pagefind (client-side search)
- **Testing**: Playwright
- **CI/CD**: GitHub Actions
- **Hosting**: GitHub Pages

## Development Notes

- The project uses sparse checkout recommendations for faster development
- Local development requires Hugo extended v0.128.0 or later
- Windows development requires WSL due to filesystem limitations with certain URL characters
- Ruby is required for manual page and book content updates

## Future Considerations

This initial setup provides a solid foundation for:
- Regular content updates via automated workflows
- Community contributions through GitHub
- Multi-language support for documentation
- Automated testing and deployment
- GUI client showcase maintenance

---

*Last Updated: October 14, 2025*
*Maintained by: AI Agent Sessions*
