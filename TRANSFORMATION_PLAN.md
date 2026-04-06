# HandwerkAI → Complete CRM Transformation Plan

**Status:** Phase 1 Complete (Requirements & Architecture)  
**Timeline:** 2-3 months (8-9 weeks)  
**Last Updated:** April 2, 2026  
**Owner:** Orchestrator Agent

---

## Executive Summary

HandwerkAI is transforming from a digital invoice app (Leistungsschein) into a **complete CRM platform for German-speaking landscaping/gardening craftspeople**. The system will feature:

- ✅ Full customer management (contacts, communication timeline, project history)
- ✅ Project lifecycle (quote → invoice)
- ✅ **AI time tracking** (voice/text input → structured work entries)
- ✅ **AI image generation** (garden designs, before/after, portfolio)
- ✅ Web dashboard (analytics, customer management)
- ✅ Offline-first sync (SQLite → Cloud)

**MVP Goal (Week 6):** Core CRM, time tracking, basic invoicing  
**Full Release (Week 9):** Image generation, web dashboard, analytics

---

## Phase 1: Requirements & Architecture (COMPLETE)

### Data Model Overview

**New Entity Relationships:**

```
Kunde (Customer)
  ├── 1:N → Kontaktperson (Contact Persons)
  ├── 1:N → Projekt (Projects)
  ├── 1:N → Aktivitaet (Communication Log)
  ├── 1:N → Medium (Images/Files)
  └── 1:N → Rechnung (Invoices)

Projekt (Project)
  ├── 1:N → Angebot (Quotes)
  ├── 1:N → Leistungsschein (Invoices)
  ├── 1:N → ZeitEintrag (Time Entries)
  └── 1:N → Medium (Project Photos)

Rechnung (Invoice)
  └── N:1 → Kunde
```

**New Enums:**
- `ProjektStatus` {geplant, laufend, abgeschlossen, archiviert}
- `AngebotStatus` {entwurf, gesendet, angenommen, abgelehnt, verfallen}
- `ScheinStatus` {offen, versendet, bezahlt, storniert}
- `RechnungStatus` {entwurf, gesendet, faellig, bezahlt, rueckgaengig}
- `AktivitaetTyp` {anruf, email, notiz, treffen, besichtigung}
- `MediumTyp` {foto, design, rechnung, angebot, schein, sonstiges}

**Key New Classes:**
- `Kontaktperson` — Multiple contacts per customer (title, role, phone, email)
- `Projekt` — Project with status, budget, timeline, location
- `Angebot` — Quote with items and pricing
- `ZeitEintrag` — Time entry (with AI flag for voice-parsed entries)
- `Rechnung` — Invoice with payment tracking
- `Aktivitaet` — Communication log (calls, emails, notes, meetings)
- `Medium` — Image/document storage with metadata

---

## Phase 2: Development Tasks (11 Granular Tasks)

### Task Breakdown & Sequencing

| Task | Title | Duration | Dependencies | Story Points |
|------|-------|----------|--------------|--------------|
| T1 | SQLite Database & Migration | 2 days | None | 5 |
| T2 | Domain Models (Dart Classes) | 1.5 days | T1 | 5 |
| T3 | Repository Layer | 2 days | T2 | 8 |
| T4 | AppState Migration | 1.5 days | T3 | 5 |
| T5 | AI Time Tracking Service | 2 days | T3, T4 | 8 |
| T6 | AI Image Generation Service | 2 days | T3, T4 | 8 |
| T7 | SharedPreferences → SQLite Migration | 1 day | T1, T2, T3 | 3 |
| T8 | Offline-First Sync Infrastructure | 2 days | T3, T4 | 8 |
| T9 | Web Dashboard Skeleton | 2 days | T4 | 8 |
| T10 | UI Screen Refactoring | 2 days | T4, T5, T6 | 8 |
| T11 | Database Versioning & Migration Executor | 1 day | T1 | 3 |

**Total Effort:** ~18.5 days (2.6 weeks of focused development)

---

## User Stories & Acceptance Criteria

### Epic 1: Complete CRM (11 stories)

**Story 1.1: Customer Import & Storage** (5 pts, High Priority)
- Import device contacts; add new customers
- Detect duplicates; prevent data loss
- Sub-200ms search by name/phone

**Story 1.2: Communication Timeline** (5 pts, High Priority)
- Chronological log of all interactions (calls, messages, projects)
- Auto-add timeline entries when projects created
- Real-time sync from cloud (< 10s latency)

**Story 1.3: Customer Segmentation & Tags** (3 pts, Medium Priority)
- Predefined + custom tags (VIP, Recurring, Seasonal, Residential, Commercial)
- Filter customers by tag
- Include tags in reports

