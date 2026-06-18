# Implementation Notes

- **Separation of Concerns:** The JSON generation logic MUST be kept strictly separate from the 2D SVG rendering logic. This ensures that when the AI is plugged in (Phase 2), it only needs to return JSON, not images.
- **Disclaimers:** Every single rendered view must prominently display the disclaimer that it is not a construction-ready architectural plan.
- **MVP Focus:** Do not implement user authentication, payments, or 3D rendering in Phase 1. Keep the MVP focused strictly on translating inputs to 2D concept floor plans.
