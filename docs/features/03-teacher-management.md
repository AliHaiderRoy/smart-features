# Module 3: Teacher Management (Core)

Test cases from the report: TG03, CD05
Status: 4 built, 3 partial, 0 not started (of 7).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F019 | Teacher Profiles | Built | teachers entity, 94 seeded, GET/POST/PATCH /teachers, CSV import, Manage screen. |
| F020 | Teacher Availability | Built | teacher_unavailable, GET/PUT /teachers/:id/availability, Availability screen; respected by generator and editor. |
| F021 | Teacher Working Days | Partial | working_days column and PATCH exist; Mon-Fri placeholder for everyone; no UI to edit. |
| F022 | Maximum Weekly Teaching Hours | Built | max_weekly_hours enforced as H9 in the generator; 18 is a placeholder. |
| F023 | Teacher Free Periods | Built | portal.ts buildWeek computes gaps; shown by the portal API and mobile app. |
| F024 | Teacher Workload Management | Partial | Workload report exists; AI balancing (F062) and a reassignment UI are missing. |
| F025 | Teacher-wise Timetable | Partial | GET /portal/me/timetable shows a teacher their own; admin view of any teacher is missing. |

## Tasks for Cursor (partial and not started)

- [ ] F021 Teacher Working Days: working_days column and PATCH exist; Mon-Fri placeholder for everyone; no UI to edit.
- [ ] F024 Teacher Workload Management: Workload report exists; AI balancing (F062) and a reassignment UI are missing.
- [ ] F025 Teacher-wise Timetable: GET /portal/me/timetable shows a teacher their own; admin view of any teacher is missing.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
