# Functional Product Document: AI Floor Plan Concept Generator

## 1. Product Name

Working name: **PlanBrief AI**

Alternative names:

* SpaceSketch AI
* FloorPlan Studio Lite
* BuildBrief AI
* LayoutPilot

## 2. Product Vision

PlanBrief AI is a web-based tool that helps property owners, small developers, real estate agents, and aspiring builders turn vague space requirements into clear, visual 2D floor-plan concepts.

The product does not try to replace architects, civil engineers, or licensed building professionals. Instead, it acts as a pre-design exploration tool.

The platform helps users answer questions such as:

* Can I fit a 2BHK layout on this plot?
* Can I create a guest house instead of a family home?
* Can I divide the property into rental units?
* Can I include a play area, workspace, or table tennis area?
* Should bathrooms be attached or shared?
* Can I generate multiple layout options before speaking to a builder or architect?

## 3. Core Positioning

This is not a construction-ready architectural tool.

It is a **concept planning and requirement visualization tool**.

The system should generate early-stage 2D layout concepts that help users understand what might be possible with their available space.

Every generated output must include this disclaimer:

> This is a concept layout only. It is not a construction-ready architectural plan. Please consult a licensed architect, structural engineer, or local building professional before using this for real-world construction.

## 4. Target Users

### Primary Users

1. **Small property owners**
   * People who own land or a flat and want to explore layout possibilities.
2. **Families planning a home**
   * Users who want to plan bedrooms, kitchens, bathrooms, play areas, study rooms, guest rooms, and storage.
3. **Small rental-property builders**
   * Users who want to convert a space into rental rooms, studio units, PG-style rooms, or guest houses.
4. **Real estate agents**
   * Agents who want to help clients visualize possible use cases for a property.
5. **Freelance designers / consultants**
   * Professionals who can later review, audit, improve, or rate AI-generated layouts.

## 5. Long-Term Product Concept

The long-term system can evolve into a three-sided platform:

1. **User / client**
   * Enters property and lifestyle requirements.
   * Generates floor-plan options.
   * Selects preferred layouts.
2. **AI planning engine**
   * Converts requirements into structured layout data.
   * Generates multiple visual 2D layout options.
   * Scores layouts based on requirements.
3. **Human expert layer**
   * Designers, architects, real estate agents, or builders can review the generated concepts.
   * They can provide ratings, corrections, and practical feedback.
   * This feedback can improve future layout logic and prompt templates.

## 6. Phase Roadmap

### Phase 1: 2D Concept Floor Plan MVP

Goal:
Build a working prototype where users enter basic property requirements and receive visually rendered 2D floor-plan concepts.

Scope:
* User input form
* Requirement summary
* Internal JSON floor-plan format
* Static/sample layout generation
* 2D blueprint rendering
* Room labels
* Basic dimensions
* Export as image or PDF if feasible
* No login required initially
* No payments
* No consultant marketplace
* No 3D view
* No CAD/IFC/DWG export

### Phase 2: AI-Assisted Layout Generation
### Phase 3: Export and Review Layer
### Phase 4: Consultant / Designer Marketplace
### Phase 5: Builder / Real Estate Ecosystem
### Phase 6: Advanced Design Intelligence

## 7. Phase 1 MVP Functional Requirements

### 7.1 User Input Form
Fields:
1. Project type
2. Plot / available space
3. Number of floors
4. Bedrooms
5. Bathrooms
6. Kitchen
7. Living / common area
8. Special spaces
9. Primary goal
10. Notes

### 7.2 Requirement Summary
### 7.3 Layout Options
Generate at least 3 sample layout options (rule-based or template-based for Phase 1).

### 7.4 2D Blueprint Rendering
Rendering requirements:
* Plot boundary
* Room rectangles
* Room labels
* Approximate dimensions
* Doors represented visually
* Windows optional
* Different room types visually distinguishable
* Clean blueprint-style layout
* Responsive

### 7.5 Internal Layout JSON Schema
Use a structured internal JSON format for floors, rooms, and doors.

### 7.6 Layout Cards
Display layout name, description, best suited for, pros, limitations, and view blueprint button.

### 7.7 Basic Scoring
Score layouts 1-5 on: Space utilization, Privacy, Rental potential, Family comfort, Simplicity of construction.

### 7.8 Export
Export layout JSON (Minimum), PNG/PDF, requirement brief.

### 7.9 Safety / Disclaimer
Include disclaimer on every screen.

## 8. Non-Functional Requirements
### 8.1 Performance
### 8.2 Maintainability
### 8.3 Extensibility
### 8.4 Open-Source Readiness

## 9. Suggested Tech Stack
* **Frontend:** React or Next.js, TypeScript, Tailwind CSS
* **Rendering:** SVG-based rendering
* **Backend:** No backend required for Phase 1 MVP (static generation). Node.js/Next.js API later.

## 10. Phase 1 Success Criteria
1. A user can enter property requirements.
2. The app generates at least 3 layout options.
3. Each option can be viewed as a clean 2D blueprint.
4. The layout is generated from structured JSON.
5. The app separates generation logic from rendering logic.
6. The app includes disclaimers.
7. The codebase is clean enough to later plug in an LLM.
8. The prototype is visually understandable.

## 11. What Not To Build in Phase 1
Login, payments, marketplace, 3D floor plans, complex AI.

## 12. Future AI Workflow
LLM generates structured JSON, not images.

## 13. Future Feedback Loop
Consultants review layouts to improve future templates.

## 14. Product Philosophy
A visual brainstorming partner, not a licensed architect.

## 15. Core MVP Statement
Build a web app where a user enters space requirements and receives multiple simple, visual, 2D floor-plan concepts generated from structured JSON.
