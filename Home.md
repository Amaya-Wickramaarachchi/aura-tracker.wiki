# AURA Skincare Tracker - Home

Welcome to the wiki for the AURA Skincare Tracker, a simple web app to log and track skincare routines. This page provides an overview and links to detailed documentation.

## Project Overview
AURA is a static, client-side application built for beginners to explore DevOps practices. It lets users log skincare products with timestamps and view their history, stored locally in the browser.

- **Live Deployment**: [https://aura-tracker-one.vercel.app/](https://aura-tracker-one.vercel.app/)
- **Source Code**: [https://github.com/Amaya-Wickramaarachchi/aura-tracker](https://github.com/Amaya-Wickramaarachchi/aura-tracker)

## Features
- Add skincare product entries with timestamps.
- View history of logged entries.
- Responsive, clean UI with no backend dependency.
- Freemium: Free core tracking, premium ($2.99/month) for mood graphs, deletes, tips.
- Visualize skin mood trends with an interactive bar graph.

## How to Use
1. **Visit the App**: Open [https://aura-tracker-one.vercel.app/](https://aura-tracker-one.vercel.app/).
2. **Log an Entry**: Type a product name (e.g., "Moisturizer") in the input field and click "Add Entry."
3. **View History**: See your entries listed below with timestamps.

## Technical Implementation
### Source Code
- **Files**:
  - `index.html`: Main structure and UI.
  - `styles.css`: Styling for a clean look.
  - `script.js`: Logic for adding entries and managing LocalStorage.
  - `tests/script.test.js`: Basic JS test suite.

### CI/CD Pipeline
- **Workflow**: Configured in `.github/workflows/ci.yml`.
- **Steps**: HTML linting (`htmlhint`), JS testing, CodeQL security scanning, artifact uploads.
- **Quality Gates**: Pipeline fails on errors (e.g., missing doctype).

### Deployment
- **Environments**:
  - **Prod**: `https://aura-tracker-one.vercel.app/` (main branch).
  - **Staging**: [Insert staging preview URL from Vercel] (staging branch).
  - **Dev**: [Insert dev preview URL from Vercel] (dev branch).
- **Blue-Green**: Test features on `dev`, promote via `staging` to `main`.
- **CDN & Caching**: Vercel CDN with 1-hour caching via `vercel.json`.

### Monitoring
- **Current**: Console logs in `script.js` for debugging (e.g., entry additions).
- **Future**: Add a dashboard with a tool like Sentry.

### API Documentation
- Hypothetical REST API spec in `api-docs/openapi.yaml` for future enhancements (e.g., POST `/entries`).

## Project Documentation
- **Product Requirements**: See `docs/prd.md` for purpose and features.
- **Technical Design**: See `docs/tdd.md` for components and deployment.
- **Architecture**: Diagram in `docs/architecture.png` (client → LocalStorage → Vercel CDN).
- **Runbook**: See `docs/runbook.md` for deployment and recovery steps.
- **Incident Response**: Detailed in the [Incident Response wiki page](#).
- **ADRs**: See [Architecture Decisions wiki page](#) for LocalStorage choice.

## Challenges & Lessons Learned
- **Merge Conflicts**: Fixed during blue-green deployment by resolving `index.html` manually.
- **CI Failures**: Learned to ensure valid HTML (e.g., doctype) for `htmlhint`.
- **DevOps**: Gained experience with Git, Vercel, and CI/CD pipelines.

## Future Improvements
- Add delete/edit entry functionality.
- Integrate a backend (e.g., Firebase) for persistent storage.
- Implement a monitoring dashboard.

## Monitoring
- Current: Console logs for entry additions and history display.
- Future: Add a dashboard with a tool like Sentry.

---
*Last Updated: March 31, 2025*