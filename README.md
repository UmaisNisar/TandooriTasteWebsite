# Tandoori Tastes

A restaurant website with its own admin panel, so the owner can change the menu, opening hours, announcements and page content without a developer.

**Live: [tandoori-taste-website.vercel.app](https://tandoori-taste-website.vercel.app)**

![Next.js 14](https://img.shields.io/badge/Next.js-14-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-3ecf8e)
![Auth.js 5 beta](https://img.shields.io/badge/Auth.js-v5_beta-purple)
![Tailwind CSS 3](https://img.shields.io/badge/Tailwind_CSS-3-38bdf8)

![Tandoori Tastes menu page: the heading "From the tandoor to your table" in gold on a dark background, with a category filter bar showing only All and no dishes listed](docs/screenshots/home.png)

## What it does

**For guests**

- Home, menu, about and contact pages, with the menu filterable by category.
- Featured dishes, an image slider, reviews and an announcement banner.
- An open or closed badge that takes weekly hours and holidays into account.
- Links to delivery services.

**For the owner**, behind a login

- Add, edit and delete dishes and categories, with image upload.
- Edit home, about and contact content.
- Manage slides, announcements, reviews, opening hours, holidays and delivery links.

## How it is built

Next.js App Router with TypeScript and Tailwind CSS, on a Postgres database hosted by Supabase. Sign-in uses Auth.js (NextAuth v5) with bcrypt password hashes and JWT sessions.

```mermaid
flowchart LR
  G[Guest] --> P[Public pages<br/>revalidated every 30 s]
  O[Owner] --> M[Middleware<br/>admin role check]
  M --> A[Admin panel and API]
  P -->|supabase-js over HTTP| D[(Supabase Postgres)]
  A -->|pg, parameterised SQL| D
```

### Decisions worth reading

**Two ways to reach one database.** Serverless functions can exhaust Postgres connections quickly. Most public reads go through Supabase's HTTP API in [`menu-helpers.ts`](lib/menu-helpers.ts) and [`content-helpers.ts`](lib/content-helpers.ts), and use no database connection from the app. Admin writes use a `pg` pool in [`db.ts`](lib/db.ts), limited to two connections, with retries for connection failures and pool exhaustion.

**The menu loads in one request.** Categories, dishes and featured flags come back from a single nested select, then get reshaped for the page. The page is cached and refreshed every 30 seconds, so an edit shows up shortly after saving without a query per visitor.

**Admin access is checked more than once.** [`middleware.ts`](middleware.ts) covers `/admin` and `/api/admin`, the [admin layout](app/%28admin%29/admin/layout.tsx) checks the session again, and handlers that create, change or delete content check the role themselves.

**SQL is written by hand.** Queries live in [`db-helpers.ts`](lib/db-helpers.ts), grouped by table, and the schema is plain SQL in [`schema.sql`](sql/schema.sql). The project began on Prisma with SQLite; the files in `prisma/` are left over from that and are not used by the app.

## Run it locally

You need Node 18.17 or later, a Supabase project and `psql`.

```bash
git clone https://github.com/UmaisNisar/TandooriTasteWebsite.git
cd TandooriTasteWebsite
npm install
```

Create `.env.local` with these variables:

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Postgres connection string, used by the admin panel |
| `SUPABASE_URL` | Supabase project URL, used by public pages and sign-in |
| `SUPABASE_ANON_KEY` | Supabase API key for those reads |
| `NEXTAUTH_SECRET` | Signs session tokens; use a long random value |
| `NEXTAUTH_URL` | `http://localhost:3000` for local work |

`SUPABASE_SERVICE_ROLE_KEY` is an alternative to the URL and anon key pair. It bypasses row-level security, so keep it on the server.

Create the tables and starter content. These commands read `DATABASE_URL` from the shell, not from `.env.local`, so export it first:

```bash
psql "$DATABASE_URL" -f sql/schema.sql
npm run seed
npm run dev      # http://localhost:3000
```

The seed script creates a first admin account with a placeholder password. Change it in [`scripts/seed.ts`](scripts/seed.ts) before you run the script. The admin panel is at `/admin`.

## Project layout

```
app/                public pages
app/(admin)/admin/  admin panel screens
app/api/admin/      admin API
app/api/content/    public content API
components/         site components
lib/                database access, auth, content helpers
sql/                schema and seed SQL
scripts/            seeding and maintenance
```

## Status and limitations

- There are no automated tests.
- This is a portfolio project, not a hardened product. Sign-in, account setup and the leftover setup tooling need a security review before it holds real customer data.
- If the database cannot be reached, public pages still load but show empty sections. The screenshot above shows the menu with no data.
- Uploaded images are written to the local disk. That works in development but does not persist on Vercel; they need object storage.
- The open or closed badge uses the server's clock, so it is wrong when the server is not in the restaurant's time zone.
- Some maintenance scripts and deployment notes still describe the old Prisma setup.