**Story 1.4: Customer Notes & History** (4 pts, Medium Priority)
- Freeform notes with edit history
- Track who edited when
- Show last update timestamp + user

**Story 1.5: Customer Status & Lifecycle** (3 pts, Medium Priority)
- Status: Prospect → Active → Inactive → Lost
- Auto-promote to Active on project creation
- Show conversion metrics in reports

---

### Epic 2: Project Lifecycle (5 stories)

**Story 2.1: Create Project from Customer** (4 pts, High Priority)
- Create with scope, location, estimated budget
- Link to customer; default status to "Draft"
- Validate required fields

**Story 2.2: Quote Generation & Management** (6 pts, High Priority)
- Add line items (description, qty, unit price)
- Auto-calculate totals + tax
- Lock quote on approval

**Story 2.3: Scheduling & Calendar** (5 pts, High Priority)
- Calendar picker for start/end date
- Sync to iOS/Android calendar
- Conflict detection
- Push notifications 24h before

**Story 2.4: Project Photos & Attachments** (4 pts, Medium Priority)
- Camera/photo library/file picker
- Gallery display
- Sync to cloud (size warnings)

**Story 2.5: Project Status Tracking** (3 pts, High Priority)
- Status: Quote → Approved → In Progress → On Hold → Completed → Invoiced
- Color-coded badges
- Filter by status

---

### Epic 3: AI Time Tracking (3 stories)

**Story 3.1: Voice Time Entry** (6 pts, High Priority)
- 60-second voice recording
- Gemini API parsing (duration, project, category, notes)
- AI confidence scoring + user confirmation

**Story 3.2: Manual Time Entry** (4 pts, High Priority)
- Form: date, duration, project, category, notes
- Validation (no > 24h/day without warning)
- Subtotal rollup per project

**Story 3.3: Time Entry Review & Corrections** (3 pts, Medium Priority)
- View all entries (filter by date/project)
- Edit with change tracking
- Flag suspicious entries (> 12h/day warning)
- Lock for invoicing workflow

---

### Epic 4: Image Generation (2 stories)

**Story 4.1: AI Garden Design Visualization** (Not MVP - Week 7-8)
- Input project description + reference photos
- Gemini generates before/after mockup
- Save to device + cloud
- Gallery display with metadata

**Story 4.2: Portfolio Image Management** (Not MVP - Week 8)
- Organize generated designs by project
- Export as PDF or share via link
- Customer approval workflow

---

### Epic 5: Invoicing & Billing (3 stories)

**Story 5.1: Invoice Generation from Projects** (Not MVP - Week 6)
- Generate invoice from project + time entries
- Include line items + time charges
- Calculate tax + totals
- Store as PDF + tracker in DB

**Story 5.2: Invoice Sending & Tracking** (Not MVP - Week 6)
- Email invoice to customer
- Track open status (viewed/not viewed)
- Set payment reminder (due date)

**Story 5.3: Payment Status Management** (Not MVP - Week 6)
- Mark paid / partially paid
- Aging report (overdue invoices)
- Payment history per customer

---

### Epic 6: Web Dashboard (2 stories)

**Story 6.1: Analytics Dashboard** (Not MVP - Week 7-8)
- KPIs: Open projects, unpaid invoices, hours tracked, revenue
- Charts (revenue by month, project distribution by status)

**Story 6.2: Customer & Project Management** (Not MVP - Week 8)
- Customer list with search/filter
- Project kanban board (status columns)
- Time entry timeline
- Bulk invoice generation

---

## Technical Architecture Decisions

### Database
- **Local:** SQLite (supports offline-first workflow)
- **Cloud:** Firebase Realtime DB (Phase 2)
- **Sync:** Local queue → batch sync when online
- **Conflict Resolution:** Last-write-wins (timestamp-based)

### AI Services
- **Time Tracking:** Gemini AI (parse voice/text → structured entries)
- **Image Generation:** Gemini 2.0 (garden visualizations)
- **Text Generation:** Existing Gemini integration (descriptions, estimates)

### Architecture Patterns
- **Data Access:** Repository pattern (abstraction over SQLite)
- **State Management:** Provider + AppState (existing pattern retained)
- **Offline-First:** Local SQLite + sync queue (infrastructure in T8)
- **API Integration:** Services layer (existing pattern)

### Code Quality
- Test coverage > 80% (unit + integration tests)
- WCAG 2.1 AA accessibility compliance
- iOS + Android + Web parity on core features

---

## MVP Definition (Week 6)

