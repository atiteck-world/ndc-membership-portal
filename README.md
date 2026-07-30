# NDC Member Portal

A membership registration and administration portal for the National Democratic
Congress (NDC). Built with Next.js (App Router) and Supabase (Postgres + Auth).

- **Public site** — a landing page and a self-service registration form for new
  members.
- **Admin portal** (`/admin`) — sign-in for party officials to review, approve,
  or reject registrations, track dues, manage the officials roster, and view
  an audit trail. Access is scoped by the party hierarchy (national → regional
  → constituency → branch) via Postgres Row Level Security.

## Tech stack

- [Next.js 16](https://nextjs.org) (App Router, Turbopack)
- [React 19](https://react.dev)
- [Tailwind CSS 4](https://tailwindcss.com)
- [Supabase](https://supabase.com) — Postgres, Auth, and RLS as the security
  boundary (`@supabase/ssr` for session handling in Server Components /
  Route Handlers, `@supabase/supabase-js` for the client and for the
  service-role admin operations)

## Getting started

### 1. Install dependencies

```bash
npm install
```

### 2. Set up the Supabase project

Create a project at [supabase.com](https://supabase.com), then run the SQL
files in `supabase/` **in this order**, in the Supabase SQL editor:

1. `schema.sql` — core schema: `members`, `party_officials`, `dues_payments`,
   `audit_log`, enums, triggers, and the initial RLS policies.
2. `register_member.sql` — the `register_member()` RPC used by the public
   registration form.
3. `admin_actions.sql` — `approve_member` / `reject_member` /
   `suspend_member` / `reactivate_member` / `admin_dashboard_stats` RPCs used
   by the admin portal.
4. `officials_management.sql` — adds `is_active` to `party_officials` and the
   RLS a national officer needs to manage the officials roster.
5. `duplicate_detection.sql` — `pg_trgm` + `find_possible_duplicates()`, used
   to flag likely repeat registrations on the member detail page.
6. `fix_officials_recursion.sql` — a follow-up fix to a self-referencing RLS
   policy introduced in step 4 (see the file header for why).

Then create your first national officer: add a user under **Authentication →
Users** in the Supabase dashboard, then link them with:

```sql
insert into party_officials (user_id, full_name, role)
select id, 'Your Name', 'national'
from auth.users
where email = 'you@example.com';
```

Every other official can be invited from `/admin/officials` once you're
signed in as a national officer.

### 3. Configure environment variables

Copy `.env.local.example` to `.env.local` and fill in the values from
**Supabase → Project Settings → API**:

```bash
cp .env.local.example .env.local
```

| Variable | Used by | Notes |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | public site + admin | safe to expose |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | public site + admin | safe to expose, RLS is the real boundary |
| `SUPABASE_SERVICE_ROLE_KEY` | `/admin/officials` invite flow only | **server-only** — bypasses RLS entirely, never prefix with `NEXT_PUBLIC_` |

### 4. Run the dev server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) for the public site, or
[http://localhost:3000/admin/login](http://localhost:3000/admin/login) to
sign in as an official.

## Project structure

```
app/
  (site)/            Public marketing pages (/, /register) + shared header/footer
  admin/
    login/            Official sign-in
    (dashboard)/       Auth-guarded admin shell (dashboard, members, officials, audit)
lib/
  supabaseClient.js    Anon-key client used by the public registration form
  supabase/
    client.ts          Browser client for "use client" admin components
    server.ts          Server Component / Server Action client (cookie-based session)
    admin.ts            Service-role client — server-only, used by the officials invite flow
proxy.ts               Refreshes the Supabase session and gates /admin/* routes
supabase/               SQL to run in the Supabase SQL editor (see above, run in order)
```

## Access model

Party officials (`party_officials`) each have a `role` — `national`,
`regional`, `constituency`, or `branch` — and a matching scope column. A
Postgres function, `has_scope()`, is used across the RLS policies so an
official only ever reads or edits members within their own jurisdiction; the
admin UI doesn't need to duplicate this logic client-side. National officers
additionally get full access, can manage the officials roster, and can read
the audit log.

## Useful commands

```bash
npm run dev      # start the dev server (Turbopack)
npm run build    # production build
npm run lint     # eslint
```
