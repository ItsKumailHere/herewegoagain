---

description: "Regenerated task list for solo, content-first textbook project"
---

# Tasks: Spec-Driven Textbook for Physical AI & Humanoid Robotics

**Input**: Design documents from `/specs/001-textbook-physical-ai/`
**Prerequisites**: plan.md (required), spec.md (required for requirements)

## Section A: Setup

- [x] T001 Initialize Docusaurus project with classic template using instructions and latest version fetched from context7 MCP server tools: get-library-docs and get-library-id.
- [x] T002 Configure docusaurus.config.ts using guidance from context7 MCP server tools: get-library-docs and get-library-id.
- [x] T003 Set up initial sidebar navigation in sidebars.ts using documentation from context7 MCP server tools: get-library-docs and get-library-id.
- [ ] T004 Set up initial sidebar navigation in sidebars.ts

## Section B: Content Structure

- [x] T005 Create docs/ directory with initial content placeholders
- [x] T006 Create chapter-1-basics directory with index.md, following structure recommended by context7 MCP documentation tools: get-library-docs and get-library-id
- [x] T007 Create chapter-2-physical-ai directory with index.md
- [x] T008 Create chapter-3-humanoid-robotics directory with index.md
- [x] T009 Create chapter-4-control-systems directory with index.md
- [x] T010 Create chapter-5-advanced-topics directory with index.md

## Section C: Content Standards

- [x] T011 Create content standards documentation in docs/contributing/content-standards.md
- [x] T012 Create content template in docs/templates/chapter-template.md
- [x] T013 Create content guidelines in docs/contributing/how-to-write-content.md

## Section D: Content Generation

- [x] T014 Create central content overview in content.md
- [x] T015 Use textbook-content-writer subagent to generate markdown content only for chapter 1 index.md, strictly following chapter-template.md and content.md. Do not create new files or folders.
- [x] T016 Use textbook-content-writer subagent to generate markdown content only for chapter 2 index.md, strictly following chapter-template.md and content.md. Do not create new files or folders.
- [x] T017 Use textbook-content-writer subagent to generate markdown content only for chapter 3 index.md, strictly following chapter-template.md and content.md. Do not create new files or folders.
- [x] T018 Use textbook-content-writer subagent to generate markdown content only for chapter 4 index.md, strictly following chapter-template.md and content.md. Do not create new files or folders.
- [x] T019 Use textbook-content-writer subagent to generate markdown content only for chapter 5 index.md, strictly following chapter-template.md and content.md. Do not create new files or folders.

## Section E: Integration & Deployment

- [x] T020 Update sidebar navigation to include all chapters and sections
- [x] T021 Verify default Docusaurus theme without customization
- [x] T022 Test local build to ensure all content renders correctly
- [x] T023 Configure GitHub Pages deployment settings
- [x] T024 Deploy textbook to GitHub Pages