# SmartSlot: project package

- `smartslot-api/` NestJS backend (Swagger in development at /docs, TypeORM, Supabase migrations 001-009, KIU faculty seed in `supabase/seed/`)
- `smartslot-web/` Next.js web app (TanStack Query)
- `smartslot-mobile/` Flutter app for teachers and students (read-only)
- `docs/PRODUCTION_CHECKLIST.md` what is done and what is still missing before real use
- `docs/SmartSlot_Master_Prompt.md` full project prompt for Claude Code or Cursor

Start with `docs/PRODUCTION_CHECKLIST.md`. Nothing here has been executed end to end: build and test each part on your own machine first.
Order to run: create Supabase project, run migrations 001-009 in order, run `supabase/seed/kiu_faculty.sql`, create the first admin with `smartslot-api/scripts/create-admin.ts`, start the API, then the web app.
