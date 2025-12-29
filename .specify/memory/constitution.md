<!--
Sync Impact Report:
- Version change: 1.0.0 → 1.1.0 (MINOR: New principles added for AI-native book platform)
- Modified principles: Added 6 specific principles for AI-native book platform
- Added sections: Specific technology stack and development workflow sections
- Removed sections: None
- Templates requiring updates:
  - .specify/templates/plan-template.md ⚠ pending
  - .specify/templates/spec-template.md ⚠ pending
  - .specify/templates/tasks-template.md ⚠ pending
- Follow-up TODOs: None
-->

# AI-native Book Platform Constitution

## Core Principles

### I. Spec-Driven Development (NON-NEGOTIABLE)
All implementation must be preceded by detailed specifications; No code implementation without approved spec; Every feature, bug fix, and enhancement must have a corresponding specification document that includes acceptance criteria and test scenarios.

### II. Single Source of Truth
Maintain unified canonical content for books, RAG data, personalization profiles, and translations; All derived content (personalized, translated) must be generated from the canonical source without mutation; Clear versioning and traceability from canonical to derived content.

### III. Retrieval-Grounded AI (NO HALLUCINATIONS)
All AI responses must be grounded in retrieved content from the book or selected text; No AI-generated content without explicit retrieval references; Every response must be traceable to specific chapters or text segments in the source material.

### IV. Modular Reusable Intelligence
Claude Code Subagents required for all intelligence operations (chapter authoring, RAG synthesis, personalization, translation); Agent skills must be reusable, composable, and independently testable; Intelligence modules must follow standardized interfaces for interchangeability.

### V. User-Centric Personalization and Accessibility
Personalization available only to authenticated users based on collected background profiles; Adaptations must preserve original meaning and structure of content; All features must maintain accessibility standards for diverse user needs.

### VI. Production-Ready Cloud-Native Architecture
Architecture must be designed for cloud deployment with scalability, reliability, and maintainability; All services must be containerizable and follow 12-factor app principles; Monitoring, logging, and observability built into all components from the start.

## Technology Stack Requirements

Backend: FastAPI for RAG chatbot with OpenAI Agents/ChatKit SDKs
Vector Database: Qdrant Cloud (Free Tier) for document retrieval
Metadata Database: Neon Serverless Postgres for user profiles and content metadata
Frontend Framework: Docusaurus for book content delivery
Deployment: GitHub Pages for static content with backend API services
Authentication: Better-Auth (https://www.better-auth.com/) with software/hardware background collection
Content Format: Markdown/MDX with chapter metadata for structured content

## Development Workflow

All new features must begin with specification creation using Spec-Kit Plus
Authentication and user profiling required before personalization/translation features
Content personalization and translation triggered via chapter-level buttons
All RAG responses must be traceable to specific book chapters
Free-tier resource limits must be respected in all implementations
All specifications must be versioned and maintained as source of truth

## Governance

This constitution supersedes all other development practices and guidelines; All code reviews must verify compliance with these principles; Any architectural decisions that conflict with these principles require constitution amendment; Changes to core principles require explicit approval and documentation of rationale.

**Version**: 1.1.0 | **Ratified**: 2025-12-25 | **Last Amended**: 2025-12-25
