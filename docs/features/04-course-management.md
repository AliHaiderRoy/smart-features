# Module 4: Course Management (Core)

Test cases from the report: TG05
Status: 5 built, 1 partial, 1 not started (of 7).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F026 | Course Title and Course Code | Built | courses entity, POST/GET /courses, Manage screen. |
| F027 | Credit Hours | Built | courses.credit_hours. |
| F028 | Theory / Practical Classes | Built | courses.type; practical means lab (H6). |
| F029 | Weekly Lecture Requirements | Built | courses.weekly_sessions drives generation. |
| F030 | Course-to-Teacher Assignment | Built | course_offerings, POST /offerings, Offerings screen. |
| F031 | Course-to-Semester Assignment | Partial | An offering links a course to a section that has a semester number; no explicit course-semester mapping. |
| F032 | Multiple Teachers per Course | Not started | One teacher per offering; add offering_teachers (main and assistant). |

## Tasks for Cursor (partial and not started)

- [ ] F031 Course-to-Semester Assignment: An offering links a course to a section that has a semester number; no explicit course-semester mapping.
- [ ] F032 Multiple Teachers per Course: One teacher per offering; add offering_teachers (main and assistant).

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
