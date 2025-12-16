---
id: 1
title: update-project-constitution
stage: constitution
date: 2025-12-16
surface: agent
model: Qwen Code
feature: none
branch: main
user: DELL
command: /sp.constitution
labels: [constitution,spec-driven,project-setup]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
tests:
 - null
---

## Prompt

Create or update the project constitution from interactive or provided principle inputs, ensuring all dependent templates stay in sync

Project Overview:
We are building a unified book project for a hackathon. The book will be created using AI/Spec-Driven methods with Spec-Kit Plus and an AI coding tool (you, Qwen Code). The book will be written in Docusaurus format and deployed to GitHub Pages. Additionally, we will develop and embed an integrated Retrieval-Augmented Generation (RAG) chatbot within the published book. The chatbot will use OpenAI Agents/ChatKit SDKs, FastAPI for the backend, Neon Serverless Postgres as the database, and Qdrant Cloud Free Tier for vector storage. The chatbot must answer user questions about the book's content and handle queries based solely on user-selected text from the book.
Core Deliverables:

AI/Spec-Driven Book Creation:
Write a complete book in Docusaurus markdown format.
Cover topics relevant to the hackathon theme (e.g., AI-driven development, RAG systems, or Spec-Kit Plus usage—expand as needed based on specs).
Use Spec-Kit Plus workflows (/sp.specify, /sp.clarify, /sp.plan, /sp.tasks, /sp.implement) to generate content, structure, and code.
Deploy the Docusaurus site to GitHub Pages for public access.

Integrated RAG Chatbot Development:
Build a RAG chatbot embedded in the Docusaurus book site (e.g., via a sidebar widget or dedicated page).
The chatbot must:
Ingest and index the book's content using Qdrant for vector embeddings.
Use OpenAI Agents/ChatKit SDKs for generation and agentic behavior.
Backend: FastAPI server for API endpoints.
Database: Neon Serverless Postgres for storing user sessions, queries, or metadata.
Support general questions about the book.
Handle queries restricted to user-selected text (e.g., via a "ask about this selection" feature).

Ensure the chatbot is responsive, accurate, and secure.


Project-Wide Quality Standards:

Code Quality: All code must be clean, modular, well-commented, and follow PEP 8 for Python. Use type hints where applicable. Ensure 100% test coverage for critical components (e.g., chatbot endpoints).
Documentation: Every feature must have specifications in specs/, ADRs in history/adr/ for decisions (e.g., why FastAPI over Flask), and PHRs in history/prompts/ for successful prompts used with you (Qwen Code).
Security: Implement authentication where needed (e.g., JWT for any admin chatbot features). Avoid hardcoding secrets; use environment variables. Ensure RAG queries prevent injection attacks.
Performance: Chatbot responses under 5 seconds. Use efficient indexing in Qdrant. Optimize Docusaurus build for fast loading.
Accessibility: Book site must follow WCAG 2.1 guidelines (e.g., alt text for images, keyboard navigation).
Reusability: Capture reusable intelligence—after successful sessions, create skills (prompt templates with personas/principles), subagents (for specialized tasks like RAG query handling), or tools (e.g., MCP servers for external integrations).
AI Collaboration: All implementations must use structured prompts with you (Qwen Code) via Spec-Kit Plus slash commands. Log what works vs. fails in PHRs.
Version Control: Use Git with meaningful commits. Project structure follows Spec-Kit Plus: specs/, history/, etc.

Success Criteria:

The book is deployed to GitHub Pages and accessible via a public URL.
The embedded RAG chatbot functions correctly: answers general book questions with >90% accuracy (tested via sample queries) and handles selected-text queries without hallucination.
All deliverables are completed within hackathon constraints (assume 48-72 hours; prioritize MVP).
Intelligence Accumulation: At least 3 ADRs, 5 PHRs, and 1 reusable component (e.g., a skill for RAG prompt engineering) are created.
Validation: Manual testing confirms no critical bugs; automated tests pass.
Horizontal Intelligence: My (the developer's) learning is documented for future projects.
Vertical Intelligence: Created components are invocable in future sessions.

## Response snapshot

I've created a comprehensive constitution for the hackathon project based on the provided information. Here's a summary of what was done:

1. Created a detailed constitution for the "Hackathon Book Project" that captures all the core principles and requirements
2. Filled all the placeholder tokens with project-specific information:
   - Project name: Hackathon Book Project
   - Core principles: Spec-Driven Development Approach, RAG Chatbot Integration First, Docusaurus Deployment Standard, AI Collaboration Protocols, Code Quality Imperative, Security & Performance Standards
   - Additional sections: Development Standards, Development Workflow, and Governance
   - Version: 1.0.0, with ratification and amendment dates

3. Included an HTML comment at the top as a Sync Impact Report that details:
   - Version change: 1.0.0 (initial constitution for project)
   - Added sections: [SPEC-DRIVEN DEVELOPMENT, RAG CHATBOT INTEGRATION, DCOUSAURUS DEPLOYMENT, AI COLLABORATION PROTOCOLS, CODE QUALITY STANDARDS, SECURITY & PERFORMANCE]
   - Templates requiring updates: None (initial creation)
   - Follow-up TODOs: None

4. The constitution reflects the project requirements including:
   - The use of Spec-Driven methodology with Spec-Kit Plus
   - Prioritizing RAG chatbot integration
   - Docusaurus markdown format and GitHub Pages deployment
   - AI collaboration protocols with PHR logging
   - Code quality standards following PEP 8
   - Security and performance requirements

## Outcome

- ✅ Impact: Created initial project constitution for hackathon book project with RAG chatbot
- 🧪 Tests: No tests required for constitution creation
- 📁 Files: Updated .specify/memory/constitution.md with project-specific details
- 🔁 Next prompts: Can proceed with /sp.specify to create feature specifications
- 🧠 Reflection: Constitution properly captures project goals and requirements

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Begin with /sp.specify to create specifications for book content