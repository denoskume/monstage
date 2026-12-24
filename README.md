# MonStage

**Web Development · Internship Search · Application Tracking · Data Visualization**

[![React](https://img.shields.io/badge/React-Frontend-149ECA?logo=react&logoColor=white)](https://react.dev/) [![TypeScript](https://img.shields.io/badge/TypeScript-Application-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/) [![Vite](https://img.shields.io/badge/Vite-Build-646CFF?logo=vite&logoColor=white)](https://vite.dev/) [![Google Apps Script](https://img.shields.io/badge/Google%20Apps%20Script-API-4285F4?logo=google&logoColor=white)](https://developers.google.com/apps-script) [![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Deployment-222222?logo=github&logoColor=white)](https://pages.github.com/)

A responsive platform for **discovering internship opportunities, prioritizing applications, monitoring recruitment progress and preparing CV documents**.

**[Repository](https://github.com/denoskume/monstage)** · **[Source Code](https://github.com/denoskume/monstage/tree/main/src)** · **[API Integration](https://github.com/denoskume/monstage/tree/main/apps-script)** · **[Security](SECURITY.md)**

---

## Project at a Glance

| Main modules | Frontend | Data integration | Deployment |
|:---:|:---:|:---:|:---:|
| **Offers · Dashboard · CV Studio** | **React + TypeScript** | **Google Sheets + Apps Script** | **GitHub Pages** |

The public `main` branch documents the internship-discovery frontend, a read-only data integration and deployment. The dashboard, CV editor and private sign-in are additionally shown in screenshots of the broader MonStage workspace. Their implementation in the public branch has **not** been independently verified.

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

Searching for an internship requires managing multiple activities: finding relevant openings, comparing positions, preparing application documents, submitting applications and tracking replies or follow-ups. When these steps are scattered across job boards, spreadsheets and documents, it becomes difficult to maintain a clear view of progress.

**MonStage** brings these activities together in a structured web workspace. The project combines a job-board-style interface with opportunity management and visual monitoring of an internship campaign.

### Project objectives

1. **Discover:** Browse and filter internship opportunities in France.
2. **Prioritize:** Identify relevant offers and maintain a shortlist.
3. **Track:** Organize applications, responses, follow-ups and interviews.
4. **Prepare:** Work on CV versions for different types of positions.
5. **Review:** Use dashboard indicators to understand application progress.

### Main challenges

| Challenge | Approach |
|---|---|
| Opportunities spread across sources | Centralized offer browsing and detail views |
| Difficulty prioritizing openings | Search, filters, sorting and relevance-oriented ranking |
| Applications requiring regular follow-up | Application pipeline and status dashboard |
| Different CV needs for different roles | Multi-document CV editing workspace |
| Private operational information | Read-only sanitized API and private-workspace sign-in interface |
| Desktop and mobile usability | Responsive offer browsing and mobile layouts |

## Main Features

### 1. Internship discovery

The **Offres** interface displays internship listings with company, position, location and publication information. Users can:

- Search by job title, skill or company.
- Filter and sort offers, including by recent publication.
- Read offer details in a dedicated panel.
- Bookmark or share opportunities.
- Open an application action and mark an offer as already applied to.
- Access **Préparer ma candidature** from an offer.

The public frontend documentation also describes a shortlist, a **Pour moi** ranking, a desktop split view and a mobile one-column browsing experience.

### 2. Application tracking and dashboard

The **Dashboard** interface presents a campaign overview with:

- Total identified opportunities and opportunities still to apply for.
- Applications sent and responses received.
- Response rate and interview count.
- Follow-up activity.
- A time-series chart of identified, applied-to and unapplied opportunities.
- A donut chart showing the distribution of dossier statuses.
- Controls for different campaign or recent-period views.

**Screenshot example:** the captured dashboard displays **125 opportunities**, **14 applications sent**, a **36% response rate** and **1 interview**. These figures describe a point-in-time personal campaign, not an evaluation result or a permanent application statistic.

### 3. CV Studio

The **Studio CV** screenshot shows a document workspace for preparing CV versions:

- Create a document or duplicate the active CV.
- Import a DOCX file.
- Edit text, styles, paragraphs and layout.
- Save, download and manage document versions.
- Switch between named CV variants, including **CV A Vision**, **CV B Data Scientist** and **HarvardATS**.

This section describes the supplied interface; the CV processing internals are not documented by the currently accessible public `main` branch.

### 4. Private workspace access

A separate sign-in screen presents **Google account authentication** for a **Private Workspace** and states that access is restricted to an authorized owner account. The screenshot establishes the intended access experience; it does not, by itself, verify the authorization implementation.

### 5. Responsive browsing and data fallback

The public repository documents layouts from **360px** to desktop widths, a mobile offer-detail view, structural dark-mode support and a cached-data fallback when the API is temporarily unavailable.

## Application Interfaces

The following screens were supplied as visual references. To display them directly on GitHub, add the corresponding files under `docs/assets/` and uncomment the image lines below.

### Offers

Search, filters, internship cards and a selected-offer detail panel.

<!-- ![MonStage offers interface](docs/assets/offers_screen.png) -->

### Dashboard

Application indicators, campaign progression chart and dossier-status distribution.

<!-- ![MonStage application dashboard](docs/assets/dashboard.png) -->

### CV Studio

Document editing, CV variants, import and version controls.

<!-- ![MonStage CV Studio](docs/assets/cv_workspace.png) -->

### Private Workspace

Owner-oriented Google sign-in screen.

<!-- ![MonStage private workspace sign-in](docs/assets/private_workspace.png) -->

## System Architecture

The architecture documented in the public repository is:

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

### Data source

A private Google Sheet serves as the operational source of truth for the documented internship records. The public V1 frontend **does not scrape job boards or write to the Sheet**.

### API integration

The Apps Script Web App returns only approved, sanitized fields. It uses JSON for standard requests and a validated JSONP callback for the documented Apps Script browser transport case. Sensitive notes and credentials are excluded from the public payload.

### Frontend

React and TypeScript provide the interface. Vite handles development and production builds. The documented GitHub Pages configuration uses **HashRouter** and a `/monstage/` base path.

**Architecture boundary:** the screenshots of the private workspace, extended dashboard and CV Studio may represent an expanded application version. Their backend and access-control architecture should not be assumed to be identical to the public V1 data flow.

## Technologies and Project Structure

| Area | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Build and development | Vite, npm |
| Data source | Google Sheets |
| Integration | Google Apps Script, JSON / JSONP |
| Client routing | HashRouter |
| End-to-end testing | Playwright |
| Hosting | GitHub Pages |
| Automation | GitHub Actions |

The public `main` branch has the following top-level structure:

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

- **`src/`** contains frontend application code.
- **`apps-script/`** contains the read-only Google Apps Script integration and deployment documentation.
- **`e2e/`** contains end-to-end test assets.
- **`.github/`** contains repository automation.
- **`public/`** contains public frontend assets.

## Installation and Usage

**Requirements:** Node.js 22+, npm and Git.

### 1. Clone and install

```bash
git clone https://github.com/denoskume/monstage.git
cd monstage
npm install
```

### 2. Configure the API

Copy `.env.example` to `.env.local`:

```bash
# Linux / macOS
cp .env.example .env.local
```

```powershell
# Windows PowerShell
Copy-Item .env.example .env.local
```

Set the Apps Script Web App endpoint in `.env.local`:

```dotenv
VITE_MONSTAGE_API_URL=https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec
```

The endpoint must be configured separately. See [Apps Script deployment instructions](apps-script/README.md). Never commit the spreadsheet ID or credentials.

### 3. Run the frontend

```bash
npm run dev
```

The development server displays its local address in the terminal.

### 4. Build for production

```bash
npm run build
```

## Testing and Deployment

### Tests

The public README documents these commands:

```bash
npm test
npm run build
npm run test:e2e
```

The documented E2E suite targets **desktop Chrome**, **Pixel 7** and a **360 × 800 viewport**, including horizontal-overflow checks. No passing test count or execution result is claimed here.

### GitHub Pages

The documented deployment uses `.github/workflows/deploy-pages.yml` on the `main` branch.

1. In GitHub, select **Settings → Pages → Build and deployment → GitHub Actions**.
2. Set the repository variable `VITE_MONSTAGE_API_URL` to the deployed Apps Script `/exec` URL.
3. Use the configured `/monstage/` Vite base path and HashRouter navigation.

## Security and Privacy

The documented public integration is **read-only**. The repository should not contain:

- Private Google Sheet identifiers.
- Google or OAuth credentials.
- Write-capable API secrets.
- `.env.local` or private operational notes.
- Personal information not approved for the public API.

The private login screenshot shows an owner-only sign-in intention. A production security claim would require verification of the authentication and authorization logic, not only the login interface.

See [Security policy](SECURITY.md) and [API documentation](apps-script/README.md).

## Limitations and Future Work

### Current boundaries

- The public V1 API exposes sanitized read-only data; it is not a job-board scraping service.
- The publicly documented architecture does not establish the internals of the expanded CV Studio and private workspace.
- Dashboard figures are personal, time-dependent activity indicators rather than benchmark results.
- A working live-data setup requires an independently deployed Apps Script endpoint and access to the underlying data source.

### Potential improvements

- Verify and document the expanded private-workspace architecture in the repository.
- Add confirmed screenshots and deployment details for the extended modules.
- Extend application analytics and follow-up workflows.
- Improve relevance ranking and mobile usability through further testing.

These are proposed directions, not claims of completed functionality.

## References and Author

### Project documentation

1. [MonStage repository](https://github.com/denoskume/monstage)
2. [Public README](https://github.com/denoskume/monstage/blob/main/README.md)
3. [Google Apps Script integration](https://github.com/denoskume/monstage/tree/main/apps-script)
4. [Security policy](SECURITY.md)

### Author

**[Denos Kume](https://github.com/denoskume)**  
MSc Control and Robotics, Data Science, Signal and Image Processing (DASSIP)  
Centrale Nantes, France
