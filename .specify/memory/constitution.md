<!--
Sync Impact Report
Version change: None (initial creation) -> 1.0.0
Modified principles:
  - Added "Spec-driven and Reproducible Development"
  - Added "Technical Accuracy"
  - Added "Clarity for Developers and Students"
  - Added "Grounded AI Responses"
  - Added "Complete, Runnable, and Documented Code"
  - Added "Alignment with Official SDK Documentation"
Added sections:
  - Key Standards, Tooling, and Project Constraints
  - Project Success Criteria
Removed sections: None
Templates requiring updates:
  - .specify/templates/plan-template.md: ⚠ pending
  - .specify/templates/spec-template.md: ⚠ pending
  - .specify/templates/tasks-template.md: ⚠ pending
  - .specify/templates/commands/*.md: ⚠ pending
Follow-up TODOs: None
-->
# AI-Driven Technical Book with Embedded RAG Chatbot Constitution

## Core Principles

### I. Spec-driven and Reproducible Development
All development must adhere to the principles of Spec-Driven Development (SDD) to ensure clarity, consistency, and reproducibility. The project structure and workflows must facilitate independent verification and easy replication of results.

### II. Technical Accuracy
All generated content, code, and configurations must be technically accurate and verifiable. There shall be no hallucinated APIs, configurations, or explanations. Rely strictly on official documentation and established best practices.

### III. Clarity for Developers and Students
The technical book and its associated codebase must be clear, concise, and easy to understand for both experienced developers and students. Explanations should be comprehensive, code well-documented, and the overall learning curve minimized.

### IV. Grounded AI Responses
All AI-generated responses within the embedded RAG chatbot must be strictly grounded in the indexed content of the technical book. Answers must be context-bound and avoid speculative or external information. Selected-text Q&A must exclusively use user-highlighted text.

### V. Complete, Runnable, and Documented Code
All code included in the project must be complete, runnable, and thoroughly documented. This includes inline comments, docstrings, and clear examples to facilitate understanding and maintenance.

### VI. Alignment with Official SDK Documentation
All explanations and code examples related to SDKs (e.g., OpenAI, ChatKit) must align with their official documentation. Any deviations or specific implementations must be clearly justified and explained.

## Key Standards, Tooling, and Project Constraints

### Key Standards:
*   The book is to be written using Docusaurus and Spec-Kit Plus.
*   AI-assisted development will be primarily conducted via Claude Code.
*   All explanations must align with official SDK documentation.
*   RAG answers must rely strictly on indexed book content.
*   Selected-text Q&A must use only user-highlighted text.

### Tooling Constraints:
*   Deployment: GitHub Pages
*   Backend: FastAPI
*   LLM: OpenAI Agents / ChatKit SDK
*   Vector DB: Qdrant Cloud (Free Tier)
*   Relational DB: Neon Serverless Postgres

### Project Constraints:
*   Only free-tier services are to be utilized.
*   The GitHub repository must remain clean, well-organized, and reproducible.
*   The embedded chatbot must be fully functional within the published book.

## Project Success Criteria

*   The technical book successfully builds and deploys to GitHub Pages.
*   The embedded RAG chatbot provides accurate and context-bound answers based on the book's content.
*   The entire project is reproducible and extensible, allowing for easy setup and future enhancements.

## Governance

This Constitution serves as the foundational document for the project, superseding all other practices. Amendments require thorough documentation, approval, and a clear migration plan. Compliance with these principles must be verified during all pull requests and code reviews. Architectural decisions of significant impact must be documented via Architectural Decision Records (ADRs).

**Version**: 1.0.0 | **Ratified**: 2025-12-18 | **Last Amended**: 2025-12-18