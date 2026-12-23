# SmartSlot: going live checklist (KIU Main Campus)

## Done in round 5
- Teacher availability (cell by cell), campus-wide blocked slots (e.g. Friday prayer break) and dated public holidays: entities, migration 009, endpoints, and a Next.js `Availability` screen (not run).
- The generator, the editor move check (H4 per slot, alternatives) and the readiness check now respect availability and blocked slots. Holidays are left out of the .ics calendar export (EXDATE). Tested as pure logic in a sandbox: 8 of 8 sessions placed with none in an unavailable or blocked cell, the editor check refuses an unavailable slot, alternatives avoid unavailable cells, holiday dates map to the right weekdays.
- Dated holidays do not change the weekly timetable itself (it repeats every week); they only affect calendar exports and, later, cancellation notices.

## Done in round 4
- Generated drafts can be saved (`POST /offerings/generate` with `save: true`): version number counts up per department and shift, older unsubmitted drafts are archived. Migration 008 adds the shift.
- Editor endpoints: `GET /timetables/list`, `GET /timetables/:id/full`, `PATCH /timetables/:id/entries/:entryId` (move validated by the engine on a copy, refused with reasons and alternative slots, drafts only, audit-logged).
- Next.js: the Timetable editor now loads saved timetables from the API; the demo fixtures (`demo.ts`) are removed and `/` redirects to the editor. Offerings page can save a draft and open it.
- Not run: no part of this was executed; the engine validation (`whatIf`, clash checks) was tested earlier as pure logic only.

## Done in round 3
- Course offerings (course x section x teacher): entity, migration 007, endpoints (list, add, remove).
- Readiness check before generation (missing teacher, no lab, no room big enough, teacher over the weekly limit) and `POST /offerings/generate` that builds the generator input from real database rows for one shift. Logic tested end to end in a sandbox: 16 of 16 sample sessions placed, 0 hard violations, and the blocking cases are caught.
- Next.js `Offerings` screen (not run).

## Done in round 2
- Backend CRUD endpoints for departments (list), teachers (list/add/update/CSV import), rooms, courses and sections, with Department/Campus scope checks. Migration 006.
- CSV import is all-or-nothing with row-level errors (tested as pure logic).
- Next.js `Manage` screen (teachers, rooms, courses, sections) wired to these endpoints (not run).

## Done in round 1
- Real faculty loaded as seed data: 94 teachers in 19 departments (`smartslot-api/data/kiu_faculty.csv`, `supabase/seed/kiu_faculty.sql`).
- Migration 005 (campuses, departments, teacher designation/subjects/HOD flag).
- Fixed a real bug: TypeORM column names did not match the SQL migrations (camelCase vs snake_case). `SnakeNamingStrategy` added.
- No default passwords: first Super Admin is created with `scripts/create-admin.ts` from environment variables.
- Production guards: Helmet, login rate limit (5 per minute), global rate limit, Swagger off in production, startup fails if secrets or CORS are not set.
- Flutter demo mode is now OFF by default.

## Still missing before real use (honest list)
1. **Still missing endpoints:** edit/delete for courses and sections, programs and semesters, course offerings (course x section x teacher), time slots and shifts, the teacher availability grid endpoint, holidays. Dashboard screen (real numbers from the API), student-clash check H11, and the AI what-if endpoint still ignores slot availability.
2. **Next.js:** Manage and Offerings screens exist, but the timetable editor still runs on demo fixtures (`src/app/demo.ts`); it now loads a saved draft, but moves only check H1-H4 and a drag does not yet check H5/H6 or soft-constraint warnings. Time slots per shift are a fixed placeholder (5 per day), and the generator does not yet apply the shift rule per section (H7), so morning and evening are generated separately.
3. **Data not in your list** (must be collected): rooms and labs with capacity and equipment, programs, semesters and sections with sizes, courses with credit hours and weekly sessions, which teacher teaches which course, real working days, availability and weekly hour limits (defaults of Mon-Fri and 18 hours are placeholders), time slots per shift, public holidays.
4. **User accounts:** create real accounts (HODs as Department Admins, Deans or Registrar as Campus Admin) through an invite or set-password flow. No such flow exists yet.
5. **Nothing was run.** The whole project, including the new migration and seed, must be built and executed on your machine and in a staging environment first. Controllers, services, database access, exports, e-mail and Gemini calls have never been executed.
6. **Security review, backups with a tested restore, HTTPS, monitoring**, and refresh tokens are still open. A single real pilot (one department) before the whole campus is strongly recommended.
7. **Report and scope:** the report still says no real data and no mobile app. Update it before submission.

## Data questions for the project owner
- Section 2 (KIU-LMS / IT staff) was NOT loaded as teachers because they are support staff, not teaching faculty.
- Several people are marked "HoD" inside Computer Science (4 people). The seed places Dr. Dostdar Hussain in "AI & Data Science", Dr. Gul Jabeen in "Software Engineering", and three IT lecturers in "Information Technology". Please confirm the real department structure.
- Dr. Gul Sahar, Dr. Muhammad Shahid Malik: "Courses N/A" in the list, so they have no subjects.
- Two different people are named Dr. Muhammad Ismail (IT and Chemistry). They are kept as separate teachers.
- Most rows only say "<Department> Subjects": subjects are empty for them until courses are entered.
- "Faculty" and "Assistant Professor / HOD" style designations are stored exactly as written.
- The list has names only: no e-mail addresses, so teacher accounts cannot be created yet.
