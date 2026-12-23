# Module 1: Admin Dashboard (Core)

Test cases from the report: RP01, AD05
Status: 7 built, 3 partial, 0 not started (of 10).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F001 | Total Departments | Built | GET /dashboard (counts.departments, scoped to the caller) and the Next.js Dashboard card. |
| F002 | Total Teachers | Built | GET /dashboard counts.teachers; Dashboard card. |
| F003 | Total Students | Partial | Dashboard shows the sum of section sizes as a proxy; a real students table and CSV import are still missing. |
| F004 | Total Courses | Built | GET /dashboard counts.courses; Dashboard card. |
| F005 | Total Classrooms | Built | GET /dashboard counts.classrooms; Dashboard card. |
| F006 | Total Laboratories | Built | GET /dashboard counts.laboratories; Dashboard card. |
| F007 | Today's Classes | Built | GET /dashboard counts.todayClasses from published timetables for today's weekday (0 on weekends). |
| F008 | Timetable Completion Status | Built | GET /dashboard completion: placed vs required sessions per department and shift, with status and version. |
| F009 | Teacher Workload Statistics | Partial | workloadReport and GET /reports/:id/workload exist; no dashboard widget. |
| F010 | Classroom Utilization Statistics | Partial | utilisationReport and GET /reports/:id/utilisation exist; no dashboard widget. |

## Tasks for Cursor (partial and not started)

- [ ] F003 Total Students: Dashboard shows the sum of section sizes as a proxy; a real students table and CSV import are still missing.
- [ ] F009 Teacher Workload Statistics: workloadReport and GET /reports/:id/workload exist; no dashboard widget.
- [ ] F010 Classroom Utilization Statistics: utilisationReport and GET /reports/:id/utilisation exist; no dashboard widget.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
