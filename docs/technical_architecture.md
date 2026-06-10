# Technical Architecture: PlanBrief AI (Phase 1 MVP)

## 1. Overview
This document outlines the high-level technical architecture and foundational decisions for Phase 1 of the PlanBrief AI application, an AI Floor Plan Concept Generator. As per the product requirements, Phase 1 focuses on building the core user experience using a rule-based or template-based layout engine with static/sample data, prior to introducing LLM integrations.

## 2. Tech Stack Selection
* **Frontend Framework:** Next.js (App Router)
* **Language:** TypeScript
* **Styling:** Tailwind CSS
* **Components:** React (with Lucide for icons)
* **State Management:** React Context or Zustand (if complexity warrants)
* **Layout Engine/Renderer:** SVG-based rendering natively via React components.
* **Backend:** Static generation for now; APIs will be set up in Next.js API Routes for Phase 2.

## 3. Core Modules

### 3.1 Input Form Module
A multi-step or comprehensive single-page form to collect property requirements:
- Project Type, Plot Size, Floors, Bedrooms, Bathrooms, Kitchen, Special Spaces, Goal, Notes.
- Uses controlled components and basic validation.

### 3.2 Layout Generation Engine (Mock / Rule-based)
For Phase 1, we will bypass the AI and use a mock generation service that returns static `Layout JSON` based on selected requirements. This separates the generation logic from the UI to seamlessly swap in the LLM in Phase 2.

### 3.3 Layout Renderer
A dedicated component (`<FloorPlanRenderer layout={json} />`) that takes the structured layout JSON and draws it using SVG.
- Renders outer boundaries based on plot size.
- Renders rooms with proportional widths and heights.
- Overlays room labels and rough dimensions.
- Responsive scaling using `viewBox`.

### 3.4 Summary and Export Module
- Display layout cards with Pros/Limitations.
- Export layout JSON directly.
- Integrate a print-to-PDF or basic `html2canvas` wrapper to export the visual layout as PNG/PDF.

## 4. Internal JSON Schema Example
```typescript
interface FloorPlanLayout {
  id: string;
  name: string;
  plot: { width: number; height: number; unit: 'ft' | 'm' };
  rooms: Room[];
  doors: Door[];
  notes: string[];
}

interface Room {
  id: string;
  name: string;
  type: 'bedroom' | 'kitchen' | 'bathroom' | 'living' | 'other';
  x: number;
  y: number;
  width: number;
  height: number;
}

interface Door {
  roomId: string;
  x: number;
  y: number;
  width: number;
}
```

## 5. File Structure Strategy (Next.js)
```
/src
  /app
    page.tsx            // Landing & Input form
    /results
      page.tsx          // Layout Cards & Rendering View
  /components
    /form               // Input components
    /layout             // Layout cards & layout specific UI
    /renderer           // SVG rendering logic
    /ui                 // Shared generic components (buttons, inputs)
  /lib
    /schema             // JSON interfaces & Zod schemas
    /engine             // Mock generation engine (Phase 1)
  /utils
    exportUtils.ts      // Handlers for exporting JSON/PDF
```

## 6. Safety & Disclaimers
A global UI component must be present over all rendered plans enforcing: "Concept layout only. Not suitable for construction without professional review."

## 7. Next Steps for Development
1. Setup Next.js application with Tailwind CSS.
2. Build the user requirement input form.
3. Implement the mock generation engine to output valid `FloorPlanLayout` objects.
4. Build the SVG layout renderer.
5. Add layout selection UI and export functionality.
