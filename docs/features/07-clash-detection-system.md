# Module 7: Clash Detection System (Core)

Test cases from the report: CD01-CD08
Status: 6 built, 2 partial, 0 not started (of 8).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F051 | Teacher Time Clash Detection | Built | ClashService H1. |
| F052 | Classroom Time Clash Detection | Built | ClashService H2. |
| F053 | Student Lecture Clash Detection | Partial | Same-section check only; overlap for students in two offerings (H11) is missing. |
| F054 | Semester and Section Clash Detection | Built | ClashService H3. |
| F055 | Teacher Availability Conflict | Built | H4 on working days and individual cells. |
| F056 | Laboratory Booking Conflict | Partial | Double booking caught as H2; equipment and room bookings are not checked. |
| F057 | Automatic Conflict Warnings | Built | Editor refuses with codes and reasons; POST /clashes/check. |
| F058 | Alternative Time Slot Suggestions | Built | ClashService.alternatives, shown as buttons in the editor. |

## Tasks for Cursor (partial and not started)

- [ ] F053 Student Lecture Clash Detection: Same-section check only; overlap for students in two offerings (H11) is missing.
- [ ] F056 Laboratory Booking Conflict: Double booking caught as H2; equipment and room bookings are not checked.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
