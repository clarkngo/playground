# Playground Changelog

All changes across the project, newest first.
Detailed entries are in `changelog/<collection>.md`.

Tags: `[bug]` `[feature]` `[ux]` `[refactor]`

---

## 2026-12-08

### [ux] Hub page — modernized look and feel
- `index.html` — glassmorphism cards, ambient gradient background, hero banner with live stats and greeting, refreshed nav/hover states, plus a footer color-mismatch fix and a null-crash fix in the section-collapse logic

## 2026-07-15

### [feature] Aviation — new industry primer
- `primer/industry/aviation/index.html` — 12-tab primer covering airlines, aircraft OEMs (Boeing/Airbus), MRO, and air traffic control; added to `primer/index.html` sidebar and grid

## 2026-06-08

### [feature] Morse Hydraulics — Assembly Builder prototype
- `projects/morse-hydraulics/app/assembly/v1.html` — new 4-step Assembly Builder wizard: hose series picker (7 Manuli series) → dash size (-4 to -24) → End 1 fitting (type + size) → End 2 fitting (with "same as End 1" shortcut) → OAL length (common presets + custom ±stepper) → spec summary card with inline SVG assembly diagram; wire pattern in diagram switches braided/spiral based on selected series
- `projects/morse-hydraulics/app/index.html` — moved Assembly Builder from Planned → Built section; added card with v1 link

## 2026-06-07

### [feature] Morse Hydraulics — Hose ID prototype + app hub + folder restructure
- `projects/morse-hydraulics/app/hose-id/v1.html` — new Hose ID wizard: 4-screen visual flow (wire construction → cover color → size → result); SVG braided/spiral wire pattern diagrams; circle cross-section size picker; result maps to Manuli series stocked at Kent (GISO/13, GISO/21, ROCK/4SH, DIAMONDSPIR, etc.) with stocked/verify badges
- `projects/morse-hydraulics/app/index.html` — app hub landing page listing all built prototypes (Fitting ID v1+v2, Hose ID v1) and planned apps (Assembly Builder, Crimp Spec, Customer Reorder, Van Load)
- `projects/morse-hydraulics/app/fitting-id/` — fitting-id prototypes moved into named subfolder
- `projects/morse-hydraulics/index.html` — Blueprint tab prototype link updated to point to hub

### [feature] Morse Hydraulics — v2 visual card prototype
- `projects/morse-hydraulics/app/v2.html` — alternate UI approach: 2-col SVG illustration cards on every screen; Screen 3 (connection type) shows color-coded diagrams of each tip shape (cone seat, parallel, flat face+O-ring, wide flare, tapered) so staff can hold fitting next to screen and match by shape; same wizard logic as v1
- `projects/morse-hydraulics/index.html` — Blueprint tab now links to both v1 (text wizard) and v2 (visual cards)

### [feature] Morse Hydraulics — Fitting ID wizard prototype + App Blueprint tab
- `projects/morse-hydraulics/app/index.html` — new mobile-first wizard prototype: 5-screen guided flow (orientation → gender → connection type → size → result), covers Metric Light/Heavy, BSP, ORFS, JIC 37°, NPT; brand shortcut chips for Komatsu/Toyota/CAT; back navigation; "not sure" escape hatch
- `projects/morse-hydraulics/index.html` — added App Blueprint tab (tab 8) documenting locked decisions, fitting families by evidence, wizard flow, open questions for next Kent visit, and Phase 2 roadmap

## 2026-06-04

### [bug] Lab 09 — Reflection unlock broken on completion and on reload
- `cryptography-labs/09-secure-implementation.html`: moved `checkReflectionLock()` inside `updateObj()` so it fires immediately when the last objective is completed; also added call after `loadState()` for the reload case

---

## 2026-06-02

- [feature] `projects/morse-hydraulics/index.html` — Visit 1 findings: confirmed 8 branches, 3–4% inventory loss, SAP B1/Azure migration, 30-min counter avg, change management gap; AI Opportunities rewritten around confirmed projects; Engagement Log updated

## 2026-06-01

- [feature] `projects/morse-hydraulics/index.html` — New client project reference: Morse Hydraulics. 6-tab visual brief covering company overview, industry primer, operations map, AI opportunities, comparable companies, and engagement log.

## 2026-05-22

- [feature] `classroom-activities/data-governance/module-07-deliverables.html` — Module 07 deliverables page; indigo theme; 19-cell notebook viewer with employees_df (salary/SSN sensitivity), analyst_view, login simulation, masked_df email output; notebook file added to submission folder
- [feature] `classroom-activities/data-governance/module-07.html` — Module 07 lab guide: Data Security, RBAC &amp; Authentication; indigo theme; 10 parts covering RBAC concepts, restricted views, authentication simulation, email masking, OpenMetadata roles/policies/tags; index.html updated with Module 07 card

## 2026-05-21

- [feature] `classroom-activities/data-governance/module-06.html` — Module 06 lab guide: Data Architecture, Modeling &amp; Read-Only Data Stores; amber theme; 9 parts covering Bronze/Silver/Gold layers, dimensional modeling, Delta versioning, OpenMetadata integration; index.html updated with Module 06 card

## 2026-05-17

- [feature] `team-project/hdd-failure/viewer.html` — New Jupyter notebook viewer: 5-notebook sidebar, dark gold theme, markdown + syntax-highlighted code cells, Databricks table parsing, large HTML toggle, auto-loads NB01
- [feature] `team-project/hdd-failure/meeting.html` — Team Meeting Guide: scroll narrative covering all 5 notebooks with WHY explanations, actual results (AUC-ROC 0.8604, confusion matrix, AFR table, SMART spike bars), GBT vs baseline comparison, next steps
- [feature] `team-project/hdd-failure/index.html` — Added Notebook Viewer and Team Meeting Guide quick-access buttons; Add precision analysis section to NB05 Step 4

## 2026-05-10

