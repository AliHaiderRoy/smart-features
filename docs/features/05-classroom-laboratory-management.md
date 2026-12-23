# Module 5: Classroom & Laboratory Management (Core)

Test cases from the report: CD06
Status: 3 built, 1 partial, 3 not started (of 7).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F033 | Classroom Management | Built | rooms entity, POST/GET/DELETE /rooms, Manage screen. |
| F034 | Laboratory Management | Built | rooms.type = lab; labs only for practical courses. |
| F035 | Room Capacity | Built | Checked as H5 in readiness and the generator. |
| F036 | Available Equipment | Partial | rooms.equipment column exists; not used in the H6 check and no UI. |
| F037 | Room Availability | Not started | Add per-room unavailable slots like teacher availability. |
| F038 | Classroom Booking | Not started | Add room_bookings and endpoints; the generator must respect them. |
| F039 | Room-wise Timetable | Not started | Add an endpoint and screen listing a room's sessions per week. |

## Tasks for Cursor (partial and not started)

- [ ] F036 Available Equipment: rooms.equipment column exists; not used in the H6 check and no UI.
- [ ] F037 Room Availability: Add per-room unavailable slots like teacher availability.
- [ ] F038 Classroom Booking: Add room_bookings and endpoints; the generator must respect them.
- [ ] F039 Room-wise Timetable: Add an endpoint and screen listing a room's sessions per week.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
