# MonStage

**Internship discovery, application tracking and CV preparation in one workspace.**

MonStage is a responsive web application for organizing an internship search in France. It brings together opportunity discovery, application tracking, a progress dashboard and a CV editing workspace.

> **Project scope:** The public repository documents a React frontend backed by a read-only Google Apps Script API. The additional private workspace features shown below are documented from application screenshots; their implementation and deployment are not independently verified in the public `main` branch.

## Features

### Internship offers

The **Offres** interface provides:

- Search by job title, skill or company.
- Filters and sorting by publication date.
- Offer cards with company, position, location and publication information.
- A detailed offer panel and an application action.
- Bookmarking, sharing and a **J'ai postulé** action.
- An entry point to **Préparer ma candidature**.
- A recommended-opportunities view.

The public repository also describes a shortlist, an application pipeline, a **Pour moi** ranking and mobile offer-detail views.

### Application dashboard

The **Dashboard** screenshot shows:

- Total opportunities and opportunities still to apply for.
- Applications sent, response rate and interview count.
- Follow-up activity.
- A campaign chart comparing identified offers, sent applications and opportunities not applied to.
- A dossier-status donut chart.
- Campaign and recent-period controls.

**Illustrative snapshot (24 December 2026):** 125 opportunities, 14 applications sent, a displayed 36% response rate and 1 interview. These are example values from the screenshot, not live project metrics.

### CV Studio

The **Studio CV** interface supports document-oriented application preparation, including:

- Creating a document or copying the active CV.
- Importing DOCX files.
- Editing text, paragraph formatting and document layout.
- Managing multiple CV documents and versions.
- Saving and downloading documents.
- Working with named CV variants such as **CV A Vision**, **CV B Data Scientist** and **HarvardATS**.

These capabilities are visible in the provided interface screenshot; the underlying document-processing implementation has not been verified from the public branch.

### Private workspace sign-in

A separate screenshot shows a **Private Workspace** login screen with a Google sign-in control and a message restricting access to the authorized owner account. The screen confirms the intended owner-only access experience, but not the server-side enforcement mechanism.

### Responsive experience

The public repository documents desktop split-view browsing, mobile single-column navigation, cached-data fallback, layouts from 360px upwards and structural dark-mode support.

## Architecture

The public `main` branch documents this data flow:

```text
Private Google Sheet
        |
        v
Google Apps Script Web App
(read-only, sanitized JSON/JSONP)
        |
        v
React + TypeScript + Vite
        |
        v
GitHub Pages
```

The private Google Sheet is the operational source of truth. The documented V1 frontend neither scrapes job boards nor writes to the spreadsheet. The private CV Studio and sign-in screens may belong to an expanded workspace whose architecture is not established by this public V1 documentation.

## Technology stack

| Area | Technology |
| --- | --- |
| Frontend | React, TypeScript |
| Build tooling | Vite |
| Data source | Private Google Sheet |
| API integration | Google Apps Script |
| Browser data transport | JSON / validated JSONP |
| Routing | HashRouter |
| End-to-end testing | Playwright |
| Hosting | GitHub Pages |
| Deployment automation | GitHub Actions |

## Repository structure

The public `main` branch contains:

```text
monstage/
├── .github/
├── apps-script/
│   ├── Code.gs
│   ├── README.md
│   └── appsscript.json
├── e2e/
├── public/
├── src/
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── README.md
├── SECURITY.md
├── index.html
├── package.json
├── playwright.config.ts
├── tsconfig.app.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

## Run locally

**Requirements:** Node.js 22+ and npm.

```bash
git clone https://github.com/denoskume/monstage.git
cd monstage
npm install
```

Create `.env.local` from `.env.example` (on Windows Command Prompt, use `copy .env.example .env.local`). Configure the endpoint:

```env
VITE_MONSTAGE_API_URL=https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec
```

Then start the frontend:

```bash
npm run dev
```

A working live-data connection requires a separately deployed and appropriately configured Apps Script Web App. See [`apps-script/README.md`](apps-script/README.md) for deployment instructions. Do not commit private spreadsheet identifiers or credentials.

## Tests and build

```bash
npm test
npm run build
npm run test:e2e
```

The public README documents end-to-end coverage for desktop Chrome, Pixel 7 and a 360 × 800 viewport, including horizontal-overflow checks. These commands and coverage are documented in the repository; no test run is claimed here.

## Deployment

The public repository documents automatic GitHub Pages deployment from `main` through `.github/workflows/deploy-pages.yml`.

- In **Settings → Pages**, select **GitHub Actions** as the build and deployment source.
- Set repository variable `VITE_MONSTAGE_API_URL` to the deployed Apps Script `/exec` endpoint.
- Vite uses `/monstage/` as its base path.
- HashRouter supports client-side navigation on GitHub Pages.

## Privacy and security

- Keep the Google Sheet private.
- Never commit `.env.local`, credentials, OAuth secrets or spreadsheet identifiers.
- Expose only approved, sanitized fields through the read-only API.
- Exclude private notes and personal information from the public payload.
- Treat the private-workspace sign-in screen as a UI demonstration until its authorization enforcement is independently reviewed.

See [`SECURITY.md`](SECURITY.md) and [`apps-script/README.md`](apps-script/README.md).

## Screenshots

The following interfaces were provided as screenshots of the application. Add the image files to `docs/assets/` before enabling the Markdown image references in the repository.

- **Offers:** search, filters and offer details (`offers_screen.png`).
- **Dashboard:** campaign activity and application statistics (`dashboard.png`).
- **CV Studio:** document editor and CV variants (`cv_workspace.png`).
- **Private Workspace:** Google sign-in screen (`private_workspace.png`).

## Project status

MonStage combines a publicly documented internship-discovery frontend with screenshots of a broader private workspace. The latter include an enhanced dashboard, CV Studio and owner sign-in. Their code-level integration with the public branch remains to be verified.

## Author

**Denos Kume**  
MSc student, Control and Robotics, Data Science, Signal and Image Processing (DASSIP)  
Centrale Nantes, France

[GitHub profile](https://github.com/denoskume) · [Project repository](https://github.com/denoskume/monstage)
