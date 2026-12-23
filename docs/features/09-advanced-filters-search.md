# Module 9: Advanced Filters & Search (Core)

Test cases from the report: AI02, PT01
Status: 0 built, 7 partial, 3 not started (of 10).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F071 | Search by Teacher | Partial | Name/subject search on the Manage screen; AI search accepts a teacher. |
| F072 | Search by Department | Partial | Department selector on Manage, Offerings and Editor. |
| F073 | Search by Program | Not started | Needs the programs entity (F014). |
| F074 | Search by Semester | Not started | Needs the semester entity (F016). |
| F075 | Search by Section | Partial | Section selector in the editor; no search endpoint. |
| F076 | Search by Course | Not started | Add course search endpoint and UI. |
| F077 | Search by Classroom | Partial | AI search accepts a room filter. |
| F078 | Search by Day | Partial | AI search accepts a day filter. |
| F079 | Search by Time Slot | Partial | AI search accepts a slot filter. |
| F080 | Combined Advanced Filters | Partial | AI search combines filters; no general search API or UI. |

## Tasks for Cursor (partial and not started)

- [ ] F071 Search by Teacher: Name/subject search on the Manage screen; AI search accepts a teacher.
- [ ] F072 Search by Department: Department selector on Manage, Offerings and Editor.
- [ ] F073 Search by Program: Needs the programs entity (F014).
- [ ] F074 Search by Semester: Needs the semester entity (F016).
- [ ] F075 Search by Section: Section selector in the editor; no search endpoint.
- [ ] F076 Search by Course: Add course search endpoint and UI.
- [ ] F077 Search by Classroom: AI search accepts a room filter.
- [ ] F078 Search by Day: AI search accepts a day filter.
- [ ] F079 Search by Time Slot: AI search accepts a slot filter.
- [ ] F080 Combined Advanced Filters: AI search combines filters; no general search API or UI.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
