# SmartSlot: Master Prompt

Copy everything below into Claude Code, Cursor, or a new chat. Attach the FYP report PDF and `smartslot-project.zip` if you have them.

---

## 1. Role and goal

You are a senior full-stack engineer. Build **SmartSlot, an AI-Powered University Timetable Management System** (BS Computer Science final year project, Karakoram International University, session 2023-2027). It is an academic project, not a commercial product. Work incrementally, keep the code runnable at every step, and never claim a result you have not actually run.

## 2. Tech stack (fixed)

- **Frontend:** Next.js 15 (App Router), React 19 (web); Flutter 3 (mobile companion), TypeScript, TanStack Query, dnd-kit for drag-and-drop, Tailwind CSS.
- **Backend:** NestJS 11, TypeScript, Swagger (`/docs`), class-validator, TypeORM.
- **Database:** PostgreSQL on Supabase, schema changes only through SQL migrations (`api/supabase/migrations`). `DB_SYNCHRONIZE=false` in production.
- **Auth:** JWT access and refresh tokens, bcrypt password hashes, deny-by-default guard (`@Public()` opts out), `@Roles()` guard.
- **AI:** Google Gemini API, called server-side only. Model name comes from `GEMINI_MODEL` (do not hardcode).
- **Other:** nodemailer (SMTP), exceljs and pdfkit for exports, Docker, GitHub Actions, Vercel for the web app.
- **Layout:** `smartslot-api/` (NestJS) and `smartslot-web/` (Next.js). Pure logic lives in framework-free files (`engine/`, `timetables/workflow.ts`, `timetables/versioning.ts`, `notifications/notifications.ts`, `reports/reports.ts`, `portal/portal.ts`, `ai/ai.ts`) so it can be unit-tested without Nest.

## 3. Domain model

Hierarchy: campus > faculty > department > program > academic session > semester > section, with morning/evening shifts and time slots. Resources: teachers (working days, availability grid, max weekly hours), courses (code, credits, theory/practical, weekly requirement), course offerings (course x semester x section), offering_teachers, rooms (classroom/lab, capacity, equipment), room bookings. Timetables (versioned, status) and timetable_entries (offering, section, teacher, room, day, slot). Supporting: users, notifications, audit_logs, holidays, exam_slots, substitutions, cancellations. Entries have unique indexes on (timetable, teacher|room|section, day, slot).

## 4. Constraint model (the core)

**Hard constraints (every saved/approved timetable must satisfy all):**
H1 teacher max one session per day+slot. H2 room max one session per day+slot. H3 section max one session per day+slot. H4 only teacher's working days and available slots. H5 room capacity >= section size. H6 lab sessions only in lab rooms with required equipment. H7 only slots of the section's shift. H8 every offering gets its required weekly sessions or the shortfall is reported with a reason. H9 teacher weekly hours <= maximum. H10 no session on a holiday or blocked date. H11 students enrolled in two offerings have no overlapping sessions.

**Soft constraints (optimised, weight):** S1 teacher preferred days/slots (3), S2 minimise gaps (4), S3 balance sessions across days (3), S4 max 3 consecutive teaching hours (3), S5 spread a course's lectures over different days (4), S6 lab sessions as consecutive double slots (2), S7 same room for consecutive sessions (1), S8 balance room utilisation (1).

**Quality score:** `Q = 100 x (1 - P / P_max)`, P = sum of weight x violations. A timetable with any hard violation is not scored and cannot be submitted.

**Generator:** expand offerings into sessions, order by difficulty (labs, teachers with few slots, large sections first), build candidate (day, slot, room) triples that pass all hard constraints, pick lowest soft penalty, bounded backtracking, local-improvement pass, report unplaced sessions with the violated constraint code. No claim of mathematical optimality.

**Clash service:** indexes keyed by teacher/room/section + day + slot, O(1) check, returns violations with code H1-H11, message and conflicting entry, plus alternative free slots.

## 5. Roles and rules

Roles: Super Admin, Campus Admin (own campus), Department Admin (own department), Teacher, Student. Access matrix: Dept Admin manages teachers/courses/rooms/timetable of own department and may only submit; Campus Admin approves and publishes for own campus; Teachers and students see only their own published timetable; only Super Admin sees audit logs and backups.

Business rules: (1) no publish without approval and zero hard violations; (2) at most one session per teacher/room/section per slot; (3) only the section's shift slots, not on holidays/exams; (4) teacher hour limits and working days; (5) lab in lab room, capacity >= section size; (6) every offering gets its weekly sessions or is reported unplaced; (7) any change to a published timetable creates a new version and triggers notifications; (8) dept/campus scope enforced on every request; (9) AI output is advisory, validated by the engine, applied only after user confirmation; (10) every create/update/delete/approve/publish is audit-logged.

Workflow states: Draft > Submitted > Approved > Published > Archived. Reject returns to Draft (comment required). Revising a published timetable opens a new draft version; the previous published version stays visible to portals until the new one is published, then it is archived (confirm this choice with the project owner).

## 6. The 15 modules (130 features, F001-F130)

