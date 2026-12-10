# Modular — Micro-Frontend Architecture Demo

A frontend-only demonstration of a micro-frontend style application shell.

## Run
Open `index.html` in a browser or VS Code Live Server.

## Structure
- `index.html` — shared application shell
- `modules.js` — independent module renderers
- `app.js` — navigation and module mounting
- `style.css` — shared responsive styling

## Concepts demonstrated
- App shell and independent UI modules
- Module-based navigation
- Dynamic mounting with vanilla JavaScript
- Separation of concerns

## Important scope note
This is an educational frontend simulation of the architecture. Production micro-frontends may use separate deployments, routing and runtime integration; those require additional tooling and infrastructure.
