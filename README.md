# The Rise Blueprint

The Rise Blueprint (TRB–ICN) is an editorial knowledge platform for individual growth, stronger communities, and India's progress. It uses Next.js App Router, React, TypeScript, a custom responsive CSS design system, PostgreSQL, Prisma, Auth.js credentials authentication, and Zod validation.

## What is included

- Public home page, About and Courses pages, member registration and sign-in, article search and pillar filters, article detail pages, Research & Insights, approved Rise Stories, a database-backed podcast/video library, and member-only idea submissions.
- PostgreSQL-backed member and editorial accounts, articles, categories, tags, media items, story submissions, newsletter subscribers, and rate-limit buckets.
- Auth.js member and administrator sign-in, role checks on admin pages and mutation APIs, and an admin dashboard for article/media CRUD, publishing, categories, tags, story review, and subscriber status.
- Zod request validation, bcrypt password hashes, database-backed public-form/login rate limits, image signature/size checks, signed S3-compatible image uploads, SEO metadata, responsive layouts, and accessible form feedback.
- Three visibly labeled demonstration articles and starter categories in the seed script. Replace those samples with reviewed content before publishing.

## Requirements

- Node.js 20.9 or newer (Node 24 is supported).
- npm.
- PostgreSQL 14 or newer, locally or through a hosted provider.
- For production image uploads, an S3-compatible object store and a public read-only CDN/base URL.

## Local setup

1. Install dependencies:

   ```powershell
   npm install
   ```

2. Copy the environment template:

   ```powershell
   Copy-Item .env.example .env
   ```

3. Create a PostgreSQL database and update `DATABASE_URL` in `.env`. Use a dedicated application user with only the permissions the app requires. Set a unique `ADMIN_EMAIL` and a strong `ADMIN_PASSWORD` of at least 12 characters. Generate an Auth.js secret in PowerShell:

   ```powershell
   $bytes = New-Object byte[] 32
   $rng = [Security.Cryptography.RandomNumberGenerator]::Create()
   $rng.GetBytes($bytes)
   [Convert]::ToBase64String($bytes)
   ```

   Put the output in `AUTH_SECRET`. Set `AUTH_URL` and `NEXT_PUBLIC_SITE_URL` to your local origin (`http://localhost:3000`).

4. Apply migrations, generate the Prisma client, and seed the administrator and clearly marked sample content:

   ```powershell
   npm run db:deploy
   npm run db:generate
   npm run db:seed
   ```

   During schema development, use `npm run db:migrate -- --name describe_change` instead of `db:deploy`.

5. Start the development server:

   ```powershell
   npm run dev
   ```

   Visit `http://localhost:3000`; the admin sign-in is at `/admin/login`.

`npm run db:seed` is idempotent for the starter records. It creates the administrator from the environment variables only if that email is new. Change the password through an appropriate credential-rotation process before production use.

## Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string used by Prisma. |
| `AUTH_SECRET` | Yes in production | Auth.js signing/encryption secret; keep it private. |
| `AUTH_URL` | Yes in production | Canonical Auth.js application URL. |
| `AUTH_TRUST_HOST` | Hosted deployments | Set to `true` only behind a trusted reverse proxy/platform. |
| `NEXT_PUBLIC_SITE_URL` | Yes in production | Public canonical URL used in metadata and unsubscribe links. |
| `ADMIN_NAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Seed | Initial administrator details; never commit real values. |
| `S3_ENDPOINT`, `S3_BUCKET`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_PUBLIC_BASE_URL` | Production uploads | S3-compatible object-store endpoint, private write credentials, and public CDN/base URL. |

Local development image uploads are written to `public/uploads/`. Production uploads use signed S3-compatible `PUT` requests and require all `S3_*` values. Restrict write credentials to the intended bucket/prefix; configure the public URL for read-only access. The current uploader accepts JPEG, PNG, and WebP files up to 5 MB.

## Database and migrations

- Prisma schema: `prisma/schema.prisma`
- SQL migration history: `prisma/migrations/`
- Seed: `prisma/seed.mjs`
- `npm run db:generate`: generate Prisma Client.
- `npm run db:migrate -- --name <name>`: create/apply a development migration.
- `npm run db:deploy`: apply committed migrations in a deployment.
- `npm run db:seed`: create the admin and labeled demonstration articles.
- `npm run db:studio`: open Prisma Studio.

Create and review migrations in development, commit the generated SQL, and run `db:deploy` as a deployment step. Do not use `migrate dev` against production.

## Application routes

### Public pages

| Path | Purpose |
| --- | --- |
| `/` | Responsive showcase homepage with summit hero, mission, popular topics, learning links, latest articles, and newsletter form. |
| `/about` | Mission, values, and information about The Rise Blueprint. |
| `/courses` | Learning pathways linking to related articles and resources. |
| `/signup` | Create a member account to share ideas. |
| `/signin` | Sign in to submit ideas for review. |
| `/articles` | Search, pagination, category and pillar filters. |
| `/articles/:slug` | SEO-friendly published article detail and related content. |
| `/research` | Published research and insight articles. |
| `/stories` | Editorially approved story submissions. |
| `/media` | Published podcast and video listings linking to their hosted episodes. |
| `/share-story` | Member-only idea submission form; submissions stay pending until approved by an admin. |
| `/unsubscribe/:token` | Explicit confirmation flow for newsletter opt-out. |
| `/admin/login` | Administrator sign-in. |
| `/admin` | Protected overview and management links. |

