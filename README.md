<h1 align="center">Hi 👋, I'm Imad Daya</h1>

<h3 align="center">Software Developer | Backend, Full-Stack & QA Automation</h3>

I build **web applications and REST APIs** with **TypeScript/Node.js/Express, C#/ASP.NET Core, Python/FastAPI, Java/Spring Boot, Angular and React/Next.js**. My projects cover relational data models, authentication, transaction workflows, background processing, bilingual English/Arabic interfaces, AI-assisted ticket review and automated testing. My QA portfolio also includes **Postman API testing, SQL verification, Playwright browser automation, k6 performance experiments and written defect reports**. My university work includes **image classification with Python and PyTorch**.

## Technologies

| Area | Technologies used in my projects |
| --- | --- |
| Languages | Python, Java, C#, TypeScript, JavaScript, SQL |
| Frontend | React, Next.js, Angular, vanilla ES5 JavaScript, jQuery, HTML5 video, Vite, HTML, CSS, Tailwind CSS, Zustand |
| Backend | Node.js, Express, .NET 10, ASP.NET Core, FastAPI, Django REST Framework, Spring Boot, Spring Security, Pydantic, REST APIs |
| Data | PostgreSQL, SQLite, SQL star schemas / dimensional modeling, CSV ETL, node-postgres, Npgsql, SQLAlchemy, Alembic, JPA/Hibernate, Flyway |
| Queues & AI integration | Celery, Redis, HTTPX, Ollama, OpenAI Responses API integration, bounded tool calling, n8n, structured LLM outputs |
| Testing | Node.js test runner, xUnit, pytest, Vitest, React Testing Library, JUnit, MockMvc, Testcontainers, Playwright, Postman CLI, k6 |
| Tools | Git, GitHub Actions, Docker Compose, nginx, Maven, XML (Maven configuration), Linux/Ubuntu, WSL |
| Automation & documents | Python CLI, ReportLab, unittest, argparse, JSON |
| Data analysis & ML | pandas, NumPy, scikit-learn, Matplotlib, PyTorch |
| University research | PyTorch, deep learning, computer vision |

## Project walkthroughs

Open a project guide for setup instructions and illustrated usage steps.

