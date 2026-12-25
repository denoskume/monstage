

# MonStage

**Web Development · Internship Search · Application Tracking · Data Visualization**

[![React](https://img.shields.io/badge/React-Frontend-149ECA?logo=react&logoColor=white)](https://react.dev/) [![TypeScript](https://img.shields.io/badge/TypeScript-Application-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/) [![Vite](https://img.shields.io/badge/Vite-Build-646CFF?logo=vite&logoColor=white)](https://vite.dev/) [![Google Apps Script](https://img.shields.io/badge/Google%20Apps%20Script-API-4285F4)](https://developers.google.com/apps-script)

MonStage is a responsive web workspace for **discovering internship opportunities, preparing CVs, managing applications and monitoring recruitment progress**.

**[Application](https://denoskume.github.io/monstage/)** · **[API Integration](https://github.com/denoskume/monstage/tree/main/integrations/apps-script)** · **[Authentication](apps/web/src/auth)** · **[API Gateway](apps/worker)**

---

## Project at a Glance

| Main modules | Frontend | Data integration | Deployment |
|:---:|:---:|:---:|:---:|
| **Offers · Dashboard · CV Studio** | **React + TypeScript** | **Google Sheets + Apps Script** | **GitHub Pages** |

## Contents

- [Overview](#overview)
- [Main Features](#main-features)
- [Application Interfaces](#application-interfaces)
- [System Architecture](#system-architecture)
- [Technologies and Project Structure](#technologies-and-project-structure)
- [Installation and Usage](#installation-and-usage)
- [Testing and Deployment](#testing-and-deployment)
- [Security and Privacy](#security-and-privacy)
- [Limitations and Future Work](#limitations-and-future-work)
- [References and Author](#references-and-author)

---

## Overview

Internship searches involve identifying suitable positions, comparing opportunities, preparing application documents, following up with recruiters and monitoring responses. Managing these activities across multiple platforms can make the process difficult to organize.

**MonStage** brings the main stages of this workflow into a single interface.

### Main objectives

1. **Discover:** Search and explore internship opportunities.
2. **Prioritize:** Filter, rank and shortlist relevant offers.
3. **Prepare:** Create and manage CV versions.
4. **Track:** Follow applications, responses and interviews.
5. **Review:** Monitor progress through an interactive dashboard.

### Challenges and solutions

| Challenge | MonStage approach |
|---|---|
| Finding relevant opportunities | Search, filtering, sorting and recommendations |
| Keeping track of applications | Application pipeline and dossier statuses |
| Preparing role-specific CVs | CV Studio with document editing and versions |
| Monitoring progress | Dashboard KPIs and campaign visualizations |
| Protecting personal workspace access | Google sign-in interface |
| Browsing across devices | Responsive desktop and mobile layouts |

## Main Features

### 1. Internship Offers

The **Offres** interface includes:

- Search by job title, skill or company.
- Filters and publication-date sorting.
- Offer cards with company, position and location.
- Detailed offer views.
- Bookmark and sharing actions.
- Application links and **J'ai postulé** status marking.
- **Préparer ma candidature** entry point.
- Recommended opportunities, shortlist and **Pour moi** ranking.

### 2. Application Dashboard

The **Dashboard** brings together:

- Total opportunities and offers still to apply for.
- Applications sent and responses received.
- Response rate, interview count and follow-up activity.
- A campaign chart tracking identified offers and applications over time.
- A dossier-status chart showing the distribution of applications.
- Controls for different reporting periods.

### 3. CV Studio

The **Studio CV** provides a document editing workspace with:

- New document creation and duplication of the active CV.
- DOCX import.
- Text, paragraph, style and layout editing.
- Document saving and downloading.
- Version management.
- CV variants such as **CV A Vision**, **CV B Data Scientist** and **HarvardATS**.

### 4. Private Workspace

MonStage includes a **Private Workspace** sign-in screen with Google account authentication for the authorized owner.

### 5. Responsive Interface

The interface supports desktop split-view browsing, mobile offer-detail views, layouts from **360px** upwards, structural dark-mode support and cached-data fallback.

## Application Interfaces

### Offers

Search, filters, offer cards and selected-offer details.

### Dashboard

Application indicators, campaign progression and dossier-status visualizations.

### CV Studio

Document editing, CV variants and version controls.

### Private Workspace

Google account sign-in screen.

## System Architecture

The internship data integration follows this architecture:

```text
Private Google Sheet
        |
        v
Google Apps Script Web App
(read-only sanitized JSON / JSONP)
        |
        v
React + TypeScript + Vite
        |
        v
GitHub Pages
```

A private Google Sheet is the source of truth for the documented internship records. The Google Apps Script Web App exposes approved fields through a read-only API. JSONP is used for the supported Apps Script browser transport case, while the frontend presents the data through responsive React views.

The V1 integration does not scrape job boards or write to the Google Sheet.

## Technologies and Project Structure

| Area | Technology |
|---|---|
| Frontend | React, TypeScript |
| Development and build | Vite, npm |
| Data source | Google Sheets |
| API integration | Google Apps Script, JSON / JSONP |
| Routing | HashRouter |
| End-to-end testing | Playwright |
| Hosting | GitHub Pages |
| Automation | GitHub Actions |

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

## Installation and Usage

**Requirements:** Node.js 22+, npm and Git.

```bash
git clone https://github.com/denoskume/monstage.git
cd monstage
npm install
```

Create `.env.local` from `.env.example`:

```bash
# Linux / macOS
cp .env.example .env.local
```

```powershell
# Windows PowerShell
Copy-Item .env.example .env.local
```

Configure the Apps Script endpoint:

```dotenv
VITE_MONSTAGE_API_URL=https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec
```

Start the development server:

```bash
npm run dev
```

For API setup, see [Apps Script integration](integrations/apps-script).

## Testing and Deployment

```bash
npm test
npm run build
npm run test:e2e
```

The E2E suite covers desktop Chrome, Pixel 7 and a **360 × 800** viewport, including horizontal-overflow checks.

GitHub Pages deployment is configured through [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml) on `main`. Set **Settings → Pages → Build and deployment → GitHub Actions**, and configure the repository variable `VITE_MONSTAGE_API_URL` with the deployed Apps Script `/exec` endpoint. The Vite base path is `/monstage/` (see [Vite configuration](apps/web/vite.config.ts)).

## Security and Privacy

The data API exposes approved, sanitized fields and excludes private notes and credentials. Keep the following out of the public repository:

- Private spreadsheet identifiers.
- Google credentials and OAuth secrets.
- Write-capable API keys.
- `.env.local` and private operational notes.
- Personal information not approved for public exposure.

See the [authentication implementation](apps/web/src/auth) and [API gateway](apps/worker).

## Limitations and Future Work

### Current scope

- The V1 data integration is read-only.
- The application depends on the configured Google Apps Script endpoint for live spreadsheet data.
- The frontend is not a standalone job-board scraping service.

### Future work

- Extend opportunity recommendations and ranking.
- Expand application analytics and follow-up workflows.
- Improve responsive layouts and accessibility.
- Enrich technical documentation and interface illustrations.

## References and Author

### Documentation

1. [MonStage repository](https://github.com/denoskume/monstage)
2. [Google Apps Script integration](https://github.com/denoskume/monstage/tree/main/integrations/apps-script)
3. [Authentication and access control](apps/web/src/auth)

### Author

**[Denos Kume](https://github.com/denoskume)**  
MSc Control and Robotics, Data Science, Signal and Image Processing (DASSIP)  
Centrale Nantes, France

