# Module 6: Smart Timetable Generation (Core)

Test cases from the report: TG01-TG07
Status: 5 built, 5 partial, 1 not started (of 11).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F040 | Automatic Timetable Generation | Built | GeneratorService and POST /offerings/generate (optional save). |
| F041 | Manual Timetable Creation | Partial | POST /timetables stores given placements; no UI to add a session by hand. |
| F042 | Drag-and-Drop Scheduling | Built | Editor page and PATCH /timetables/:id/entries/:entryId validated by the engine. |
| F043 | Day-wise Scheduling | Partial | Grid is by day; no day-restricted generation option. |
| F044 | Semester-wise Scheduling | Partial | Generation is per department and shift; semester is not yet a filter. |
| F045 | Department-wise Scheduling | Built | Generation and listing are per department. |
| F046 | Teacher-wise Scheduling | Partial | Teacher constraints are respected; no teacher-centred editing view. |
| F047 | Lab Scheduling | Built | Labs only in lab rooms; consecutive double slots (S6) not implemented. |
| F048 | Multiple Sections Management | Built | Many sections generated together without clashes. |
| F049 | Morning / Afternoon Scheduling | Partial | Morning and evening shifts only; afternoon is not modelled. |
| F050 | Custom Time Slots | Not started | Slots are a fixed placeholder (5 per day); add time_slots per shift. |

## Tasks for Cursor (partial and not started)

- [ ] F041 Manual Timetable Creation: POST /timetables stores given placements; no UI to add a session by hand.
- [ ] F043 Day-wise Scheduling: Grid is by day; no day-restricted generation option.
- [ ] F044 Semester-wise Scheduling: Generation is per department and shift; semester is not yet a filter.
- [ ] F046 Teacher-wise Scheduling: Teacher constraints are respected; no teacher-centred editing view.
- [ ] F049 Morning / Afternoon Scheduling: Morning and evening shifts only; afternoon is not modelled.
- [ ] F050 Custom Time Slots: Slots are a fixed placeholder (5 per day); add time_slots per shift.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
