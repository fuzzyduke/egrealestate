# Architecture

## Frontend/Backend Structure
- **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS.
- **Backend:** Currently entirely client-side (Phase 1). Future phases will use Node.js/Next.js API routes for LLM integration.

## Data Storage
- Phase 1 relies on local, static JSON files representing layouts.
- Future phases will require a database to store user projects, generated layouts, and expert feedback (architect review layer).

## APIs/Integrations
- **Phase 1:** None.
- **Future:** Integration with Large Language Models (LLMs) to parse vague user input into structured JSON blueprints.

## Deployment Model
- Configured for deployment on Vercel (standard Next.js hosting).

## External Services
- No external services currently integrated.