### JSON API

| Method and path | Access | Purpose |
| --- | --- | --- |
| `POST /api/accounts` | Public, rate-limited | Create a member account with a hashed password. |
| `GET /api/articles?q=&pillar=&category=&page=&pageSize=` | Public | Search published articles; `pillar` is an enum and `category` is a category slug. |
| `POST /api/articles/:id/view` | Public, rate-limited | Record a same-browser-session article view for the most-read section. |
| `GET /api/media?type=PODCAST|VIDEO` | Public | List published media items, optionally filtered by format. |
| `POST /api/newsletter` | Public, rate-limited | Subscribe an email with consent; returns an unsubscribe URL for the subscriber. Duplicate addresses update the existing subscription. |
| `POST /api/newsletter/unsubscribe` | Public | Unsubscribe using the unguessable token in the URL. |
| `POST /api/stories` | Signed-in member, rate-limited | Submit an idea as multipart form data. It remains pending until approved; optional `image` must be a JPEG, PNG, or WebP under the size limit. |
| `GET /api/auth/*`, `POST /api/auth/*` | Auth.js | Credentials authentication endpoints. |
| `POST /api/admin/articles` | Admin | Create a draft or published article. |
| `PUT /api/admin/articles/:id`, `DELETE /api/admin/articles/:id` | Admin | Edit or remove an article. |
| `GET /api/admin/categories`, `POST /api/admin/categories` | Admin | List or create categories. |
| `PUT /api/admin/categories/:id`, `DELETE /api/admin/categories/:id` | Admin | Update or remove an unused category. |
| `GET /api/admin/tags`, `POST /api/admin/tags` | Admin | List or create tags. |
| `PUT /api/admin/tags/:id`, `DELETE /api/admin/tags/:id` | Admin | Update or remove a tag. |
| `POST /api/admin/uploads` | Admin | Upload an article image using the configured storage backend. |
| `POST /api/admin/media` | Admin | Create a podcast or video listing. |
| `PUT /api/admin/media/:id`, `DELETE /api/admin/media/:id` | Admin | Update or remove a media listing. |
| `PATCH /api/admin/stories/:id` | Admin | Approve or reject a submission. |
| `DELETE /api/admin/stories/:id` | Admin | Delete a story submission. |
| `GET /api/admin/newsletter` | Admin | List subscribers and their status. |
| `PATCH /api/admin/newsletter/:id` | Admin | Update subscription status. |

Mutation APIs return JSON errors with appropriate 4xx/5xx status codes. Public form rate limits are stored in PostgreSQL so they work across application instances; deploy behind a trusted proxy that supplies a sanitized client IP header.

## Authentication and security notes

- Member and administrator credentials are verified using bcrypt hashes. Passwords are never stored in plaintext.
- Admin routes and APIs require the Auth.js session role `ADMIN`. The seed script creates the initial administrator.
- Keep `.env` and all production secrets out of source control. Rotate the initial seeded password before inviting other operators.
- Do not expose the database directly to the internet. Use TLS database connections and a least-privilege application role.
- Story content is private to the editorial dashboard until approved. Only approved stories are displayed publicly.
- Member accounts can submit ideas immediately; each submission remains private until an administrator approves it.
- Rate-limit buckets use hashed request identifiers and expire logically after their configured window. Periodically remove old expired rows as part of database maintenance.
- Production uploads require S3-compatible storage, HTTPS endpoints, scoped write credentials, and a public read-only CDN URL.
- Newsletter subscriptions are stored and can be unsubscribed, but this application does not send campaign or confirmation emails. The subscribe response displays a subscriber-specific unsubscribe link; connect an email provider before launching a mailing program.

## Validation and tests

```powershell
npm run lint
npx tsc --noEmit
npx prisma validate
npm run build
```

For `prisma validate` and the production build, ensure the environment variables are set. A live PostgreSQL server is required to exercise migrations, seed data, article CRUD, public form submissions, and moderation end to end.

## Deployment

1. Provision PostgreSQL and S3-compatible object storage.
2. Configure all production variables in the hosting provider; use a strong unique `AUTH_SECRET`, TLS `DATABASE_URL`, canonical HTTPS URLs, trusted-host configuration, and restricted S3 credentials.
3. Run `npm ci`, `npm run db:generate`, and `npm run db:deploy`.
4. Create the initial admin using `ADMIN_EMAIL`, `ADMIN_NAME`, and `ADMIN_PASSWORD`, then run `npm run db:seed` as a one-time controlled setup step. Do not run seeding as an unrestricted public request.
5. Build with `npm run build` and serve with `npm start`, or use the provider's standard Next.js deployment.
6. Configure monitoring, database backups, log retention, email delivery, and a content approval process before public launch.

## Editorial content

The seed posts are explicitly labeled `[DEMO]` and do not claim to be real research, testimonials, or measured outcomes. Replace or delete them before launch. The site does not fabricate popularity numbers; article popularity is derived from recorded visits.
