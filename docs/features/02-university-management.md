# Module 2: University Management (Core)

Test cases from the report: AD05
Status: 2 built, 3 partial, 3 not started (of 8).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F011 | Campus Management | Partial | campuses table and seed (KIU Main Campus); no CRUD endpoints or screen. |
| F012 | Faculty Management | Not started | No faculty entity; add faculties between campus and department. |
| F013 | Department Management | Partial | departments table, seed of 19, GET /departments; no create, edit or delete. |
| F014 | Degree Program Management | Not started | Program is only a text field on sections; create a programs entity with CRUD. |
| F015 | Academic Session Management | Not started | Add academic_sessions entity and screen. |
| F016 | Semester Management | Partial | Semester is an integer on sections; make a real semester entity linked to session and program. |
| F017 | Section Management | Built | POST/GET /sections and the Manage screen; add edit and delete. |
| F018 | Morning / Evening Shift Management | Built | sections.shift; generation runs per shift (OfferingsController.generate). |

## Tasks for Cursor (partial and not started)

- [ ] F011 Campus Management: campuses table and seed (KIU Main Campus); no CRUD endpoints or screen.
- [ ] F012 Faculty Management: No faculty entity; add faculties between campus and department.
- [ ] F013 Department Management: departments table, seed of 19, GET /departments; no create, edit or delete.
- [ ] F014 Degree Program Management: Program is only a text field on sections; create a programs entity with CRUD.
- [ ] F015 Academic Session Management: Add academic_sessions entity and screen.
- [ ] F016 Semester Management: Semester is an integer on sections; make a real semester entity linked to session and program.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