1 Admin Dashboard (F001-F010) 2 University Management (F011-F018) 3 Teacher Management (F019-F025) 4 Course Management (F026-F032) 5 Classroom and Laboratory Management (F033-F039) 6 Smart Timetable Generation incl. drag-and-drop, custom slots (F040-F050) 7 Clash Detection (F051-F058) 8 AI Integration (F059-F070, extended) 9 Advanced Filters and Search (F071-F080) 10 Teacher Portal (F081-F087) 11 Student Portal (F088-F094) 12 Reports and Analytics incl. PDF/Excel export (F095-F103) 13 Notifications, in-app and e-mail (F104-F109, extended) 14 Security and Administration: RBAC, approval, version history, audit logs, backup/restore, import/export (F110-F120) 15 Advanced University Features: multi-campus, multi-university tenant id, academic calendar, holidays, exam timetables, special classes, guest lecturers, substitutions, cancellations, LMS via documented REST export (F121-F130, extended). Core modules first, extended modules after the engine, API and portals are stable.

## 7. AI rules (non-negotiable)

AI never writes to the database and is never in the correctness path. Flow: AI proposes (structured JSON) > the deterministic engine validates against schema, real data and H1-H11 > the user confirms. Assistant answers are built from queried data, not model memory. Natural-language search converts text to a validated filter schema (reject unknown fields and invented names). What-if and optimisation run on a copy. If Gemini is unavailable or its output is rejected, fall back to rule-based parsing and suggestions. Features: assistant, NL search, clash resolution with ranked alternatives, workload balancing, classroom allocation, optimisation, what-if, quality score with explanation.

## 8. Current state (honest status: 57 of 130 features written, 41 partial, 32 not started, 0 verified end to end)

Definitions. **Built** = the main behaviour exists in code. **Partial** = some of it exists (backend only, one case, no UI, or placeholder). **Not started** = nothing in code. **Nothing has been run end to end**: only pure logic (generator, clash checks, workflow, versioning, notifications, reports, portal view-model, AI validation, availability, import validation) was tested in a sandbox with Node. Controllers, services, database access, exports, SMTP, Gemini, Next.js and Flutter were never compiled or executed. The HTML previews made in chat are NOT part of the code.

What exists in the repo (`smartslot-api`, `smartslot-web`, `smartslot-mobile`):
- **API (NestJS):** auth (JWT, roles, deny-by-default, login rate limit), dashboard numbers, master data (departments, teachers incl. CSV import, rooms, courses, sections), offerings (course x section x teacher) with readiness check and `POST /offerings/generate` (optionally saves a draft), clash check, generator, saved drafts with versions, editor endpoints (list, full, move), workflow (submit, approve, reject, publish) with audit log, revise-after-publish, version diff, notifications (in-app + e-mail queue), portal (own published timetable), reports (workload, utilisation, free rooms, workload export xlsx/pdf), AI search and what-if (Gemini with rule-based fallback), availability, blocked slots, holidays, calendar export (.ics with holiday EXDATE).
- **Database:** migrations 001-009 in order, then `supabase/seed/kiu_faculty.sql` (94 real KIU teachers, 19 departments). Column names use `SnakeNamingStrategy`.
- **Web (Next.js):** login, Dashboard, Timetable editor (loads saved drafts, drag-and-drop move, workflow bar), Offerings, Manage (teachers, rooms, courses, sections), Availability. Not built in Next.js: reports, notifications, AI panel, teacher/student portal, admin/audit screens.
- **Mobile (Flutter):** login, own timetable (weekly/daily, free periods), notifications. Not compiled.

Known limitations to fix: generator applies one slot list to everyone (no per-section shift rule H7, so shifts are generated separately); no student-overlap rule H11; only soft constraints S2 and S5 are scored; time slots are a fixed placeholder (5 per day); teacher working days (Mon-Fri) and weekly hours (18) are placeholders for all seeded teachers; backtracking can discard progress on long searches; AI what-if ignores slot availability; user accounts can only be created by the admin script or SQL (no invite flow), so teacher/student portals cannot be used yet.

## 9. Still to build (work in this order)

0. **Get it running first.** Create the Supabase project, run migrations 001-009 and the seed, create the first admin with `scripts/create-admin.ts`, `npm install` and build both apps, run `flutter create .` in `smartslot-mobile`. Report every error and fix it before adding anything.
1. **Dashboard:** counts, today's classes and completion are built (F001, F002, F004-F008). Remaining: a real students table with CSV import (F003) and workload and utilisation widgets (F009, F010).
2. **User provisioning:** invite or set-password flow, link users to teacher or section, create Department/Campus Admins (F081, F088, F112, F113).
3. **University structure:** faculties, programs, academic sessions, semesters as real entities with CRUD (F012, F014-F016); edit/delete for courses and sections; multiple teachers per course (F032).
4. **Generator quality:** per-section shift rule H7, student overlap H11, soft constraints S1, S3, S4, S6-S8, local-improvement pass, best-partial result on timeout, configurable time slots per shift (F050), afternoon shift (F049).
5. **Rooms:** equipment check for H6, room availability and bookings, room-wise timetable (F036-F039); manual session creation UI (F041).
6. **Portals and reports in Next.js:** teacher/student timetable pages, PDF download (F087, F094), printable view (F103), the remaining reports (F096, F097, F099, F101), export for every report (F102).
7. **Notifications UI:** bell and inbox in web; later push on mobile.
8. **AI:** Gemini UI panel (assistant, NL search), workload balancing, classroom allocation, optimisation, recommendations, AI-assisted generation (F059-F070). Keep the rule: AI proposes, engine validates, user confirms.
9. **Advanced features:** exam timetables, special classes, guest lecturers, substitutions, cancellations (F125-F129), LMS REST export (F130), multi-university tenant id (F122).
10. **Hardening and release:** audit-log viewer, refresh tokens, backup/restore runbook (F119), Dockerfile and CI, run all 44 test cases and record real results, security review, one-department pilot, then campus rollout.

