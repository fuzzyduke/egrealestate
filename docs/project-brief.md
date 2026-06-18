# Project Brief: egrealestate (PlanBrief AI)

## Project Overview
**What the project is:** PlanBrief AI is a web-based pre-design exploration tool that helps users generate early-stage 2D floor-plan concepts from vague space requirements.
**Who it is for:** Small property owners, families planning a home, small rental-property builders, real estate agents, and freelance designers/consultants.
**Why it exists:** To act as a visual brainstorming partner, helping users explore possibilities for a plot before consulting with licensed building professionals.

## Current Implementation
- Next.js web application initialized.
- Existing `docs/product_requirements.md` and `docs/technical_architecture.md`.
- Basic setup for a frontend app (Phase 1 focus).

## Planned / Wishlist
- **Phase 1 (MVP):** Static/sample 2D layout generation, requirement summary, SVG-based rendering, layout cards with scoring, and basic JSON schema. No login, payments, or AI.
- **Phase 2 (AI-Assisted Layout Generation):** Integration with an LLM to generate structured layout JSON based on user inputs.
- **Phase 3 (Export and Review Layer):** Enhanced export options and a basic review layer.
- **Phase 4 (Consultant / Designer Marketplace):** Architects and designers can review, rate, and correct AI-generated layouts.
- **Phase 5 (Builder / Real Estate Ecosystem):** Integration for property agents and builders.
- **Phase 6 (Advanced Design Intelligence):** Refined generation logic.

## Functional Specs
- **Main User Flows:** User enters property/lifestyle requirements -> System generates JSON -> SVG rendering engine displays 2D floor plans.
- **Inputs:** Plot size, number of floors, rooms (bedrooms, bathrooms, kitchen, living, special spaces), goals.
- **Outputs:** 3 layout options visually rendered as blueprints with room labels and basic dimensions.
- **Core Modules:** User Input Form, Requirement Summary, Layout Options Generator, 2D Blueprint Renderer.
- **Acceptance Criteria:** Must separate generation logic from rendering logic. Every generated output must include a disclaimer that it is a concept layout, not a construction-ready plan.