| Project | Workflow | Guide |
| --- | --- | --- |
| Care Claims Mart | Audited CSV loading, dimensional SQL reports and filtered export | [Screenshots, recording and data-model guide](https://github.com/imaddaya/care-claims-mart#use-the-workspace) |
| Living Room Library | Keyboard navigation, catalog filters, saved list and video resume | [Screenshots and workflow recording](https://github.com/imaddaya/living-room-library#use-the-library) |
| Service Brief Desk | Intake, human review, approved PDF proposals and n8n HTTP workflow | [Screenshots and workflow recording](https://github.com/imaddaya/service-brief-desk#use) |
| Client Follow-up Desk | Lead intake, recurring calls/tasks, due reminders and Arabic RTL | [Screenshots and workflow recording](https://github.com/imaddaya/client-followup-desk#use-the-desk) |
| Research Request Desk | Briefs, versioned documents, report approvals and activity | [Screenshots and workflow recording](https://github.com/imaddaya/research-request-desk#use-the-desk) |
| SlotDesk | Booking, FIFO waitlists and role-based scheduling | [Screenshots and screen tour](https://github.com/imaddaya/appointment-booking-qa-lab#try-it-step-by-step) |
| Support Ticket Pipeline | Ticket import, assignments, overdue queue and human review | [Screenshots and screen tour](https://github.com/imaddaya/support-ticket-pipeline#try-it-step-by-step) |
| Stock Tracker | Account positions, buy/sell history and price charts | [Screenshots and screen tour](https://github.com/imaddaya/stock-tracker-frontend#try-it-step-by-step) |
| LedgerFlow | Recurring payment requests, approvals and journal entries | [Screenshots and screen tour](https://github.com/imaddaya/ledgerflow#try-it-step-by-step) |
| Movie Watchlist | Discovery, viewing stages, personal ratings and notes | [Screenshots and screen tour](https://github.com/imaddaya/Movie-Watchlist#try-it-step-by-step) |
| Renal Tumor Classification | Batch research queue, retry/cancel controls and CSV history | [Visual research guide](https://github.com/imaddaya/renal-tumor-subtype-classification#use-the-interface) |
| Open Career | Verified accounts, private CVs, job browsing and application tracking | [Screenshots and screen tour](https://github.com/imaddaya/open-career#try-it-step-by-step) |


## Featured Projects

### Living Room Library

A browser video library using **vanilla ES5 JavaScript, jQuery, HTML/CSS and HTML5 video**, with a read-only local Node.js catalog server.

- Direction-key navigation, catalog search/filters, separate viewer profiles, isolated saved lists and playback resume.
- Handles catalog outages, invalid responses, media failure and unavailable browser storage.
- Verified with 10 model/ES5 parsing checks and 12 browser tests across Chromium and Firefox, with desktop/mobile screenshots and an actual interaction recording.

Uses original, unprotected demo media. ES5 syntax is checked; native TV hardware/SDKs and commercial streaming/DRM are not verified.

[Repository and setup](https://github.com/imaddaya/living-room-library) · [Verification](https://github.com/imaddaya/living-room-library/blob/main/docs/VERIFICATION.md)

### Service Brief Desk

A Python/FastAPI, SQLite and JavaScript intake workspace with a bounded catalog-reading agent, schema-validated briefs and version-protected human approval. Adds approved PDF proposals with ReportLab and safe asynchronous request switching. Verified with 17 API/PDF tests and six Chromium checks; includes a previously executed n8n HTTP workflow. OpenAI Responses integration uses controlled transports and deterministic demo responses, without paid inference. PDF fonts cover Western European text.

[Repository and setup](https://github.com/imaddaya/service-brief-desk) · [Verification](https://github.com/imaddaya/service-brief-desk/blob/main/docs/VERIFICATION.md)

### Client Follow-up Desk

A bilingual **TypeScript/Node.js/Express, React and PostgreSQL** workspace for client conversations and follow-up dates.

- Captures leads, assigns owners, and schedules recurring calls/tasks with due reminders and atomic next check-ins.
- Provides English/Arabic labels and a responsive right-to-left interface.
- Uses PostgreSQL transactions and version checks; stale edits preserve the browser draft until explicit reload.
- Verified with 20 real PostgreSQL integration tests, 3 frontend unit tests and 7 Chromium browser tests; includes actual screenshots and a workflow recording.

Single-workspace local demo with synthetic contacts, without authentication or live messaging integrations.

[Repository and setup](https://github.com/imaddaya/client-followup-desk) · [Verification](https://github.com/imaddaya/client-followup-desk/blob/main/docs/VERIFICATION.md)

### Research Request Desk

A local research-request workspace using **C#, .NET 10, ASP.NET Core, PostgreSQL/Npgsql and Angular**.

- Captures briefs, assigns analysts, tracks deadlines and moves requests through review/completion/reopening.
- Uses PostgreSQL transactions and version checks to preserve activity history and reject stale concurrent updates.
- Versioned PDF/TXT/DOCX documents, immutable prior bytes and latest-approved report downloads; independent editor drafts survive note/detail saves.
- Verified with 19 real PostgreSQL integration tests, 16 frontend unit tests and five Chromium workflows. npm and NuGet audits reported zero known vulnerabilities.
- Published setup instructions, real screenshots and a short recording using synthetic data.

This is a local portfolio demonstration without authentication; it does not provide investment advice or live market data.

[Repository and setup](https://github.com/imaddaya/research-request-desk) · [Verification](https://github.com/imaddaya/research-request-desk/blob/main/docs/VERIFICATION.md)

### CareerHub

A private Python workspace for application records, project-to-technology matching and PDF CV generation.

- Combines demonstrated project evidence against required technologies and preserves application and CV history.
- Imports spreadsheet/text records and renders company-named PDF CVs with ReportLab.
- Generates native Google Sheets batch updates, with persistent JSON records in Google Drive managed through connected tools.
- Automated unit tests and a reproducible command-line demonstration with illustrated usage steps.

### SlotDesk — Appointment Booking QA Lab

A booking application and QA portfolio using **React, TypeScript, FastAPI and PostgreSQL**, with customer, provider and staff workflows.

- Booking, atomic rescheduling, availability rules and FIFO cancellation offers with expiry and idempotent acceptance.
- Passed 37 backend tests, 42 Chromium/Firefox/phone-emulation checks, 35 Postman assertions, SQL invariants and three k6 checks, plus a real desktop/mobile waitlist flow.
- Reproducible defect reports, fixes and regression tests.
- Matched Docker/QA runtimes and schema checks. Application dependency audits are clean; optional Android QA tooling retains 13 advisories and real-device checks remain unverified.

[Repository and setup](https://github.com/imaddaya/appointment-booking-qa-lab) · [Verification and scope](https://github.com/imaddaya/appointment-booking-qa-lab/blob/main/docs/VERIFICATION-UPGRADES.md) · [Defect reports](https://github.com/imaddaya/appointment-booking-qa-lab/tree/main/qa/defects)

### Care Claims Mart

A local synthetic-claims reporting mart using **Python, SQLite / SQL, JavaScript, HTML and CSS**.

- One-claim fact grain with date, provider and category dimensions; SQL star-schema reporting.
- Transactional CSV staging/ETL, exact integer-cent measures, duplicate-safe loads, rejected-row audit and source-batch lineage.
- Filtered monthly/provider/category reports and CSV exports; existing claims survive conflicting re-imports.
- Passed 20 backend/HTTP tests, an actual Chromium import/filter/export/recovery/mobile workflow and Firefox report checks. Synthetic learning data only; no production or clinical claims.

[Repository and local setup](https://github.com/imaddaya/care-claims-mart) · [Data-model learning guide](https://github.com/imaddaya/care-claims-mart/blob/main/docs/DATA-MODEL.md) · [Verification and captures](https://github.com/imaddaya/care-claims-mart/blob/main/docs/VERIFICATION.md)

### Open Career

An in-progress career platform using **Django REST Framework, PostgreSQL, Next.js, React and TypeScript**.

- Verified accounts, password recovery, private profiles and owner/version-protected CV PDF management.
- Salary-transparent job filters and private saved-application stages/notes with independent draft preservation and stale-write rejection.
- Passed 131 backend tests in each settings mode, 223 frontend tests and two actual Chromium workflows. Session/CSRF/owner checks remain enforced; no applications or real emails are sent by the demo workflow.

[Repository and local setup](https://github.com/imaddaya/open-career)

### Support Ticket Pipeline

A full-stack support-ticket application using **Python, FastAPI, PostgreSQL, Celery, Redis, React and TypeScript**, with **local Ollama AI integration**.

- CSV ingestion with row-level validation, duplicate prevention, import reports and paginated ticket search.
- Separate background workers for ingestion and AI processing, with persisted job progress and explicit retries.
- Structured AI category and summary suggestions, original-ticket preservation and editable human reviews.
- Assignees, ticket stages and a deadline-ordered overdue queue, with version checks and workflow drafts preserved across polling.
- Passed 28 backend tests, 11 frontend tests and five production-build Chromium flows, plus a real Redis/Celery worker check. Python/npm audits reported zero known vulnerabilities; live-provider results remain historical.

[Repository and setup](https://github.com/imaddaya/support-ticket-pipeline) · [Architecture](https://github.com/imaddaya/support-ticket-pipeline/blob/main/docs/ARCHITECTURE.md) · [Verified demo and test evidence](https://github.com/imaddaya/support-ticket-pipeline/blob/main/docs/VERIFICATION-UPGRADES.md)

### Stock Portfolio Tracker

A full-stack stock portfolio application using **Python, FastAPI, SQLAlchemy, PostgreSQL, React, Next.js and TypeScript**.

- Authentication, stock search, saved portfolio symbols, Alpha Vantage market data and historical charts.
- JWT validation, encrypted API-key storage, database-backed market caching and timezone-aware email summaries.
- Immutable decimal buy/sell records and weighted average positions persist in PostgreSQL across browsers; request IDs and owner locks prevent duplicate trades and overselling.
- Owner-bound adds/trades/removals and late-response session protection; verified with 30 PostgreSQL tests, eight controlled browser checks, a real account workflow and rebuilt-container persistence/mobile checks.
- Python/Node runtimes and lockfiles align; actual environment/image/npm audits found zero known vulnerabilities. Fresh SMTP and market-provider calls were not exercised.

[Backend and setup](https://github.com/imaddaya/stock-tracker-backend) · [Frontend and setup](https://github.com/imaddaya/stock-tracker-frontend) · [API tests](https://github.com/imaddaya/stock-tracker-backend/tree/main/backend/tests) · [Playwright test scope](https://github.com/imaddaya/stock-tracker-frontend/blob/main/docs/TESTING.md)

### LedgerFlow

An **educational fintech simulation** using **Java, Spring Boot 4, Spring Security, JPA/Hibernate and Angular**.

- Recurring simulated requests with pause/resume/cancel, separate approval for every occurrence, refunds and CSV reconciliation.
- Role-based access, lost-response retry protection, transaction locking and balanced double-entry journals.
- Verified 17 H2/MockMvc tests, four PostgreSQL checks, four frontend tests and actual recurring browser workflows. Upgrade/restart retained existing records; Maven runtime and npm scans found zero known advisories.

The application uses sample accounts and simulated transactions.

[Repository and local demo](https://github.com/imaddaya/ledgerflow) · [Architecture](https://github.com/imaddaya/ledgerflow/blob/main/docs/ARCHITECTURE.md) · [Verification record](https://github.com/imaddaya/ledgerflow/blob/main/docs/VERIFICATION-UPGRADES.md)

### Renal Tumor Subtype Classification

A university project comparing histopathology image-classification models using **Python and PyTorch**, including **ResNet18, attention-based MIL, Vision Mamba and KAN variants**.

- Training and evaluation workflows with confusion matrices, precision, recall and F1-score.
- FastAPI inference services and a React interface for image upload and model comparison.
- Sequential batch experiments with sample labels, retries, cancellation and CSV-exportable browser history.
- Passed 15 CPU/API tests, six queue-model tests and three Chromium workflows using synthetic inputs; trained checkpoints/dataset and CUDA execution remain unavailable or unverified.

[Repository and setup](https://github.com/imaddaya/renal-tumor-subtype-classification)

### Movie Watchlist

A **React** application for discovering movies and TV shows through the **TMDB API**, using **React Router, Zustand, Axios and Vite**.

- Save titles with viewing stages, personal ratings, notes and stage filters in a browser-local watchlist.
- Loading states, API error handling and missing-token feedback.
- Legacy migration and damaged-entry recovery preserve valid saved titles. Verified with 11 Vitest tests and a Chromium production-preview workflow; dependency audit reported zero known vulnerabilities.

[Repository and setup](https://github.com/imaddaya/Movie-Watchlist)

### BudgetWise — Personal Expense and Budget Tracker

A **Python/FastAPI, PostgreSQL and Next.js/React** personal budgeting application with verified accounts, expense categories, monthly budgets and spending summaries.

- Exact-decimal amounts, owner-bound HttpOnly sessions, idempotent expense retries and concurrent-write protection.
- Independent budget drafts survive unrelated saves; conflicts require explicit discard before reloading.
- Verified with 14 real PostgreSQL/API tests and five Chromium checks; frontend build and dependency audits passed.

Source repositories are private. Uses a local development code outbox and USD; no bank integration or production deployment is claimed.

### Social Media API (private)

A **Python/FastAPI and SQLAlchemy** backend for authenticated profiles, posts and comments, using PostgreSQL or SQLite.

- Author-only changes, Argon2 password storage, expiring bearer tokens and password-change token invalidation.
- Bounded feeds, private-field exclusion and rollback when records disappear during an edit.
- Passed 22 SQLite and 22 PostgreSQL tests, actual container HTTP/Swagger checks and exact restart retention. Native and container dependency scans found zero known vulnerabilities.

Source remains private. This is a local backend with Swagger, without a separate social-feed frontend or production deployment.

## Interests

Software engineering · Backend development · Full-stack development · QA automation · Machine learning · Computer vision

---

⚡ Fun fact: I finished Luxor on hard mode.
