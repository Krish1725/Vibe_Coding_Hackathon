# Product Requirements Document (PRD)

## Project Title
Personalized Portfolio & Interactive Research Website

## Base Repository
Academic Pages (Jekyll / GitHub Pages)

## Document Version
1.0

## Status
Approved for Implementation

---

## 1. Purpose

The purpose of this document is to define the functional, technical, and non-functional requirements for modifying the existing Academic Pages website into a highly personalized, accessible, and interaction-driven portfolio website.

The resulting website must:
- Preserve the static-site architecture and GitHub Pages compatibility
- Demonstrate strong personal branding and narrative clarity
- Provide inclusive, accessible content consumption
- Showcase research and UX work through interactive experiences

---

## 2. Goals and Objectives

### Primary Goals
- Replace the default Academic Pages visual identity with a custom theme
- Establish a strong first impression through a personalized hero landing page
- Deliver curriculum vitae content in multiple accessible formats
- Present academic papers and UX projects as interactive artifacts

### Success Metrics
- Successful local and GitHub Pages builds with no errors
- Clear visual distinction from the default Academic Pages theme
- WCAG 2.1 AA–compliant content
- Interactive content that degrades gracefully when JavaScript is unavailable

---

## 3. Scope

### In Scope
1. Custom Theme Creation  
2. Personalized Hero Landing Page  
3. Accessible CV (Tri-Modal Consumption)  
4. Interactive Paper / Interactive UX Portfolio Page  

### Out of Scope
- Backend services or databases
- User authentication
- Paid or proprietary libraries
- Dynamic server-side rendering

---

## 4. User Personas

### 4.1 Academic Reviewer / Hiring Committee
- Needs quick credibility assessment
- Prioritizes CV clarity and publication access
- Often prints or downloads materials

### 4.2 Industry Recruiter / UX Lead
- Evaluates storytelling, visual polish, and interaction quality
- Interested in applied thinking and process documentation

### 4.3 General Visitor / Peer Researcher
- Explores content casually
- Often uses mobile devices
- Expects accessibility and ease of navigation

---

## 5. Functional Requirements

### 5.1 Custom Theme Creation

#### Objective
Create a bespoke visual identity while preserving Academic Pages’ structural integrity.

#### Requirements
- Override default styles using custom SCSS files
- Define custom typography, spacing, and color system
- Support light and dark display modes (CSS-based)
- Preserve all existing Markdown rendering behavior
- Maintain compatibility with existing layouts and includes

#### Constraints
- No external CSS frameworks
- No modification of core theme files unless unavoidable
- Performance equivalent to baseline theme

#### Acceptance Criteria
- Theme builds without errors
- Visual identity is clearly differentiated from default template
- Contrast ratios meet WCAG 2.1 AA standards

---

### 5.2 Personalized Hero Landing Page

#### Objective
Transform the homepage into a high-impact personal introduction.

#### Requirements
- Replace default homepage with a hero-style layout
- Include:
  - Name and professional descriptor
  - Concise positioning statement
  - Primary calls to action (e.g., CV, Work)
- Fully responsive layout
- Editable content via Markdown or YAML front matter

#### Constraints
- No JavaScript dependency for critical content
- Single H1 per page for SEO correctness

#### Acceptance Criteria
- Identity and purpose are clear within one screen view
- CTAs route correctly to internal pages
- Layout adapts correctly across screen sizes

---

### 5.3 Accessible CV (Tri-Modal Consumption)

#### Objective
Provide curriculum vitae content in three synchronized formats to maximize accessibility and usability.

#### Modes

**1. Web CV**
- Structured HTML page
- Optimized for readability and scanning
- Screen-reader compatible

**2. Downloadable PDF**
- Linked from the CV page
- Stored in the `/files/` directory
- Print-optimized

**3. Interactive CV**
- Progressive disclosure (expand/collapse sections)
- Optional timeline or filter interactions
- Lightweight JavaScript only

#### Requirements
- Single source of truth for CV data (Markdown or YAML)
- Clear UI for switching or accessing modes
- Print-friendly styling for the web CV

#### Accessibility Requirements
- Semantic HTML structure
- Keyboard navigation support
- ARIA labels for interactive elements

#### Acceptance Criteria
- No information loss between CV modes
- Screen-reader audit passes for web CV
- PDF download accessible in one click

---

### 5.4 Interactive Paper | Interactive UX Portfolio Page

#### Objective
Present research papers and UX projects as interactive, exploratory experiences.

#### Requirements
- Dedicated page template for interactive content
- Support for:
  - Scroll-based narrative sections
  - Expandable methodology and findings
  - Interactive charts or figures (e.g., Plotly)
- Markdown-first authoring
- Static fallback for non-JavaScript environments

#### Constraints
- Must work within existing JS build pipeline
- Must remain compatible with GitHub Pages
- No reliance on external APIs

#### Acceptance Criteria
- Interactive elements load without blocking content
- Page remains readable when JavaScript is disabled
- Content is citable and archivally stable

---

## 6. Technical Architecture

### Stack
- Jekyll (static site generator)
- GitHub Pages hosting
- SCSS for styling
- Vanilla JavaScript
- npm-based JS bundling
- Optional Docker-based local development

### Constraints
- Static-site only
- No server-side logic
- Repository structure must remain compatible with upstream Academic Pages updates

---

## 7. Non-Functional Requirements

- Accessibility: WCAG 2.1 AA compliance
- Performance: No significant increase in load time
- Maintainability: Clear separation of custom and core files
- Portability: Site must build locally and on GitHub Pages

---

## 8. Risks and Mitigations

| Risk | Mitigation |
|----|----|
| Merge conflicts with upstream template | Isolate custom files |
| Accessibility regressions | Manual audits per feature |
| Overuse of JavaScript | Progressive enhancement |
| Template updates breaking custom features | Avoid core file edits |

---

## 9. Deliverables

- Custom SCSS theme files
- New homepage layout
- CV data source and tri-modal presentation
- Interactive paper / UX project template
- Updated documentation for content authorship

---

## 10. Approval

This PRD is considered approved once all listed acceptance criteria are met and the site builds successfully in both local and GitHub Pages environments.

---