- [feature] `classroom-activities/data-governance/module-05.html` — Module 05 lab guide (Data Ingestion & Medallion Architecture, SmartFactory IoT case study, purple theme, 6 parts, Bronze/Silver/Gold badges)
- [feature] `classroom-activities/data-governance/module-05-deliverables.html` — Module 05 student submission page (D1 notebook viewer 10 cells, D2 OpenMetadata placeholders x4, D3 Data Lake vs Warehouse 6-feature table, D4 IoT architecture pipeline table)
- [feature] `classroom-activities/data-governance/index.html` — Module 05 card added (purple #6e40c9 theme)

## 2026-05-07

- [feature] `digital-twin/01-intro.html` — "Types of Digital Twins" interactive section (Levels 1–5) with animated capability bars and click-to-select level strip
- [feature] `wild-rift/thex-mecha.html` — Move List guide panel added (open by default); color-coded key badges, ability descriptions, cooldowns, strategy tips; toggle with `?` button or `H` key

## 2026-05-07

- [feature] `wild-rift/thex-mecha.html` — T-Hex Mecha mini-game (WASD pilot, F mount, G dismount, Q/W/E/R abilities, enemy cubes, skill bar with cooldowns); Wild Rift section added to homepage

## 2026-05-26

- [feature] `class-notes/data-governance/module-08.html` — 17-section class notes on "Integration": SOA, ESB, orchestration vs choreography, API architecture (L3/L7), API gateway (single vs nested), microservices, FaaS (Prime Video case study), service mesh, data integration vs interoperability, streaming architecture, CDC, Apache Flink, event-driven architecture (mediator vs broker topology), and integration governance model; index updated to 8 modules

## 2026-05-19

- [ux] `index.html` — Class Notes section: replaced two individual module cards with a single "Data Governance" hub card (links to 7-module index) + Classroom Activities card; nav badge updated to 2
- [feature] `class-notes/data-governance/module-07.html` — 17-section class notes on "Governance & Security in Scaled Architecture": ABAC, data ownership, DSAA, classification matrix, SSO/JIT, partitioning, and security reference architecture; index updated to 7 modules

## 2026-05-06

- [feature] `class-notes/data-governance/module-06.html` — 17-section class notes on "Architecture": RDS/ORDS, CQRS, data design, ingestion patterns, tier stack, replication, access control, and intelligent delivery; index updated to 6 modules
- [feature] `class-notes/index.html` + `class-notes/data-governance/index.html` — class notes index pages; Data Governance course card links to module list; all 5 module breadcrumbs updated with clickable "Class Notes" and "Data Governance" links
- [feature] `class-notes/data-governance/module-05.html` — 17-section class notes on "Collection": architecture evolution (P2P → ESB → Warehouse → Lake → Lakehouse), DDD, golden source rules, data delivery contracts, and data staging

---

## 2026-05-05

- [bug] `cryptography-labs/01-cia-triad-authentication.html` — screenshot upload objective now triggers correctly; fixed call order and added try/catch around localStorage quota errors
- [bug] `cryptography-labs/01-cia-triad-authentication.html` — state now persists on refresh (quiz, password, screenshot); Export PDF button now appears after Save Reflection; root cause was screenshotDataUrl bloating localStorage and causing silent quota failures across all saves

---

## 2026-05-17

### [feature] HDD Failure — Genie Code NB01 prompting guide + managed Delta table pattern
- `team-project/hdd-failure/index.html`: added 4-step Genie Code / Databricks Assistant prompting guide to Tab 2; all notebook storage updated from DBFS paths to managed Delta tables (`backblaze_master_delta`, `backblaze_features_delta`)

---

## 2026-05-17 (solo scope rework)

### [ux] HDD Failure project — solo/Q4-2025 scope adaptation
- `team-project/hdd-failure/index.html`: adapted all 5 tabs from a 4-person multi-year template to a solo Databricks Community Edition implementation using Q4 2025 (92 files); 4-member cards replaced with 4-notebook sequential workflow; lag/velocity feature engineering added as NB03; free-tier guardrails documented (3-fold CV, 4-combo max, .cache() before fit); Accuracy explicitly omitted; Delta Lake replaces Parquet throughout; intra-quarter temporal split (Oct–Nov train / Dec test)

---

## 2026-05-03

### [feature] Team Project — HDD Failure Prediction using Backblaze Drive Stats
- `team-project/hdd-failure/index.html`: 5-tab project workspace with gold theme — S.M.A.R.T. domain learning, 4-member task boards, GBTClassifier pipeline, temporal split guidance, and paper structure
- `team-project/hdd-failure/pm.html`: interactive PM dashboard — 36-task Kanban, 8-risk register, 5-meeting accordions; localStorage persistence; gold accent
- `team-project/index.html`: HDD project card added; active count 1 → 2
- `index.html`: HDD collection card added to Team Projects section; nav badge 1 → 2

---

## 2026-04-29

### [bug] Lessons learned — Module 04 guide missing `expired_data` saveAsTable step
- `lessons-learned/bug-fixes.md`: added entry — lab guide Part 3 skipped saving `expired_data` as a Databricks table; without it, students have no catalog entry to tag "Expired" in OpenMetadata and cannot complete D2

### [feature] Lessons learned — PySpark saveAsTable format anti-pattern documented
- `lessons-learned/bug-fixes.md`: do not use `.format("parquet")` or redundant `.format("delta")` when saving a plain DataFrame; omit format for standard saves, use explicit delta only when Delta features follow

### [feature] Data Governance Module 04 — FinBank Data Lifecycle Management
- `classroom-activities/data-governance/module-04.html`: full lab guide with 6-part answer key, lifecycle status badges, Delta SQL blocks, dataset preview, teal color scheme
- `classroom-activities/data-governance/module-04-deliverables.html`: student submission page with 8-cell notebook viewer, OpenMetadata screenshots, retention policy table, recovery strategy table, and reflection
- `classroom-activities/data-governance/index.html`: Module 04 card added (teal accent, Delta Lake/Lifecycle/Retention Policy tags)

---

## 2026-04-28

### [feature] `class-notes/data-governance/module-04.html` — Module 4: Data Sustainment
- New 17-section class notes page: roles & hats matrix, people layers, controls & data flow, completeness, validation rules, capability model (MDM golden records), quality assessment, availability, data discovery, redundancy/aggregation, security & authorization (RBAC/ABAC), org contexts, lifecycle risk points

## 2026-04-27

### [feature] The Pitt — Stryker post-apocalyptic escape room
- `escape-room/the-pitt/index.html`: 3-chamber escape room for Stryker employees; codes 1941 / MAKO / TOGETHER; live timer, clue log, debrief screen

---

## 2026-04-26

### [feature] Data Governance homepage — Module 03 card added
- `classroom-activities/data-governance/index.html`: Module 03 card with red accent, HIPAA/PHI/PII tags, links to lab guide and deliverables; Module 02 badge promoted to Live

### [feature] Module 03 deliverables page created, matching module-01/02 pattern
- `classroom-activities/data-governance/module-03-deliverables.html`: new standalone student submission page with notebook viewer, 4-screenshot gallery, policy table, risk matrix, and reflection
- `classroom-activities/data-governance/module-03.html`: deliverables section stripped back to simple "Required Submissions" list + link to deliverables page

---

## 2026-04-23

### [feature] Workshop Proposal v2 added with cross-navigation
- `workshop-planning/implications-of-ai-for-police-firefighters-paramedics-proposal-v2.html`: new 1-hour format proposal added
- `proposal-v1.html` and `proposal-v2.html`: floating nav bar appended linking ← Planning Doc | v1 | v2
- `implications-of-ai-for-police-firefighters-paramedics.html`: "Workshop proposals" card added at top of Context tab with links to both proposals
- `index.html`: v2 card added, section count 2→3, nav badge 2→3

### [feature] Workshop Proposal v1 + Case Studies tab added
- `workshop-planning/implications-of-ai-for-police-firefighters-paramedics-proposal-v1.html`: new formal proposal doc (v1)
- `implications-of-ai-for-police-firefighters-paramedics.html`: Case Studies tab with 4 real deployments (Corti×SFD, Longeye×Redmond PD, Prepared 911, Overland AI×Cal Fire)
- `index.html`: proposal card added, section count and nav badge updated to 2

### [feature] Case Studies tab — 4 real deployments organized by Seattle / Washington / US
- `workshop-planning/implications-of-ai-for-police-firefighters-paramedics.html`: New tab with Corti×SFD, Longeye×Redmond PD, Prepared 911, and Overland AI×Cal Fire — each with challenge, AI use, stat callouts, and source link

### [feature] KPI Impact tab — 22 KPIs across Police, Fire, and EMS with positive/negative AI impact
- `workshop-planning/implications-of-ai-for-police-firefighters-paramedics.html`: New tab with baseline vs. AI-adjusted KPIs for each department, direction pills, tool attribution, and facilitator takeaway

### [feature] AI Tools tab — 15 curated first-responder tools with Traffic Light guide
- `workshop-planning/implications-of-ai-for-police-firefighters-paramedics.html`: New tab with all 15 tools from clarkngo.github.io/AI-tools (Police, EMS, Fire, Dispatch sections) + Traffic Light placement table

### [feature] Seattle AI Literacy — renamed and rebuilt for police, firefighters & paramedics
- `workshop-planning/seattle-ai-literacy.html`: Title, all tab content (Context/Audience/Themes/Formats/Questions) rewritten for SPD/SFD/EMS audience; 6 first-responder role cards; priority matrix columns updated; workshop formats rewritten with first-responder scenarios

### [feature] Seattle AI Literacy — Hands-On Activities tab with 5 scenarios
- `workshop-planning/seattle-ai-literacy.html`: New tab with hallucinated DUI report, 60-hr call stack, 911 language barrier, bias audit, and safe prompt challenge — each with source input, AI conversation, and reveal-on-demand answer key

### [feature] Seattle AI Literacy — real-world tools, risks, and safe-use framework
- `workshop-planning/seattle-ai-literacy.html`: Added sections 2a–2c to Safe-Vibe tab: Code Four/Longeye/Prepared tool case studies, bias/legal risk evidence, and "so what now?" structured safe-use guidance

### [feature] Data Governance — Module 3: Data Protection
- `class-notes/data-governance/module-03.html`: 22-section module covering CIA Triad, data classification chart, network/perimeter security, encryption (DEK/KEK/KMS/CMEK), IAM evolution (Kerberos → SAML → OAuth → Zero Trust), cloud shared responsibility model, IoT security, exfiltration threats, DLP, SIEM, incident response lifecycle, HIPAA/GDPR/CCPA, and ISACA/COBIT

## 2026-04-22

### [ux] Seattle AI Literacy page — typography and visual refresh
- `workshop-planning/seattle-ai-literacy.html`: modern fonts, tab bar, cards, tables, and motion tuned for long-form reading

### [feature] Seattle AI Literacy — Safe-Vibe Public Safety Lab proposal tab
- `workshop-planning/seattle-ai-literacy.html`: new tab with university public-safety AI hub proposal, landscape, case studies, narrative, BWC lab scope, and president alignment matrix

---

## 2026-04-21

### [feature] Seattle AI Literacy page — added Sample Workshop #1 tab for first responders
- `workshop-planning/seattle-ai-literacy.html` now includes a dedicated tab with a complete 90-120 minute public safety workshop outline and activity flow
- Added embedded SPD AI use-case diagram image and caption in the workshop tab to support policy boundary discussion
- Added embedded Washington AI policy framework infographic and caption to broaden policy context discussion
- Added click-to-zoom image lightbox interaction for workshop graphics
- Added downloadable `Washington_AI_Blueprint.pdf` resource link to the workshop Resources tab
- Added a university-led 2-hour "First Responder AI Lab" module set with traffic-light legal-use matrix and redline exercise details
- Added an EMS/Fire-focused sandbox module with 3 practical activities, Private-RAG setup guidance, and a green-light policy matrix
- Added a high-level overview plus subsection jump navigation inside Sample Workshop #1
- Increased color contrast for the Sample Workshop #1 overview and subsection navigation chips
- Added a Pillar 3 summary and explicit workshop-to-city-objective mapping section in Sample Workshop #1
- Updated Sample Workshop #1 styling with stronger visual contrast and varied section/card treatment for better long-form readability
- Added a new 60-minute First Responder AI Sandbox hands-on lab section with track-specific activities and checkout deliverables

---

## 2026-04-19

### [feature] PM Dashboard — interactive Kanban, timeline, risks, meeting log for Predictive Maintenance project

### [feature] Team Projects section — Predictive Maintenance (Spark MLlib)
- New `team-project/` directory with 5-tab project workspace: domain learning (AI4I 2020 failure modes, XAI), 4-member action items, project framework, course alignment, and EDSIG/CONISAR paper guide

---

## 2026-04-18

### [ux] Collapsible content sections + collapsible sidebar nav
- All content sections collapse/expand on header click; state persists in `localStorage` (`pg-collapsed-sections`); all collapsed on first visit
- Sidebar nav sections collapse/expand on label click; state persists in `localStorage` (`pg-nav-collapsed`)
- Collections nav section has three subgroups: System Design, Security & Crypto, Applied Learning — each independently collapsible
- Search auto-expands content sections to surface results; restores saved state on clear
- Sidebar filter auto-expands the targeted content section

### [feature] New Workshop Planning section — AI Literacy for Seattle City Staff
- New `workshop-planning/seattle-ai-literacy.html`: 6-tab planning doc extracting audience, themes, formats, and open questions from Seattle's 2025–2026 AI Plan
- Added Workshop Planning nav section and content block to `index.html`

### [bug] Fix Classroom Activities homepage card to link to data-governance index
- Changed `classroom-activities/data-governance/module-01.html` link to `index.html` in `index.html`
- Updated card title and description to reflect the full Module 1 &amp; 2 collection

---

## 2026-04-16

### [feature] HOS01A — default light mode, screenshot upload UI, PDF screenshots section
- Swapped `:root` to light theme vars; dark theme now under `[data-theme="dark"]`
- Theme init script and toggle button default to `light` / sun icon
- Added screenshot upload CSS (`.ss-upload-btn`, `.ss-preview-img`, `.ss-remove-btn`) and PDF print styles
- Added upload buttons for all 5 screenshot deliverables (ss-01 through ss-05) with localStorage persistence
- Added `#pdf-screenshots` section populated at print time by updated `exportPDF()`
- Step reference panel now open by default (`.ref-body.open`, `.ref-toggle.open`)
- Added `initScreenshots()` call in `init()` and theme-icon sync on page load

### [feature] HOS workflow files — light/dark mode toggle with CSS variables
- All 10 HOS files now use CSS custom properties and a navbar toggle button persisted to localStorage

### [feature] Add HOS hub and CS445 activity links to playground homepage
- Added `hos/index.html` card (HOS Hub — CityU hands-on) to Dev Foundations section in `index.html`
- Kept existing `hos/dev-foundations-activities-hos/index.html` card alongside it

## 2026-04-16

### [feature] Dev Foundations Activities — course info + resource links across all 10 labs
- Added CS445 course line and 4 resource links (repo, codespace setup, work submission, screenshot submission) to all 10 activity HTML files

## 2026-04-15

### [feature] Module 02 deliverables page with 4 required + 5 supplementary screenshots
- Created `module-02-deliverables.html` with D1–D5 submission structure and supporting evidence grid
- Wired deliverables link into `index.html` Module 02 card

### [feature] Data Governance classroom activities — section homepage + Module 02 lab
- Created `classroom-activities/data-governance/index.html` section homepage with navigatable module cards
- Created `classroom-activities/data-governance/module-02.html` — GlobalTrust Bank DQ lab (Databricks + OpenMetadata)
- Updated breadcrumbs in `module-01.html` and `module-01-deliverables.html` to link to new section homepage

### [feature] Add Module 2 card to homepage
- Added Module 2 card to the Class Notes section in `index.html`; updated section count from "1 module" to "2 modules"



### [feature] Data Governance Module 2 class notes
- New file `class-notes/data-governance/module-02.html`: 19 sections covering data quality dimensions, enterprise data dictionary, top-down vs bottom-up dictionary building, semantic matching with NLP, OLTP→OLAP→Reporting integration, metadata management, lineage tracking, ETL tools, encryption, IAM, retention, governance tools landscape, and automation at scale

## 2026-04-14

### [feature] Predictive Maintenance primer — Domain Knowledge tab (tab 13)
- Added 13th tab to `primer/industry/predictive-maintenance/index.html`: CNC physics, all 5 failure modes in depth, feature correlations, product type significance, synthetic vs. real data, and ML intuition for manufacturing PdM



### [feature] AI4I 2020 dataset guide — domain knowledge section
- Added 6-part domain knowledge section to `deep-dives/ai4i-2020-dataset-guide.html`: CNC physics, all 5 failure modes in depth, feature correlations, product type significance, synthetic vs. real data caveats, and ML intuition for manufacturing PdM

## 2026-04-13

### [feature] Predictive Maintenance & IIoT — new industry primer + AI4I 2020 dataset guide
- New 12-tab industry primer: `primer/industry/predictive-maintenance/index.html` — OEE, MTBF, digital twins, IIoT stack, all 5 AI4I failure modes, real incident case studies
- New deep dive: `deep-dives/ai4i-2020-dataset-guide.html` — feature dictionary, failure mode cards, class imbalance visuals, derived feature Python code, ML modeling considerations

## 2026-04-12

### [ux] `classroom-activities/data-governance/module-01-deliverables.html` — timeline collapsed by default with expand affordance
- Timeline starts collapsed; animation plays only on first expand (not on page load)
- Header styled as a bordered button (border + background hover) so it reads as interactive
- Persistent summary row below header (always visible): 🗂 6 phases · 🔢 20 steps · ⚠️ 3 blockers resolved + italic "click to expand" hint
- `hasPlayed` flag prevents re-running animation if user collapses and re-opens

### [ux] `classroom-activities/data-governance/module-01-deliverables.html` — collapsible timeline
- Added collapse toggle to "How I Built This" section: click header to hide/show the full 20-step animation
- Chevron (▼/▶) rotates on toggle; `max-height` + `opacity` transition for smooth open/close
- Fixed overflow clipping bug: added `position: relative` to `.tl-body` so absolutely-positioned spine/dot children are properly contained

### [refactor] `classroom-activities/data-governance/module-01/` — rename long case study folder
- Renamed `Module 01 Case Study Enterprise Data Governance Foundation/` → `module-01/` to match kebab-case convention
- Updated all `src` paths in `module-01-deliverables.html` (9 screenshots + iframe)

### [refactor] `classroom-activities/data-governance/module-01-deliverables.html` — move and rename deliverables page
- Moved from `submission/deliverables.html` → `data-governance/module-01-deliverables.html` (sibling of `module-01.html`)
- Updated all relative paths: nav back-link, breadcrumb Playground link, 9 screenshot srcs, iframe src

### [feature] `classroom-activities/data-governance/.../submission/deliverables.html` — process flow animation
- Added animated vertical timeline: 6 phases · 20 steps tracing the full activity workflow (env setup → MySQL/Airflow config → data ingestion → metadata tagging → ownership → reflection)
- Staggered CSS fade-in with 260ms per step; animated spine fill grows as steps appear; phase headers with per-phase color theming
- Alternating left/right card layout (CSS 3-col grid); step number badges; blocker/fix/milestone tags; graduation finale node
- Replay button resets and re-runs the full animation

### [feature] `classroom-activities/data-governance/.../submission/` — Module 01 deliverables page + renamed screenshots
- Renamed 9 screenshots with deliverable-prefixed names (`01-databricks-notebook.png`, `02-glossary-three-terms.png`, `03-metadata-*.png`, `04-ownership-roles.png`, `00-setup-*.png`)
- Created `deliverables.html`: 5-section submission page with progress checklist, screenshots, embedded Databricks notebook iframe, rendered lessons-learned markdown, and 4 setup evidence screenshots

---

### [bug] `classroom-activities/data-governance/module-01.html` — fix org chart connector lines
- Replaced single centered `org-vline` between rows with proper branching connectors: `org-down-3` (CDO → 3 Owners), `org-vline-3` (3 parallel Owner → Steward lines), `org-up-3` (3 Stewards → Data Consumers)
- All nodes now have visible connecting lines; Customer and Marketing columns no longer appear disconnected

---

## 2026-04-14

### [feature] `stc-strategy/higher-education-summit-2026` — §05 Strategic Mapping section added
- New section maps 4 summit observations to dean-level strategic consequences (product differentiation, retention risk, structural failure, placement pipeline); includes a 5-row "So What" Ladder table and tactical framing suggestion; Open Questions → §06, Next Steps → §07

## 2026-04-09

### [feature] NCyTE AI for Educators Workshop 2025 — conference notes + STC strategy
- New notes: `conference-notes/ncyte-workshop-2025/index.html` — 7 sections (agenda, CO-STAR, grade weight flip, C2PA, QTI, NotebookLM, tools, synthesis, reflections); new applied doc: `stc-strategy/ncyte-workshop-2025/index.html` — 6 sections mapping workshop to CS445, CS628, BSAI, and NCyTE partnership opportunity; both index pages and root `index.html` updated (badges 1→2)

### [feature] `stc-strategy/` — new collection applying external insights to CityU STC
- New hub: `stc-strategy/index.html`; first document: `stc-strategy/higher-education-summit-2026/index.html` — 6 sections mapping summit insights to BSAI, MSAI, CS445, CS628, and the AI committee; includes validated practices, gaps, 8 opportunities, 7 open questions, and 9 prioritized next steps

### [feature] `conference-notes/` — new section with Higher Education Summit 2026 notes
- New hub: `conference-notes/index.html`; new notes: `conference-notes/higher-education-summit-2026/index.html` — 12 sections covering keynote, 2 panels, 3 breakout sessions, closing discussion, synthesis, and personal reflections; root `index.html` updated with nav link and card

### [feature] `index.html` — Class Notes and Class Activities sidebar + sections
- Added "Classroom" nav group in sidebar with links for Class Notes (badge 1) and Class Activities (badge 1)
- Added `data-section="class-notes"` section: card for `class-notes/data-governance/module-01.html`
- Added `data-section="classroom-activities"` section: card for `classroom-activities/data-governance/module-01.html`
- Both sections searchable via existing `/` search filter

### [feature] `class-notes/data-governance/module-01.html` — Data Governance Module 1 class notes
- 17-section notes page: DMBOK definitions, data quality, catalog/discovery, CIA triad in ETL, lineage, MDM (4 styles), 3 metadata types, EA roles, 3 pillars of trust, regulatory urgency; all raw-note placeholders filled with concrete examples

---

## 2026-04-26

### [feature] `classroom-activities/data-governance/module-03.html` — Module 03 Data Protection case study
- HealthSecure Inc. healthcare data breach scenario; 5 parts: data masking, RBAC, access simulation, security policies, risk assessment

---

## 2026-04-08

### [feature] `classroom-activities/data-governance/module-01.html` — Module 01 answered case study
- Full answer key for "RetailCorp: The Data Chaos Challenge": org chart, glossary, catalog, domains, policies, Databricks notebook

---

## 2026-04-07

### [feature] `primer/industry/enterprise-architecture/` — Enterprise Architecture industry primer
- 12 tabs: TOGAF/ArchiMate/C4, extended node–edge process flows, governance, data architecture chains; hub card + nav link in `primer/index.html`

### [feature] `hos/dev-foundations-activities-hos/` — verbatim PDF text in curated HOS pages
- `_pdf_extracts/hos04b_full.txt` + `hos_verbatim_pdf_append.py`; collapsible full step-by-step extraction under each HOS02–10 handout section

### [feature] `hos/dev-foundations-activities-hos/` — HOS03A–HOS10A curated handouts
- `build_hos_curated_03_10.py` splices structured PDF sections + figure grids; `generate_hos_02_10.py` skips modules 02–10; eight workflow HTML files updated

### [feature] `hos/dev-foundations-activities-hos/` — HOS02A curated handout (HOS01 pattern)
- `02-git-repositories-refactoring-hos-workflow.html` — replaced generated `<pre class="hos-pdf-full-raw">` block with structured `<section class="hos-pdf-source">`: metadata, Before You Start, uploads, Key Concepts, Sections 1–4 with `<h3>` steps, commands in `<span class="hos-cmd">`, code in `<pre class="hos-pre-df">`, 31 figures placed by section; `.hos-pdf-note` for PDF callouts; scenario box un-escaped; `generate_hos_02_10.py` skips module 02; `build_hos02_curated_handout.py` reapplies splice after template edits

### [bug] `hos/dev-foundations-activities-hos/` — HOS02–10 layout + HOS04 PDF merge
- **Symptom:** Broken `pdf-header` / missing lab header on generated pages; HOS04 needed both database PDFs. **Root cause:** Handout splice indices were taken from the template *before* injecting `.hos-pdf-full-raw` CSS, so `start` pointed into the middle of `<div id="pdf-header" class="pdf-only">`. **Fix:** Compute `start`/`end` after the inject; merge `HOS04A - Databases - without Docker.pdf` text + `hos04b-pdf-figures/` via `build_handout` alt block; spine comment uses `m["hos"]`.
- `lessons-learned/bug-fixes.md` — documented stale `index()` / splice after earlier generator edit pattern.

### [feature] `hos/dev-foundations-activities-hos/` — HOS02A–HOS10A generated activities + hub
- Nine HTML pages from CS445 PDFs (Git, Flask, databases, pytest, UML, security, CI/CD, Azure Functions, AWS Lambda): full text extract + figures, shared drag/drop + dual simulator shell
- `generate_hos_02_10.py` — fixed prompt-block regex (three closing `</div>`) and `esc_html_body` so reference labels are not double-entity-encoded
- `index.html` — cards for modules 02–10

### [feature] `hos/dev-foundations-activities-hos/` — HOS01A PDF screenshots as PNG assets
- `hos01a-pdf-figures/` (17 images) inlined in handout section

### [feature] `hos/dev-foundations-activities-hos/01-github-codespaces-hos-workflow.html` — full HOS01A PDF handout inline
- Complete cookbook copy + Dockerfile + print-friendly styles

### [refactor] `hos/full-stack-dev/` — CS628 track; Module 10 at `full-stack-dev/module-10/`
- Mini-hub `hos/full-stack-dev/index.html`; `hos/index.html` card + `.hos-hub-sublink`; prior `hos/module-10/` path retired
- Dev Foundations HOS unchanged at `hos/dev-foundations-activities-hos/`; `shared.css` includes `.hos-hub-cross`

### [feature] `hos/dev-foundations-activities-hos/` — HOS01A GitHub Codespaces workflow activity + hub
- PDF-infused drag/drop sequence from CS445 handout; dual simulator; playground index card points to `hos/…`

### [refactor] deep-dives — removed `docs/ads-platform/`; mind map + video list on `ebay-ads` hub
- Deleted legacy `docs/ads-platform/` (old tabbed guide, wiki `.docx` exports, markdown notes); canonical content remains `deep-dives/ebay-ads/`
- `ebay-ads/index.html` — Reference materials: `ads-platform-mind-map.png`, thirteen YouTube bookmarks (from former `ebay-internals.md`); `shared.css` — `.ref-lead`, `.mind-map-fig`, `.video-ref-list`

### [ux] `hos/module-10-conversation-to-design.html` — footer credit (Clark Ngo)

### [ux] `hos/module-10-conversation-to-design.html` — 5.6 App.js sample indented in `<pre class="hos-code-snippet">`

### [ux] `hos/module-10-conversation-to-design.html` — Section 2 Requirements Gathering styled (orange task headers, peach bodies, navy section title)

### [ux] `hos/module-10-conversation-to-design.html` — Section 4 architecture ASCII diagram fixed (`pre` + diagram table); component table header row semantic/styling

### [ux] `hos/module-10-conversation-to-design.html` — styles matched to CityU HOS10A PDF (callouts, Slack bubbles, navy banner)

### [ux] `hos/shared.css` — HOS10A Word Office theme colors (teal `#156082`, navy `#0E2841`, orange `#E97132`, blue `#0F9ED5`); light paper UI, title banner, section heading rails; recreated `hos/index.html`

### [refactor] deep-dives — `spark-ebay-supplement.html` (renamed); removed "classroom" wording from deep-dives hub, ebay-ads links, Spark supplement page, and CSS class names

### [ux] deep-dives/ebay-ads — interactive process node flow (placement path + measure/settle) on fundamentals section; `ads-pipeline-sim.js` `RETAIL` scenarios

### [ux] deep-dives/ebay-ads — removed disclaimer callouts; added "How ecommerce ads work" on hub; dropped reader tips and educational footers site-wide in that guide

### [feature] Industry primers — Data Governance tab (all 17 industries)
- New tab after Evolution: O'Reilly-style governance lenses (ownership, policy, metadata, quality, privacy, lifecycle), link to `data-gov-book/` supplement; nav/progress now 12 sections; `primer/tools/inject_datagov.py` + `datagov_data.py`; `primer/index.html` coverage labels updated to 12/12 for industry cards

### [ux] deep-dives/ebay-ads — interactive pipeline flow sims (`ads-pipeline-sim.js`, scenario buttons not dropdowns)

### [ux] deep-dives/ebay-ads — cooler high-contrast theme; CSS motion on Ch 3 tech cards & Ch 4 workflow pipelines (respects reduced-motion)

### [refactor] deep-dives/ebay-ads/ — hub + `ch/*.html` chapters; `ebay-ads-platform.html` redirects; `shared.css` (spark-book-style nav)
- Split former single-file guide into `deep-dives/ebay-ads/index.html` + five chapter pages; updated `deep-dives/index.html` card href; note in `docs/ads-platform/ebay-internals.md`

### [feature] eBay Ads Platform — Deep Dive system architecture guide (spark-book styled)
- New `deep-dives/ebay-ads-platform.html` — comprehensive 5-tab guide covering ad programs, tech stack (Kafka/Flink/Spark/Hadoop/ClickHouse/Prometheus/Sherlock/Control Center), A/B testing, and SRE operations playbook; integrated into deep-dives collection as entry #02

### [feature] Add Book Supplements section to playground home page
- `index.html` — new "Book Supplements" nav section + content section with cards for `spark-book/` (Learning Spark) and `data-gov-book/` (Data Governance: The Definitive Guide); both grouped as a collection with chapter counts and search tags

### [feature] Data Governance: The Definitive Guide — interactive book supplement (Phase 1)
- `data-gov-book/` — 3-page interactive companion: hub + Ch 1 (maturity model + 5-pillar trust simulator) + Ch 2 (role explorer + RACI decision matrix)

### [feature] Learning Spark interactive book supplement — Phase 1
- `spark-book/` — 4-page interactive companion to "Learning Spark 2nd Ed.": hub + Ch 1 (job flow animator + cluster topology), Ch 2 (lazy eval DAG builder), Ch 3 (partition layout visualizer with cost model)

## 2026-04-06

### [feature] node-flow-animator skill + test prototypes
- New `node-flow-animator` Claude skill — generic DOM-based process-flow animation build tool (node row, packet dots, phase strip, log panel, outcome grid); covers network security, system design, CI/CD, business process, data pipeline domains
- `prototypes/node-flow-test.html` — system design request flow (3 scenarios: cache miss/hit, timeout)
- `prototypes/spark-flow-test.html` — Apache Spark job flow (3 scenarios: batch WordCount, Kafka streaming, executor OOM)

## 2026-04-03

### [feature] Primer — reorganized into industry/ + technology/ subfolders; added Real-Time Systems technology primer (9 tabs)
- 17 existing industry primers moved to `primer/industry/`; all paths updated
- New `primer/technology/` category with `shared.css` stub and Technology Primer section on index page
- `primer/technology/real-time-systems/index.html` — 9 tabs: RTOS kernels, scheduling theory, embedded hardware, safety standards, major players (VxWorks, QNX, FreeRTOS, Zephyr), workflows, trends (RISC-V, TSN, mixed-criticality), monetization, and evolution timeline

### [feature] Deep Dives series — Wild Rift entry 01
- New series `deep-dives/` for cross-domain technology internals deep dives
- `deep-dives/index.html` — hub with animated network-graph canvas, coming-soon cards for ServiceNow, OpenSearch, SAP
- `deep-dives/01-wild-rift.html` — 6-tab deep dive: game engine internals, matchmaking (Glicko-2, MMR vs rank, interactive queue slider), tech stack, F2P business model, key numbers
- Root `index.html` updated: nav link + section block added

---

## 2026-04-02

### [feature] Conversation to Design — 10-activity requirements engineering series
- New `conversation-to-design/` collection: 10 self-contained HTML activities teaching actors/FRs/NFRs/open questions/design-doc/architecture from realistic team conversations (Slack, email, Jira, Discord)
- Root `index.html` updated with sidebar nav link and section block

### [feature] ByteByteGo-style course platform prototype
- `prototypes/course-platform.html` — full course lesson page prototype with sidebar nav, FREE/locked chapter badges, progress bar, Mermaid architecture diagrams, multi-tab code block with copy, Q&A interview simulation, trade-off table, callout boxes, and bottom chapter nav

### Dev Foundations Activities
- `[ux]` All 10 activities — simulator dropdown replaced with two always-visible side-by-side panels, each with its own Simulate button
- `[ux]` All 10 activities — Validate Architecture and Export PDF buttons normalized to identical placement (toolbox column) and label text across all activities

---

## 2026-04-01

### Dev Foundations Activities
- `[feature]` Activities 02–10 live — full collection of 10 system design sequencing activities complete (Git, REST APIs, Databases, Testing, Architecture, Security, CI/CD, Microservices, Resiliency)
- `[feature]` `dev-foundations-activities/index.html` — homepage with 10-card grid, "How It Works" section, and answer key banner
- `[feature]` `answer-key.html` — all 10 modules updated to Live with correct sequences and distractor chips
- `[feature]` Created `dev-foundations-activities/` collection — Activity 01 (Container Runtime Architecture) live with GitHub dark theme, 7 correct layers + 4 VM distractors, count-mismatch validation
- `[feature]` `index.html` — Added "Dev Foundations" sidebar nav entry and 10-activity section

---

## 2026-03-31

### Cryptography Labs
- `[ux]` Lab 10 — Demo 4 renamed to "📝 Assessment — Protocol Security True/False"
- `[feature]` Lab 10 — Assessment now requires all 20 questions answered (was ≥15 correct)

### Cryptography Labs
- `[ux]` Lab 10 — Removed all "Capstone" wording from navbar, scenario, Demo 4, reflection, and print summary
- `[feature]` Lab 10 — Demo 3 ZK proof now requires all 8 rounds to complete objective (was 5)

## 2026-03-30

### Primer
- `[feature]` Added Data Architecture & Flows + Failure Modes & Incidents tabs to all 9 remaining primers (maritime, oil, telecom, esports, sports, restaurant, video-game-retail, video-platform, fishing) via direct Python injection — no subagents
- `[feature]` Created `changelog/token-usage.md` — session-by-session token consumption tracking with cost estimates and usage guidance

## 2026-03-27

### [ux] deep-dives/ebay-ads — drop "CIA-style" labels on pipeline sims (neutral copy)

### [feature] deep-dives — eBay Spark primary-source supplement + home hub refresh
- New `deep-dives/ebay-ads/spark-ebay-supplement.html` — digest of two eBay Innovation Spark articles (2014 adoption vs 2021 SQL engine), comparison table, discussion prompts; linked from `ebay-ads/index.html`, Ch 3 tech stack, and `deep-dives/index.html` supplements grid
- `deep-dives/index.html` — hero copy + Primary-source supplements section; `shared.css` — `.supplement-prompt-list` styles

### [ux] deep-dives/ebay-ads — `glossary.html` reader guide + jargon tables; hub onboarding box; chapter tips linking to glossary

### [bug] deep-dives/ebay-ads Ch 3 — fixed architecture SVG; now matches eBay Spark SQL / Thrift gateway article (was misleading telemetry fan-in)

### [ux] deep-dives/ebay-ads — more node-flow animations + SVG architecture diagrams (Ch 1–3, 5); `ads-pipeline-sim.js` scenario packs for overview, RTB, observability, incident paths

### [feature] deep-dives/ebay-ads Ch 3 — anomaly detection implementation + control center requirements + stack map
- `ch/03-tech-stack.html` — expanded Sherlock section (pipeline, streaming vs batch, requirements, ads quirks); Control Center requirements (product/UX, integration, safety); six-row stack table; `hub/index.html` Ch 3 blurb; `ch/05-operations.html` cross-link to `#control-center-stack`

### [refactor] lessons-learned/prompting.md — added multi-workstream git prompting pattern (stash paths, PR scope, avoid primer vs fix inversion)

### [refactor] `.gitignore` — ignore `.DS_Store`; removed 4 tracked macOS metadata files from the index (root, cryptography-labs, passport-shop, retro-game)

### [bug] simulators/wireshark-simulator — fixed broken page: embedded sample HTML contained `</script>`, which terminated the main script; escaped tag and used template literal for multi-line body

### [refactor] lessons-learned/bug-fixes — documented inline-HTML `</script>` string pitfall (related Wireshark simulator root cause)

### [feature] primer/healthcare — added Tab 10 (Data Architecture & Flows) and Tab 11 (Failure Modes & Incidents); progress bar expanded to 11 dots

### [feature] primer/insurance — added Tab 10 (Data Architecture & Flows) and Tab 11 (Failure Modes & Incidents); progress bar expanded to 11 dots

### [feature] primer/logistics — added Tab 10 (Data Architecture & Flows) and Tab 11 (Failure Modes & Incidents); progress bar expanded to 11 dots

### [feature] primer/manufacturing — added Tab 10 (Data Architecture & Flows) and Tab 11 (Failure Modes & Incidents); progress bar expanded to 11 dots

### [feature] primer/ai-infrastructure — added Tab 10 (Data Architecture & Flows) and Tab 11 (Failure Modes & Incidents); shared.js updated to compute "of N" dynamically from progress-dot count

### [feature] primer/edtech — added Tab 10 (Data Architecture & Flows) and Tab 11 (Failure Modes & Incidents); progress bar and showTab override updated to 11 tabs

### [feature] primer/ecommerce — added Tab 10 (Data Architecture & Flows) and Tab 11 (Failure Modes & Incidents); progress bar and showTab override updated to 11 tabs

### [feature] primer/fintech — added Tab 10 (Data Architecture & Flows) and Tab 11 (Failure Modes & Incidents); progress bar and showTab updated to 11 tabs

## 2026-03-26

### [ux] primer/video-platform, ecommerce, edtech, ai-infrastructure, fintech — rewrote tab-evolution: Foundational Works moved to top, card-grid timelines replaced with new alternating tl-item timeline structure

### [ux] primer/sports, restaurant, fishing, telecom — rewrote tab-evolution: Foundational Works moved to top, card-grid timelines replaced with new alternating tl-item timeline structure

### [ux] primer/oil, healthcare, esports, video-game-retail — rewrote tab-evolution: Foundational Works moved to top, card-grid timelines replaced with new alternating tl-item timeline structure

### [ux] primer/insurance, manufacturing, maritime, logistics — rewrote tab-evolution: Foundational Works moved to top, card-grid timelines replaced with alternating tl-item timeline structure; manufacturing card-grid foundations converted to metrics-table

### [refactor] primer/fintech — migrated from data-tab + activateTab system to canonical showTab system; replaced ~450-line inline style block with shared.css; replaced inline script with shared.js; all 9 tab sections, glossary, player cards, metrics, workflows, and trends converted to canonical classes

### [refactor] primer/ai-infrastructure — migrated from data-tab system to canonical showTab system; shared CSS/JS; all 9 tab sections converted to tab-section divs with canonical IDs

### [refactor] primer/edtech — migrated from old data-tab system to canonical showTab system; shared CSS/JS; all components converted to canonical classes

### [refactor] primer/ecommerce — migrated from old data-tab system to canonical showTab system; shared CSS/JS; 9 canonical tabs

### [ux] primer/index.html — remove all Live/New status badges from hub cards and sidebar
### [refactor] primer — extract shared.css and shared.js; eliminate ~1,400 lines of duplication across 13 primers

### [bug] primer/fintech — Market Dynamics and Evolution tabs both broken; three fixes applied

### [feature] primer/telecom — Evolution & Foundations tab (Tab 9) added; 8-era timeline + 6 foundational works; JS PASS

### [feature] primer/index.html — manufacturing card + nav link added; all 17 primers updated to 9 / 9 sections

### [feature] CLAUDE.md — primer-building instructions updated to 9-tab structure with Evolution & Foundations spec

### [feature] primer — Evolution & Foundations tab added to logistics, video-platform, oil, fishing
- Added Tab 9 (`id="tab-evolution"`) with 8 timeline cards + foundational works table to all four files; all JS syntax checks pass

### [feature] primer — Evolution & Foundations tab added to healthcare, esports, video-game-retail, insurance
- Added Tab 9 (`id="tab-evolution"`) with 8 timeline cards + foundational works table to all four files; all JS syntax checks pass

### [feature] Manufacturing — Corrugated Packaging industry primer
- Created `primer/manufacturing/index.html` — 9-tab primer covering containerboard mills, box plants, e-commerce packaging, OCC recycling; IP, Smurfit WestRock, PCA; 20 glossary terms, 3 workflows, 9 timeline milestones, 8 foundational standards

### [feature] primer — Evolution & Foundations tab added to restaurant, sports, maritime
- 8-card historical timeline + foundational works table in each; all JS syntax checks pass

### [feature] primer — Evolution & Foundations tab added to fintech, ecommerce, edtech, ai-infrastructure
- 8-card historical timeline + foundational works table in each; all JS syntax checks pass

### [feature] CLAUDE.md — Industry Primer build instructions added
- Added "Building a New Industry Primer" section covering: canonical template (insurance), 8-tab structure, required content per tab, JS rules (no apostrophes, showTab/toggleGloss patterns), header block HTML, post-creation checklist, and changelog routing
- Added `primer/` → `changelog/primer.md` to the changelog routing table

### [feature] primer/index.html — 6 new industry cards + nav links (maritime, telecom, logistics, video-platform, oil, fishing)
- Added 6 industry cards with `data-search` attributes and sidebar nav links; updated all card section counts to 8 / 8

### [feature] Telecommunications industry primer
- Created `primer/telecom/index.html` — 8-tab primer featuring T-Mobile, AT&T, Verizon; 20 glossary terms (ARPU, churn, 5G NR, spectrum, MVNO, FWA, eSIM, Open RAN), 3 workflows (subscriber onboarding, 5G site build, enterprise private 5G sale)

### [feature] Logistics & Supply Chain industry primer
- Created `primer/logistics/index.html` — 8-tab primer featuring Maersk integrated logistics, DHL, UPS, FedEx, Amazon; 20 glossary terms (3PL, TMS, WMS, drayage, OTIF, cross-docking, control tower), 3 workflows (inbound warehouse receipt, e-commerce fulfillment, freight broker load execution)

### [feature] Video Platforms & Streaming industry primer
- Created `primer/video-platform/index.html` — 8-tab primer featuring YouTube, Netflix, TikTok; 20 glossary terms (CPM, RPM, watch time, CTR, algorithm, SVOD/AVOD/FAST, Content ID, CTV, Super Chat), 3 workflows (YouTube upload lifecycle, streaming content licensing, YouTube ad campaign setup)

### [feature] Oil & Gas industry primer
- Created `primer/oil/index.html` — 8-tab primer featuring ExxonMobil, Chevron, Saudi Aramco, SLB; 20 glossary terms (Brent/WTI, upstream/midstream/downstream, proved reserves, lifting cost, fracking, OPEC+, crack spread, CII), 3 workflows (shale well drilling, crude oil trading, refinery crude procurement)

### [feature] Commercial Fishing & Aquaculture industry primer
- Created `primer/fishing/index.html` — 8-tab primer featuring Mowi, Trident Seafoods, Alaska pollock; 18 glossary terms (IUU, MSC/ASC, TAC, ITQ, bycatch, FIFO ratio, FCR, sea lice, traceability), 3 workflows (Alaska pollock season, salmon farm grow-out, seafood restaurant supply chain)

### [feature] Market Dynamics tab added to ecommerce, edtech, and ai-infrastructure primers
- Added 8th tab button + Market Dynamics section to `primer/ecommerce/index.html`, `primer/edtech/index.html`, and `primer/ai-infrastructure/index.html`; 5 pain-point cards + 6 monetization models each; JS syntax checks pass

### [feature] Market Dynamics tab content added to esports, video-game-retail, and maritime primers
- Added `tab-dynamics` section HTML to `primer/esports/index.html`, `primer/video-game-retail/index.html`, and `primer/maritime/index.html` — 5 pain-point cards + monetization table each; JS syntax checks pass

### [feature] Market Dynamics tab content added to insurance, restaurant, sports primers
- Added `#tab-dynamics` section to `primer/insurance/index.html`, `primer/restaurant/index.html`, and `primer/sports/index.html` — 5 industry-specific pain-point cards + Monetization Models table in each; JS syntax checks passed

### [feature] Market Dynamics section added to healthcare and fintech primers
- Added Market Dynamics tab content to `primer/healthcare/index.html` and `primer/fintech/index.html` — 5 industry-specific cards + Monetization Models table in each

### [feature] Maritime & Shipping industry primer
- Created `primer/maritime/index.html` — 7-tab primer featuring Maersk, MSC, CMA CGM; 20 glossary terms (TEU, B/L, SCFI, demurrage, CII, Incoterms), 3 workflows (container booking to vessel load, port call ops, freight rate negotiation cycle)

## 2026-03-25 (primer batch 2)

### [feature] Insurance industry primer
- Created `primer/insurance/index.html` — 7-tab primer featuring Allstate, State Farm, Geico, Progressive; 18 glossary terms, 3 workflows (auto quote-to-bind, claims FNOL-to-settlement, actuarial rate filing)

### [feature] Restaurant & Food Service industry primer
- Created `primer/restaurant/index.html` — 7-tab primer featuring ramen shop + poke shop; 16 glossary terms (FOH/BOH, prime cost, RevPASH, menu engineering, ghost kitchen), 3 workflows

### [feature] Sports & Athletics industry primer
- Created `primer/sports/index.html` — 7-tab primer featuring NBA; 15 glossary terms (salary cap, Bird Rights, EPM/RAPTOR, Second Spectrum), 3 workflows (draft scouting, in-game coaching, cap construction)

### [feature] primer/index.html — 3 new industry cards + nav links (insurance, restaurant, sports)
- Added insurance, restaurant, sports cards with searchable `data-search` attributes and sidebar nav links with "New" badges

## 2026-03-25 (primer batch)

### [feature] Healthcare & MedTech industry primer
- Created `primer/healthcare/index.html` — 7-tab primer featuring Stryker/Mako, FDA pathways, GPO/VAC procurement, MedTech value chain, 25 glossary terms, 3 workflows

### [feature] eSports & Competitive Gaming industry primer
- Created `primer/esports/index.html` — 7-tab primer featuring Wild Rift / WCS SEA, tournament production, org sponsorship lifecycle, 18 glossary terms, 3 workflows

### [feature] Video Game Retail industry primer
- Created `primer/video-game-retail/index.html` — 7-tab primer featuring GameStop, trade-in economics, digital storefront pipeline, 18 glossary terms, 3 workflows

### [feature] primer/index.html — 3 new industry cards + nav links
- Added Healthcare, eSports, and Video Game Retail cards to hub grid; added sidebar nav links with New badges

## 2026-03-25

### Lessons Learned
- `[feature]` 10 new entries from project history review — hardcoded counts, script-before-DOM, canvas z-index, threshold/label mismatch, series template pattern, folder consolidation, kebab-case naming, file:// vs HTTP server, archive before replace, commit message discipline

### Root / Global
- `[feature]` `index.html` — Lessons Learned section added with sidebar nav, collection card, and 5 topic shortcuts
- `[feature]` `lessons-learned/workflow.md` — new topic: Claude Code Workflow (branch/PR cadence, plan mode, context management, CLAUDE.md)
- `[feature]` CLAUDE.md — workflow.md added to lessons-learned post-write checklist
- `[feature]` CLAUDE.md — post-write checklist now prompts lessons-learned update alongside changelog
- `[feature]` lessons-learned/prompting.md — new entry on analogy-based prompting pattern ("do X the same way you do Y")
- `[bug]` Added `.nojekyll` at repo root — fixes `fetch()` failing for `.md` files on GitHub Pages (Jekyll was intercepting them)
- `[feature]` Created `changelog/index.html` — visual markdown viewer for all 21 changelog files; tag badges colored inline (feature/bug/ux/refactor); sidebar grouped by category

### Lessons Learned (new section)
- `[feature]` Created `lessons-learned/` — markdown knowledge base with single-page viewer (marked.js CDN); 5 category files: feature-dev, bug-fixes, ux, refactor, prompting

### Root / Global
- `[feature]` CLAUDE.md — added Prompting Guidance: Claude now auto-suggests clearer phrasing when a prompt is ambiguous
- `[feature]` CLAUDE.md — added JS State Pattern Checklist (6 checks for saveState/loadState correctness, init order, default-active seeding, badge count)

### Cryptography Labs
- `[ux]` Lab 08 — Demo 1 IPsec: 2-button bar replaced with 2×2 combo grid (Transport+ESP, Transport+AH, Tunnel+ESP, Tunnel+AH); cards mark themselves visited with green on click
- `[bug]` Lab 08 — All objectives reset on refresh; `buildPacket()` was calling `saveState()` before `loadState()` ran, overwriting saved state
- `[bug]` Lab 02 — Objectives overlay no longer resets on refresh; `checkReflectionLock()` was missing after `loadState()` in `DOMContentLoaded`
- `[bug]` Lab 08 — VPN scenarios objective now requires all 4 scenarios (DPI, Quantum, IoT, Federal); was completing on first selection
- `[bug]` Lab 09 — "Explored all 4 KDFs" objective now triggers correctly; PBKDF2 default tab was never registered in `kdfTabsSeen` on load
- `[ux]` Labs 01–04 — Objectives overlay moved to bottom-right matching Lab 05; chevron above panel, opens downward
- `[feature]` Lab 02 — "Click both cipher types (Stream & Block)" added as first objective; badge updated to 0/5
- `[feature]` Lab 03 — All 4 AES cipher modes now required as objective (was 2); label updated to list ECB, CBC, CTR, GCM
- `[ux]` Labs 02–04 — Objectives overlay reordered to match top-to-bottom HTML content sequence in each lab (quiz moved to last in all three)
- `[feature]` Lab 01 — CIA Triad pillars added as objective #1; all 3 (C, I, A) must be clicked; badge now shows 0/6
- `[feature]` Lab 01 — CIA Triad Threat Simulator added as lab objective; reflection unlocks only after simulator is run
- `[ux]` Lab 01 — Objectives overlay reordered to match top-to-bottom content sequence (simulator → key exchange → screenshot → password task → quiz)
- `[bug]` Labs 01–02 — "Enter your full name" input now styled correctly (was missing `.lab-input` CSS, rendering as unstyled browser default)
- `[bug]` Lab 01 — Tour auto-popup fixed: bumped localStorage key to `v2` to clear stale flag from prior sessions
- `[ux]` All labs — "Why and Purpose" renamed to "Why This Matters" across all 10 files (41 occurrences)
- `[ux]` Lab 01 — Collapsible "How to open Terminal" panels added to macOS/Windows/Linux tabs in key pair section
- `[ux]` Labs 01–02 — Quiz and reflection formatting aligned with Lab 03: QUIZ_OPTIONS with per-option feedback, blue required-reflection box, optional observations separator, guided questions added to Lab 01
- `[ux]` All labs — Renamed "Why and Purpose" label to "Why This Matters" across all 10 files
- `[ux]` Labs 03–06 — Added "Why and Purpose" info boxes to all demo sections (16 boxes total across 4 files)
- `[ux]` Lab 09 — KDF/Mistakes/Lifecycle thresholds raised to require 100% completion; language badges on 8 mistake cards; hardware preset notes updated
- `[ux]` Lab 10 — PQC requires all 4 algorithms; ZK demo blue→green; checklist replaced with 20-question True/False quiz with instant feedback
- `[ux]` Lab 08 IPsec/TLS — Added "Why and Purpose" boxes to all 4 demos, Demo 1 now requires all 4 mode/protocol combos, vpnDone objective added to tracker
- `[ux]` Labs 01–02 — Formatting aligned with Lab 03 reference: tour modal system, forward nav removed, stray comments cleaned, meta tags added; Lab 01 auto-popup tour on first visit with help-reminder toast
- `[ux]` Lab 07 PKI — Added "Why and Purpose" boxes to all 4 demos, fixed cert field objective label, Demo 4 now requires all 4 attack cards to complete objective

### Primer
- `[feature]` primer/edtech/ — Higher Education & EdTech industry primer with 7-tab navigation
- `[feature]` Created `primer/ai-infrastructure/index.html` — AI Infrastructure & Research Ops industry primer with 7-tab SPA (~35-term searchable glossary, 8 player categories, 6 metric categories, 7-layer tech stack, 3 workflows, 6 trend cards)
- `[feature]` Created `primer/fintech/index.html` — Financial Services & FinTech industry primer with 7-tab SPA (Overview, Terminology, Players, Metrics, Tech Stack, Workflows, Trends)
- `[feature]` Created `primer/ecommerce/index.html` — E-Commerce & Digital Marketplaces industry primer with 7-tab SPA, searchable glossary (~30 terms), 27 player cards, conversion funnel visualization, 3 workflow flows, and 6 trend cards

## 2026-03-24

### Primer
- `[feature]` Created `primer/` section — industry-by-industry foundational knowledge base with landing page, search, and card grid
- `[feature]` Added Primer nav entry and section card to root `index.html`
- `[feature]` Scheduled weekly Monday 9am task to prompt for next industry to build

### Cryptography Labs
- `[feature]` All 10 labs — mini quiz system upgraded with per-option feedback, exploration mode after correct answer, and persistent correct button highlight
- `[bug]` Lab 06 Demo 2 — objective label still said "≥6" despite threshold already being all 12; label and print summary updated to match
- `[feature]` Lab 07 Demo 1 — all 11 certificate fields must be clicked to complete the objective (was any 5 of 11)

### Root / Global
- `[feature]` Added author/copyright metadata to all 353 HTML files for proper attribution if shared/deployed separately
- `[feature]` Added minimal auto-updating copyright footer to all 328 content files (non-homepages)
- `[feature]` Copyright footer added to all lab homepages (auto-updating year, LinkedIn link)
- `[bug]` Fixed copyright year script placement — script was executing before DOM element existed

### Cryptography Labs
- `[feature]` Lab 06 Demo 1 — NIST levels objective now requires all 5 levels (1–5) clicked; Demo 2 requires all 12 algorithms clicked (was 6); Demo 4 has reset button for agility timeline
- `[feature]` Lab 07 Demo 1 — Changed text from "Click any" to "Click each" field; Demo 3 — enhanced with comprehensive CRL vs OCSP comparison, both methods must be checked to complete objective
- `[feature]` Lab 05 Demo 3 — attacker hardware selector (Laptop/RTX 4090/H100 Cluster/Nation-State) with dynamic crack-time comparison; crack times update live as user types password or switches hardware
- `[feature]` Added interactive "How Labs Work" tour guide — 6-step modal with auto-popup on Lab 01 first visit, Help icon in navbar (all labs)
- `[bug]` Fixed tour Step 2 text — removed hardcoded "4 objectives" (labs have 4-10 objectives depending on complexity)
- `[ux]` Added prominent "Export Complete" banner after PDF export — shows green success message with "✕ Exit Lab" button (auto-hides after 8 sec)
- `[bug]` Fixed broken "Previous Lab" navigation links — were pointing to non-existent `../week*/` paths, now use correct relative filenames
- `[feature]` Added navigation footer to all 10 labs with link to previous lab (Lab 01 has no previous link)

### Cryptography Labs
- `[ux]` Exit Lab button added to all 10 labs (confirms → closes tab, fallback to Lab Home)
- `[ux]` Separated Learning Reflection (★ Required, blue border) from Lab Observations (Optional, below divider)
- `[bug]` Quiz correct answer was always option B — now randomized on every page load
- `[feature]` Modules 07 & 10 upgraded to match Module 06 format: reflection-lock, guided questions, Lab Observations field
- `[ux]` Removed all forward "Next →" navigation links — users can only navigate to prior labs
- `[feature]` Lab 04 Diffie-Hellman Key Exchange Step 4 — Shows disconnect after shared secret is established (no effect); distinct from steps 1-2 vulnerability window
- `[feature]` Lab 04 Message Signing yes/no selection — User can choose to verify correctly OR tamper; both unlock submission (was single auto-tamper button)

### Case Studies
- `[bug]` Hero title/subtitle unreadable — ECG canvas animation overlapped text
- `[feature]` Created full section: hub + 10 case studies (Netflix, Twitter, Amazon, Discord, GitHub, Uber, Slack, Cloudflare, Instagram, Google Spanner)

### Coding Agents
- `[feature]` Added thorough explanations to labs 01–08 (Concept Overview, How It Works, Real World Examples, Common Pitfalls, Key Takeaways)
- `[feature]` Created Lab 09 — "Do I Still Need to Code?" (skill shift chart, scenario quiz, spot-the-bug challenge)
- `[bug]` Lab 09 canvas blank — JS syntax error from apostrophes in single-quoted strings; fixed with backtick template literals

### Trainer Series
- `[feature]` Created full section: hub + 10 interview prep trainers (URL Shortener, Chat System, News Feed, Rate Limiter, Notification System, Key-Value Store, Search Autocomplete, Video Streaming, Distributed Cache, Ride-Sharing)

---

## 2026-03-23

### Root / Global
- `[feature]` Added Case Studies & Trainer Series sections to main index.html sidebar nav and content grid
- `[feature]` Created CLAUDE.md — agent instructions for JS syntax checking, debugging order, post-write checklist

---

## 2026-03-20

### Simulators
- `[feature]` Created Wireshark Network Analysis Simulator — 1750-line faithful Wireshark UI with 3-pane layout, step-by-step guided analysis, protocol color coding, display filter bar

### Cryptography Labs (new section)
- `[feature]` Created 10-lab Cryptography Labs series: CIA Triad & Authentication, Stream/Block Ciphers, Symmetric Encryption & MAC, Asymmetric Encryption, Hash Algorithms, Cryptography Standards, PKI, IPsec/TLS, Secure Implementation, Emerging Crypto
- `[refactor]` Moved `security/cy615/` and misc security prototypes under `prototypes/security/`
- `[ux]` Revised `security/index.html` and updated `security/cryptography.html`, `security/secure-header.html`

---

## 2026-03-16

### Security / CY615
- `[feature]` Created CY615 course lab suite: hub index, shared CSS/JS, Week 1 lab, Week 2 lab

### CityU Tools
- `[bug]` Fixed pop-up blocker in multi-tab launcher

---

## 2026-03-12

### Prototypes
- `[feature]` Added 5-version slides-to-web prototype series for CS628 HOS01

---

## 2026-03-11

### Crypto Vulnerability Labs (new section)
- `[feature]` Created 10-lab Python Crypto Vulnerability Labs: Hardcoded Secrets, Weak PRNG, Broken Password Hashing, ECB Mode, Unauthenticated Encryption, Weak Key Derivation, Timing Attack, Insecure TLS, Predictable IV, Broken Cipher

---

## 2026-03-10

### Encryption Labs (new section)
- `[feature]` Created 10-lab Encryption Labs series: What is Encryption, Secret Keys, Symmetric vs Asymmetric, Block Ciphers/ECB, IV/Nonce Reuse, Hashing & Integrity, Password Storage, Authenticated Encryption (GCM), TLS/Certificates, Spot the Mistake

---

## 2026-03-07

### System Design Learn
- `[feature]` Added Module 11 — Rate Limiting (token bucket, leaky bucket, fixed/sliding window algorithms)
- `[ux]` Updated index and main homepage navigation

---

## 2026-03-06

### System Design Learn (new section)
- `[feature]` Created 10-module interactive metrics series: RPS & Traffic, Storage Estimation, Bandwidth, Availability Nines, Caching, Read Replicas, Queues, CDN, Sharding, Latency Budget

### System Design Metrics (new section)
- `[feature]` Created 10 printable assessment worksheets covering same metrics as Learn modules

### System Design Activities (new section)
- `[feature]` Created 10 scenario-based design activities: URL Shortener, Distributed Cache, File Storage, OAuth2, Payment Processing, Push Notifications, Rate Limiting/API Gateway, Search Autocomplete, News Feed, Video Streaming

---

## 2026-03-05

### Digital Twin
- `[feature]` Completed 10-module Digital Twin lab series with modules 08–10: Scenarios, Quiz, Design
- `[feature]` Created modules 01–07: Intro, Factory, Building, Maintenance, Smart City, Health, Sync

---

## 2026-03-04

### Database Labs
- `[ux]` Expanded and refined SQL Injection lab (HOS07) — restructured with improved scenarios and examples
- `[feature]` Created initial SQL Injection lab `database-lab-cs445-hos07-sql-injection.html`

---

## 2026-03-02

### CityU Tools (new section)
- `[feature]` Created multi-tab launcher and link generator utilities

---

## 2026-02-25

### Prototypes
- `[feature]` Added containerization prototype series (v1–v6)
- `[feature]` Added system-design prototypes: architect-sandbox, AI agent, Docker, scalability, VerityStream

### System Design Labs
- `[refactor]` Moved system-design game/course to prototypes/; added 10 new case study scenarios

---

## 2026-02-19

### Wild Rift
- `[feature]` Added pings tool with 6 audio files (attack, danger, group, missing, omw, retreat)
- `[ux]` Bug fixes to baron smite timing logic

---

## 2026-02-13

### Digital Twin
- `[feature]` Added React-based Digital Twins explainer pages (3 versions, up to 1648 lines)

### System Design Labs
- `[feature]` Added `system-design-course.html` — large React-based interactive course (2162 lines)

---

## 2026-02-10

### Database Labs
- `[feature]` Archived previous lab versions (v1–v3 customers/employees) under `archives/database/`
- `[ux]` Added descriptions to HOS04 and PE04 labs; refactored both files
- `[refactor]` Renamed answer key file (removed " copy" from filename)
- `[feature]` Created initial HOS04 and PE04 database labs with answer keys

---

## 2026-02-04

### Wild Rift
- `[feature]` Created Baron Smite timing trainer — dark LoL-styled UI, smite sound effect, score tracking
- `[refactor]` Renamed `baron_smite.html` to `baron-smite.html`
- `[ux]` Multiple layout and interaction improvements to Baron Smite trainer

---

## 2026-01-12

### History Timelines (new section)
- `[feature]` Created 4 retro game concept pages: FF7 Dialogue Box, History Check, RE Ink Ribbon, Rotating Save Crystal

---

## 2026-01-06

### System Design Games
- `[feature]` Created System Design Architect drag-and-drop game (toolbox + canvas + architecture validation)
- Added to main `index.html` homepage

---

## 2025-12-18

### Security
- `[refactor]` Consolidated 18 standalone security HTML files into `security/` folder

---

## 2025-12-16

### Security
- `[feature]` Added 5 SDLC secure coding exercises: Cryptography, Data Integrity, Invisible Request, Poisoned Script, Secure Headers

---

## 2025-12-14

### Security
- `[feature]` Created "The Shattered Database" — PyScript interactive SQL injection exercise

---

## 2025-12-13

### Security
- `[feature]` Added 4 SDLC security activities: Brute Force Balance, BoF3 Dragon Gene Combinator, Architect Gate (3 versions), Missing Gate, Hidden Script, Salted Vault, Malicious Link

---

## 2025-11-25

### Security
- `[ux]` Minor edits to cost-of-insecurity.html content

---

## 2025-11-20

### Root / Global
- `[feature]` Initial playground: created `index.html` homepage and `cost-of-insecurity.html` interactive security awareness lab (CIA triad sorter, cost calculators, dark/light mode)
