# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# CreatorKit
AI content studio: one idea or transcript -> a week of posts, scripts, hooks, captions, content calendar.
Full plan: docs/PLAN.md (read it before any task).

## Stack
- web/: React (Vite). api/: Node + Express + Mongoose. agents/: Python + CrewAI + FastAPI.
- MongoDB Atlas, S3 for uploads, AWS deploy. mobile/: Flutter (Phase 5 only).

## Rules
- API never runs agents inline: POST /jobs creates a job document, agents service processes it, UI polls GET /jobs/:id.
- Secrets only in .env files; never commit .env. Keep a .env.example in each folder.
- Small commits, one feature each. Run tests and the linter before committing.
- Ask before adding a new dependency or changing the data model in docs/PLAN.md.
