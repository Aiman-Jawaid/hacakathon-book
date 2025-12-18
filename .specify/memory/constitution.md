<!--
Sync Impact Report:
- Version change: N/A -> 1.0.0
- Modified principles: N/A (initial creation)
- Added sections: All principles and sections as specified
- Removed sections: None (initial creation)
- Templates requiring updates: ✅ updated (initial constitution)
- Follow-up TODOs: None
-->
# AI-Native Technical Book with Embedded RAG Chatbot Constitution

## Core Principles

### Accuracy and Source-Grounded Content
All content must be factually accurate and grounded in verified sources; RAG responses must be strictly based on indexed book content with explicit refusal when context is insufficient; No hallucinated or external knowledge allowed.

### Clear, Instructional Writing for Technical Learners
Content must be structured with progressive difficulty, clear learning objectives, runnable code examples with explanations, and avoid unexplained jargon; Documentation must be accessible to the target audience.

### Spec-First, AI-Native Development
All development follows the Spec-Kit Plus methodology with detailed specifications before implementation; Claude Code tools are leveraged for AI-assisted development; Deterministic, reproducible behavior is required.

### Technical Standards Compliance
Architecture must follow specified technology stack: Docusaurus for book, FastAPI backend, OpenAI Agents for AI, Qdrant Cloud for vector DB, Neon Serverless Postgres for relational DB; Embeddings generated only from book content.

### Security and Operations
Secrets must be managed via environment variables only; Infrastructure must be compatible with free-tier services; Basic error handling and rate limiting are required for all services.

### Quality and Maintainability
Code must be clean, modular, and maintainable with clear separation of concerns; All changes must pass quality gates including successful builds, accurate responses, and clean code practices.

## RAG Constraints and Content Standards
RAG responses must support full-book and user-selected-text QA; Content must follow structured chapters with learning objectives and progressive difficulty; Code examples must be runnable with clear explanations.

## Development Workflow and Quality Gates
Docusaurus build and deployment must succeed; Chatbot responses must be accurate and context-respecting; All changes must demonstrate AI-native, spec-driven workflow; Clean, modular, maintainable codebase required.

## Governance
Constitution supersedes all other practices; All implementations must comply with specified technical stack and constraints; Changes require verification of successful Docusaurus build, accurate chatbot responses, and adherence to RAG constraints; Quality gates must be passed before deployment.

**Version**: 1.0.0 | **Ratified**: 2025-12-17 | **Last Amended**: 2025-12-17
