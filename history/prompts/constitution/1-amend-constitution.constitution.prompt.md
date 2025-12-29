---
id: 1
title: Amend Constitution
stage: constitution
date: 2025-12-25
surface: agent
model: Claude Sonnet 4.5
feature: none
branch: main
user: user
command: /sp.constitution
labels: ["constitution", "governance", "spec-driven"]
files:
  - .specify/memory/constitution.md
links:
  spec: null
  ticket: null
  adr: null
  pr: null
---

# Prompt History Record: Amend Constitution

## User Input

```
/sp.constitution

Project: AI-native book platform with embedded RAG intelligence

Core principles:
- Spec-driven development (no implementation without specs)
- Single source of truth for book, RAG, personalization, translation
- Retrieval-grounded AI (no hallucinations)
- Modular reusable intelligence via Claude Code Subagents
- User-centric personalization and accessibility
- Production-ready cloud-native architecture

Key standards:
- Book framework: Docusaurus
- Deployment: GitHub Pages
- Authoring: Claude Code + Spec-Kit Plus
- Content format: Markdown/MDX with chapter metadata

RAG chatbot:
- Backend: FastAPI
- AI: OpenAI Agents / ChatKit SDKs
- Vector DB: Qdrant Cloud (Free Tier)
- Metadata DB: Neon Serverless Postgres
- Must answer:
  - From full book content
  - From user-selected text only
- All responses must be retrieval-based and traceable to chapters

Authentication & profiling:
- Auth: https://www.better-auth.com/
- Signup must collect:
  - Software background
  - Hardware background
- User profile used for content personalization

Personalization:
- Available to logged-in users
- Triggered via button at start of each chapter
- Adapts explanations based on user background
- Preserves original meaning and structure

Translation:
- Available to logged-in users
- Triggered via button at start of each chapter
- Translates chapter content into Urdu
- Preserves technical terminology and clarity

Reusable intelligence:
- Claude Code Subagents required for:
  - Chapter authoring
  - RAG answer synthesis
  - Personalization
  - Urdu translation
- Agent Skills must be reusable and composable

Constraints:
- No hallucinated answers
- No personalization without auth
- No mutation of canonical content
- Free-tier limits respected
- All specs versioned

Success criteria:
- Book deployed on GitHub Pages
- RAG chatbot functional and accurate
- Selected-text Q&A works
- Auth + profiling functional
- Personalization and Urdu translation functional
```

## Response Summary

Successfully updated the project constitution to version 1.1.0 for the AI-native book platform. The constitution now includes 6 core principles:

1. Spec-Driven Development (NON-NEGOTIABLE)
2. Single Source of Truth
3. Retrieval-Grounded AI (NO HALLUCINATIONS)
4. Modular Reusable Intelligence
5. User-Centric Personalization and Accessibility
6. Production-Ready Cloud-Native Architecture

Also added specific technology stack requirements and development workflow aligned with the project requirements. The constitution file includes a sync impact report and follows all governance guidelines.

## Outcome

The constitution has been successfully updated and now properly reflects the requirements for the AI-native book platform with embedded RAG intelligence, including all specified principles and constraints.