## 10. How to work

1. Read the existing code first; do not rewrite what works.
2. One feature at a time: backend logic (pure function + unit test), then endpoint, then UI.
3. Run `npm install`, build, lint and tests after each step and fix real errors. Never say something works unless you ran it.
4. Keep correctness rules in one place (the engine); the editor, generator and AI all call it.
5. Every error shown to a user states its reason (explainability), and every warning names the constraint code.
6. Validate all input (class-validator), check role and scope on every protected route, never expose secrets to the browser.
7. After each feature give: what changed, how to run it, what was tested, what is still unverified.

## 11. Testing and definition of done

Implement the 44 planned test cases and fill the record sheet honestly: TG01-TG07 generation, CD01-CD08 clashes, AI01-AI07 AI, PT01-PT06 portals and notifications, SE01-SE07 security/workflow, RP01-RP04 reports, AD01-AD05 advanced features, plus acceptance scenarios AT01-AT16 with synthetic data. The project is "done" when all modules run end to end on the author's own setup, all 44 tests are executed with recorded results, the deployment checklist is complete (strong secrets, tested backup restore, admin guide), and the report states only what was actually measured. Do not claim performance, time-saving, or user-acceptance results without real measurements; list limitations (not proven optimal, no load test, AI depends on an external service, accessibility not yet assessed).

## 12. Environment variables

`NEXT_PUBLIC_API_URL`, `DATABASE_URL`, `DB_SSL`, `DB_SYNCHRONIZE`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `SMTP_HOST`, `SMTP_USER`, `SMTP_PASSWORD`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `CORS_ORIGINS`. Secrets live only in environment variables.

## 12b. Mobile app (Flutter)

Include a Flutter app, `smartslot-mobile/`, for teachers and students (read-only): login, own published timetable (weekly and daily), free periods, in-app notifications with unread badge, pull-to-refresh. It uses the same REST API and JWT as the web app; it never talks to the database. Admin features stay web-only. Starter code exists with a demo mode (`--dart-define=MOCK=true`) and was not compiled or run by the author. Note: the FYP report lists native mobile apps as out of scope, so update the scope section (1.5) and future work (5.3) of the report to say the mobile app is a read-only companion.

## 13. First task

Start by running the existing `smartslot-api` and `smartslot-web`, report every build or runtime error, fix them, then continue with Section 9 in the order: seed script, Next.js screens for the editor and workflow wired to the API, portals, reports, notifications, AI panel, remaining modules.

## 14. Feature status table (F001-F130)

Per-feature files with notes and tasks are in `docs/features/` (one file per module, start with `docs/features/README.md`).

| # | Module | Built | Partial | Not started |
|---|---|---|---|---|
| 1 | Admin Dashboard | F001, F002, F004-F008 | F003, F009, F010 | none |
| 2 | University Management | F017, F018 | F011, F013, F016 | F012, F014, F015 |
| 3 | Teacher Management | F019, F020, F022, F023 | F021, F024, F025 | none |
| 4 | Course Management | F026-F030 | F031 | F032 |
| 5 | Classroom and Laboratory | F033, F034, F035 | F036 | F037, F038, F039 |
| 6 | Smart Timetable Generation | F040, F042, F045, F047, F048 | F041, F043, F044, F046, F049 | F050 |
| 7 | Clash Detection | F051, F052, F054, F055, F057, F058 | F053, F056 | none |
| 8 | AI Integration | F066 | F060, F061, F065, F067, F069 | F059, F062, F063, F064, F068, F070 |
| 9 | Filters and Search | none | F071, F072, F075, F077-F080 | F073, F074, F076 |
| 10 | Teacher Portal | F082-F085 | F081, F086 | F087 |
| 11 | Student Portal | F089-F092 | F088, F093 | F094 |
| 12 | Reports and Analytics | F095, F098, F100 | F102 | F096, F097, F099, F101, F103 |
| 13 | Notifications | F104-F109 | none | none |
| 14 | Security and Administration | F110, F111, F114-F117 | F112, F113, F118, F120 | F119 |
| 15 | Advanced University Features | F124 | F121, F123 | F122, F125-F130 |
| | **Total (130)** | **57** | **41** | **32** |

Most "Built" items are backend only (API exists, no Next.js screen) and none has been run end to end. Treat a feature as done only after it runs on a real database and its test case passes.