**In MVP:**
- ✅ Complete CRM (customer contacts, projects, timeline)
- ✅ AI time tracking (voice + manual entry)
- ✅ Basic invoicing (create from project + time entries)
- ✅ Offline-first SQLite storage
- ✅ Cloud sync infrastructure (ready for backend)

**After MVP (Weeks 7-9):**
- 🔄 Image generation (garden designs, before/after)
- 🔄 Web dashboard (analytics, bulk operations)
- 🔄 Advanced invoicing (email, payment tracking, aging reports)
- 🔄 Firebase cloud integration (full backend)

---

## Risk assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| Data corruption in SharedPreferences → SQLite migration | Medium | High | Build migration script with validation; test with sample data; rollback plan |
| AI rate limits (Gemini API) | Low | Medium | Implement caching; fallback templates; monitor usage |
| Scope creep (too many features in MVP) | High | High | Enforce phase gates; defer image generation + web dashboard to Phase 2 |
| Database schema evolution | Medium | Medium | Implement versioning system (T11); test migrations |
| Image generation quality/cost | Low | Medium | Test with Gemini image models early; consider Replicate alternative |
| Offline sync complexity | Medium | High | Start with simple last-write-wins; add conflict resolution later |
| Web dashboard adds complexity | Medium | Medium | Use Flutter Web first; consider React migration for Phase 3 |

---

## Success Metrics

| Metric | Target | How Measured |
|--------|--------|---------|
| **Velocity** | 80%+ of planned tasks complete on time | Sprint burndown charts |
| **Quality** | < 5% production bugs post-launch | Bug reports from beta testers |
| **Code Coverage** | > 80% for core domains | Test coverage reports |
| **Adoption** | 20+ active beta users by Week 8 | Sign-ups in TestFlight / Google Play Beta |
| **Performance** | App launch < 2s; image gen < 30s | Performance profiling |
| **Accessibility** | WCAG 2.1 AA 100% pass rate | Automated + manual audits |
| **User Satisfaction** | > 4.0/5.0 average rating | App store review scores |

---

## Next Steps

### Phase 2A: Design (Week 2-3)
- 🎨 **UX/UI Agent:** Wireframes, design system updates, accessibility audit
- 📊 **Architect:** Architecture Decision Records (ADRs), technology validation

### Phase 2B: Implementation (Week 4-7)
- 💻 **Coder:** Execute 11 tasks in sequence (T1 → T11)
- 🧪 **QA:** Unit + integration tests (target 80%+ coverage)
- 📋 **Planner:** Unblock mid-sprint dependencies; validate task estimates

### Phase 2C: Validation & Deploy (Week 8-9)
- ✅ **Security Agent:** SAST scan, dependency audit, compliance check
- 🧪 **QA:** Regression testing, beta user feedback
- ⚙️ **DevOps:** CI/CD pipelines, TestFlight + Google Play Beta setup
- 📱 **Product Manager:** Soft launch to 50 beta testers; iterate

---

## Appendix: User Personas

### Marcus (Handwerker) — Primary User
- **Role:** Landscaping/garden business owner
- **Age:** 35-55, moderate technical comfort
- **Devices:** Primarily smartphone (iOS or Android) on job sites
- **Pain Points:** Time-consuming manual entry, scattered communication with customers
- **Goals:** Track time faster, create quotes on-site, manage regular customer relationships

### Christine (Büroassistentin) — Secondary User
- **Role:** Office manager / admin
- **Age:** 25-40, higher technical comfort
- **Devices:** Desktop/web and smartphone
- **Pain Points:** Manual data entry from Marcus, tracking project status, invoice follow-up
- **Goals:** Automate data collection, centralize communication, reduce invoice cycle time

### Klaus (Auftraggeber) — Customer Persona
- **Role:** Homeowner / project decision-maker
- **Age:** 40-70, lower technical comfort
- **Devices:** Primarily calls/messages, occasional email
- **Pain Points:** Unclear scope, trouble visualizing finished product
- **Goals:** Clear communication, fair pricing, professional presentation

---

## References

- **Data Model Diagram:** See Section "Data Model Overview"
- **Task Breakdown:** Section "Phase 2: Development Tasks"
- **User Stories:** Section "User Stories & Acceptance Criteria"
- **Codebase:**
  - Current: `lib/models/models.dart`, `lib/services/app_state.dart`
  - Post-refactor: `lib/models/`, `lib/services/repositories/`, `lib/screens/web/`

---

**Document Generated by:** Planner Agent + Requirements Engineer  
**For Questions:** Contact Orchestrator Agent or Product Manager
