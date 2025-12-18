---
id: 1
title: Create Initial Constitution
stage: constitution
date: 2025-12-17
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: master
user: tanze
command: /sp.constitution
labels: [constitution,spec-first,ai-native,rag,technical-book]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
tests:
 - none
---

## Prompt

```text
Project: AI-Native Technical Book with Embedded RAG Chatbot

Goal:
Author and deploy a Docusaurus-based technical book using Claude Code and Spec-Kit Plus, published on GitHub Pages, with an embedded Retrieval-Augmented Generation (RAG) chatbot that answers questions strictly from the book content, including user-selected text.

Core Principles:
- Accuracy and source-grounded content
- Clear, instructional writing for a technical learner audience
- Spec-first, AI-native development
- Deterministic, reproducible behavior

Content Standards:
- Structured chapters with learning objectives
- Progressive difficulty
- Runnable, well-commented code examples
- Clear explanations; no unexplained jargon

Technical Standards:
- Book: Docusaurus (Markdown/MDX), GitHub Pages
- Backend: FastAPI
- AI: OpenAI Agents/ChatKit SDKs
- Vector DB: Qdrant Cloud (Free Tier)
- Relational DB: Neon Serverless Postgres
- Embeddings generated only from book content

RAG Constraints:
- Answers must be grounded strictly in indexed book text
- Support full-book and user-selected-text QA
- Explicit refusal when context is insufficient
- No external or hallucinated knowledge

Security & Ops:
- Secrets via environment variables only
- Free-tier–compatible infrastructure
- Basic error handling and rate limiting

Quality Gates:
- Successful Docusaurus build and deployment
- Accurate, context-respecting chatbot responses
- Clean, modular, maintainable codebase

Success Criteria:
- Publicly accessible book with embedded chatbot
- Verified RAG grounding and context control
- Clear demonstration of AI-native, spec-driven workflow
```
You **MUST** consider the user input before proceeding (if not empty).

## Response snapshot

Created initial project constitution for the AI-Native Technical Book with Embedded RAG Chatbot project, incorporating all specified principles and requirements. The constitution includes:

- Core Principles: Accuracy and Source-Grounded Content, Clear Instructional Writing, Spec-First AI-Native Development, Technical Standards Compliance, Security and Operations, Quality and Maintainability
- Additional Sections: RAG Constraints and Content Standards, Development Workflow and Quality Gates
- Governance rules aligned with the project's requirements
- Version 1.0.0 with ratification date of 2025-12-17

## Outcome

- ✅ Impact: Created foundational project constitution document that establishes guiding principles for the AI-native technical book project
- 🧪 Tests: none
- 📁 Files: Updated .specify/memory/constitution.md with project-specific principles
- 🔁 Next prompts: Proceed with creating spec document based on constitution
- 🧠 Reflection: Constitution successfully captures all key requirements from user input with appropriate structure and governance

## Evaluation notes (flywheel)

- Failure modes observed: none
- Graders run and results (PASS/FAIL): PASS - All principles properly incorporated
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Create project specification based on this constitution