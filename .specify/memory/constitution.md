<!--
Sync Impact Report:
- Version change: 1.0.0 → 1.0.0 (initial constitution for project)
- Added sections: [SPEC-DRIVEN DEVELOPMENT, RAG CHATBOT INTEGRATION, DCOUSAURUS DEPLOYMENT, AI COLLABORATION PROTOCOLS, CODE QUALITY STANDARDS, SECURITY & PERFORMANCE]
- Templates requiring updates: None (initial creation)
- Follow-up TODOs: None
-->
# Hackathon Book Project Constitution

## Core Principles

### Spec-Driven Development Approach
The development process must follow the Spec-Driven methodology using Spec-Kit Plus. All features must begin with a specification in the `specs/` directory before implementation. This ensures clear requirements, testable outcomes, and reproducible development processes. Each feature follows the workflow: `/sp.specify` → `/sp.plan` → `/sp.tasks` → `/sp.implement`

### RAG Chatbot Integration First
Every architectural decision must prioritize the integration of the Retrieval-Augmented Generation (RAG) chatbot. The chatbot must be designed as a core component from the start, not an afterthought. This includes planning for Qdrant vector storage, OpenAI integration, FastAPI backend, and Neon Postgres database from initial design phases.

### Docusaurus Deployment Standard
The book content must be created in Docusaurus markdown format and deployed to GitHub Pages. All content and feature development must align with Docusaurus standards and requirements to ensure seamless deployment and optimal user experience on the public platform.

### AI Collaboration Protocols
All implementation must leverage AI-assisted development tools and structured prompts. Every significant implementation session must be logged as a Prompt History Record (PHR) in `history/prompts/`, capturing the successful prompts and approaches used with AI coding tools.

### Code Quality Imperative
All code must follow PEP 8 standards, include type hints where applicable, and maintain 100% test coverage for critical components. Code must be modular, well-documented, and include comprehensive tests to ensure stability and maintainability throughout the project lifecycle.

### Security & Performance Standards
Security and performance requirements must be enforced from the initial development phase. Authentication must be implemented where needed using JWT, secrets must be stored in environment variables, and RAG queries must be protected from injection attacks. Chatbot responses must be delivered within 5 seconds.

## Development Standards

### Technology Stack Requirements
The project must utilize the specified technology stack: OpenAI Agents/ChatKit SDKs for the chatbot, FastAPI for the backend, Neon Serverless Postgres for the database, and Qdrant Cloud Free Tier for vector storage. All architectural decisions must align with these core technologies.

### Documentation & History Requirements
Every feature must have specifications in `specs/`, Architectural Decision Records (ADRs) in `history/adr/`, and PHRs in `history/prompts/`. Documentation must be comprehensive, clear, and maintained throughout the development process.

### Quality Gates & Validation
Manual testing must confirm no critical bugs, automated tests must pass before merging, and chatbot accuracy must exceed 90% for general book questions. The chatbot must handle selected-text queries without hallucination.

## Development Workflow

### Git Workflow & Commit Standards
Use Git with meaningful commits following conventional commit format. Project structure follows Spec-Kit Plus: `specs/`, `history/`, etc. Each commit should represent a logical unit of work with a clear message describing the change.

### Feature Implementation Process
Features must be developed using the Spec-Driven approach: specification → planning → task creation → implementation. Each step must be properly documented in the appropriate directories, with successful AI interactions captured as PHRs.

### Intelligence Accumulation
After successful implementations, capture reusable intelligence as skills, subagents, or tools. At minimum, create 3 ADRs, 5 PHRs, and 1 reusable component during the project lifecycle to ensure knowledge preservation for future sessions.

## Governance
All development must comply with this constitution, which supersedes other practices. Amendments require documentation in the history/adr/ directory with proper approval. Code reviews must verify constitution compliance before merging. The constitution ensures consistent development practices throughout the hackathon project.

**Version**: 1.0.0 | **Ratified**: 2025-06-13 | **Last Amended**: 2025-12-16
