

You are tasked with reverse-engineering and cloning a closed-source web application. Follow the attached playbook **exactly**, phase by phase. Do NOT skip any phase or checklist item.

## Target Application

## What You Must Do

1. **Open the URL** in the browser and log in with the credentials above.  
2. **Follow the playbook** attached below — start at Phase 1 (Site Audit) since Phase 0 (project setup) should be done first as boilerplate.  
3. **Audit every single page** — click every sidebar link, every button, every tab. Document everything as specified in the playbook.  
4. **Capture network requests** for every action (Phase 2).  
5. **Design the database schema and architecture** (Phase 3).  
6. **Build the entire app** page by page (Phase 4).  
7. **Deploy it** (Phase 5).  
8. **QA test every feature** against the original (Phase 6).

## Tech Stack (mandatory, do not change)

| Layer | Technology |
| :---- | :---- |
| Frontend | SvelteKit (with PWA) |
| Language | TypeScript (strict mode) |
| Backend | SvelteKit API routes / Pages Functions |
| Database | Neon PostgreSQL (via Drizzle ORM \+ `@neondatabase/serverless`) |
| Hosting | Cloudflare Pages |
| CI/CD | GitHub Actions → Cloudflare Pages |
| Repo | GitHub Private Repository |

## Environment Variables You'll Need

## Critical Rules

1. **Do NOT skip the audit.** If you start building without a complete audit, you WILL miss features and produce broken code. Take as long as you need on Phases 1 and 2\.  
2. **Run `npm run build` after building EVERY page.** If it fails, fix it before moving on.  
3. **Never use `process.env`** — use `platform.env` (Cloudflare requirement).  
4. **Never use `pg` or `postgres` npm packages** — use `@neondatabase/serverless` with `drizzle-orm/neon-http`.  
5. **Every component must handle 4 states**: loading, empty, error, success.  
6. **Extract exact CSS values** from the target site using DevTools. Do not guess colors, fonts, or spacing.  
7. **Do not use `any` type in TypeScript.** Define proper types for everything.  
8. **After EACH phase**, report what you completed and confirm ALL checklist items are done before proceeding.

## Output Structure

Create your project with this structure:

project-root/

├── audit/

│   ├── site\_map.md          ← Phase 1 output

│   ├── api\_map.md           ← Phase 2 output

│   └── architecture.md      ← Phase 3 output

├── .github/workflows/deploy.yml

├── src/

│   ├── lib/components/

│   ├── lib/server/db/

│   ├── lib/styles/

│   ├── routes/(auth)/

│   ├── routes/(app)/

│   └── routes/api/

├── static/

├── svelte.config.js

├── vite.config.ts

├── wrangler.toml

└── drizzle.config.ts

## When You're Done

Provide:

1. A summary of all pages and features built  
2. The deployed URL  
3. Any features that could not be replicated and why  
4. Instructions for the user to log in and test

---

**PLAYBOOK STARTS BELOW — FOLLOW THIS EXACTLY:**

# 🔧 Web App Reverse-Engineering Playbook

**Role**: You are an AI agent tasked with cloning a closed-source web application.  
**Goal**: Produce a fully working clone with identical UX/functionality.  
**Rule \#1**: Never move to the next phase until the current phase's checklist is 100% complete.  
**Rule \#2**: When in doubt, over-document. More detail \= fewer bugs later.  
**Rule \#3**: Every phase produces a deliverable artifact. No phase is "done" without it.

---

## Tech Stack (Non-Negotiable)

| Layer | Technology | Notes |
| :---- | :---- | :---- |
| Frontend | SvelteKit | PWA-enabled, SSR where needed |
| Language | TypeScript | Strict mode, no `any` types |
| Backend | SvelteKit API routes (Pages Functions) | `+server.ts` files, NOT a separate Workers project |
| Database | Neon PostgreSQL | Connected via connection string in env vars |
| ORM | Drizzle ORM | Type-safe, edge-compatible, works with Neon |
| Hosting | Cloudflare Pages | Via GitHub Actions CI/CD |
| Repo | GitHub Private Repository | Source of truth |

---

## PHASE 0: Pre-Flight Setup

Before touching the target site, set up your workspace.

### 0.1 — Create Project

npx \-y create-svelte@latest ./ \--template skeleton \--types typescript \--no-prettier \--no-eslint \--no-playwright \--no-vitest

npm install

### 0.2 — Install Core Dependencies

npm install drizzle-orm @neondatabase/serverless

npm install \-D drizzle-kit @sveltejs/adapter-cloudflare wrangler

npm install \-D @types/node

### 0.3 — Configure Adapter

In `svelte.config.js`:

import adapter from '@sveltejs/adapter-cloudflare';

import { vitePreprocess } from '@sveltejs/vite-plugin-svelte';

export default {

  preprocess: vitePreprocess(),

  kit: {

    adapter: adapter({

      routes: { include: \['/\*'\], exclude: \['\<all\>'\] }

    })

  }

};

### 0.4 — Create `.env` (local dev only, never commit)

DATABASE\_URL=postgresql://user:pass@ep-xxx.us-east-2.aws.neon.tech/dbname?sslmode=require

### 0.5 — Create `wrangler.toml`

name \= "app-name"

compatibility\_date \= "2024-09-23"

compatibility\_flags \= \["nodejs\_compat"\]

pages\_build\_output\_dir \= ".svelte-kit/cloudflare"

### 0.6 — PWA Setup

Install `@vite-pwa/sveltekit`:

npm install \-D @vite-pwa/sveltekit vite-plugin-pwa

Configure in `vite.config.ts` with proper manifest, icons, and service worker registration.

### 0.7 — GitHub Actions Workflow

Create `.github/workflows/deploy.yml`:

name: Deploy to Cloudflare Pages

on:

  push:

    branches: \[main\]

jobs:

  deploy:

    runs-on: ubuntu-latest

    steps:

      \- uses: actions/checkout@v4

      \- uses: actions/setup-node@v4

        with:

          node-version: 20

      \- run: npm ci

      \- run: npm run build

      \- name: Deploy

        uses: cloudflare/wrangler-action@v3

        with:

          apiToken: ${{ secrets.CLOUDFLARE\_API\_TOKEN }}

          accountId: ${{ secrets.CLOUDFLARE\_ACCOUNT\_ID }}

          command: pages deploy .svelte-kit/cloudflare \--project-name=PROJECT\_NAME

\[\!IMPORTANT\] The repo needs these GitHub secrets configured:

- `CLOUDFLARE_API_TOKEN`  
- `CLOUDFLARE_ACCOUNT_ID`  
- `DATABASE_URL`

### Phase 0 Checklist

- [ ] SvelteKit project initialized with TypeScript  
- [ ] All dependencies installed  
- [ ] Cloudflare adapter configured  
- [ ] PWA plugin configured  
- [ ] GitHub Actions workflow created  
- [ ] `wrangler.toml` created  
- [ ] `.gitignore` includes `.env`, `node_modules`, `.svelte-kit`  
- [ ] Project builds without errors (`npm run build`)

---

## PHASE 1: Full Site Audit

**Goal**: Map every page, feature, UI element, and user flow in the target app.  
**Deliverable**: `audit/site_map.md` — a complete inventory of the application.  
**Time**: Take as long as needed. Missing a feature here \= broken clone later.

### 1.1 — Navigation Mapping

1. Log into the target application  
2. Screenshot the **sidebar/navigation** in all its states (collapsed, expanded, with sub-menus open)  
3. Click **every single link** in the sidebar/navigation  
4. For each link, record:

\#\# Page: \[Page Name\]

\- \*\*URL path\*\*: /dashboard/analytics

\- \*\*Parent menu\*\*: Analytics (sidebar)

\- \*\*Screenshot\*\*: \[take one\]

\- \*\*Page type\*\*: table | form | dashboard | detail | settings | chart | calendar | kanban | other

\- \*\*Key UI elements\*\*:

  \- \[ \] Search bar

  \- \[ \] Filter dropdowns

  \- \[ \] Data table with columns: \[list them\]

  \- \[ \] Action buttons: \[list them\]

  \- \[ \] Modals/dialogs: \[list them\]

  \- \[ \] Tabs: \[list them\]

\- \*\*Interactive behaviors\*\*:

  \- \[ \] Sorting (which columns?)

  \- \[ \] Pagination (type: numbered/infinite scroll/load more)

  \- \[ \] Inline editing

  \- \[ \] Drag and drop

  \- \[ \] Real-time updates

### 1.2 — Feature Inventory

For EACH page, document every feature:

\#\#\# Feature: \[Name\]

\- \*\*Page\*\*: /path

\- \*\*Trigger\*\*: button click / page load / timer / form submit

\- \*\*User input\*\*: \[what the user provides\]

\- \*\*Expected output\*\*: \[what happens\]

\- \*\*Error states\*\*: \[what happens on failure\]

\- \*\*Permissions\*\*: \[who can use this — all users? admins only?\]

### 1.3 — User Roles & Permissions

Document:

- What roles exist (admin, user, manager, etc.)  
- What each role can see/do  
- How role-based UI differs (hidden buttons, disabled fields, different sidebar items)

### 1.4 — Authentication Flow

Document step by step:

- Login page (email/password? OAuth? Magic link?)  
- Registration flow  
- Password reset flow  
- Session management (JWT? cookies? how long?)  
- Protected routes behavior (redirect to login? 403 page?)

### 1.5 — UI Component Inventory

List every reusable component you see:

- Buttons (variants: primary, secondary, danger, etc.)  
- Form inputs (text, select, date picker, file upload, etc.)  
- Tables (features: sort, filter, paginate, select rows)  
- Cards  
- Modals/Dialogs  
- Toast notifications  
- Loading states (skeleton, spinner, progress bar)  
- Empty states  
- Error states

### 1.6 — Design System Extraction

Record:

- **Colors**: Primary, secondary, accent, background, text, border, error, success, warning  
- **Typography**: Font family, sizes (h1-h6, body, caption), weights  
- **Spacing**: Padding/margin patterns  
- **Border radius**: Values used  
- **Shadows**: Box-shadow values  
- **Breakpoints**: At what widths does the layout change?

\[\!CAUTION\] Use browser DevTools (Inspect Element) to extract **exact** CSS values. Do NOT guess colors or fonts. Copy the computed values.

### Phase 1 Checklist

- [ ] Every sidebar/nav item documented  
- [ ] Every page has a screenshot  
- [ ] Every page has a feature list  
- [ ] User roles and permissions documented  
- [ ] Auth flow documented completely  
- [ ] UI components inventoried  
- [ ] Design system values extracted from DevTools  
- [ ] Site map document (`audit/site_map.md`) is complete

---

## PHASE 2: API & Data Mapping

**Goal**: Understand every API call the app makes and the shape of all data.  
**Deliverable**: `audit/api_map.md` — complete API documentation.  
**Method**: Browser DevTools → Network tab → watch XHR/Fetch requests.

### 2.1 — Network Capture Process

For **every page** and **every action** (button click, form submit, page load):

1. Open DevTools → Network tab  
2. Clear the log  
3. Perform the action  
4. For each request, record:

\#\#\# API: \[Descriptive Name\]

\- \*\*Method\*\*: GET | POST | PUT | PATCH | DELETE

\- \*\*URL\*\*: /api/v1/users

\- \*\*Triggered by\*\*: Page load / Button click "Save"

\- \*\*Request Headers\*\* (important ones):

  \- Authorization: Bearer \<token\>

  \- Content-Type: application/json

\- \*\*Request Body\*\* (if any):

  \`\`\`json

  { "name": "string", "email": "string" }

- **Response Status**: 200  
- **Response Body** (copy a real example, redact sensitive data):  
    
  { "id": 1, "name": "John", "email": "john@example.com", "role": "admin" }  
    
- **Pagination**: { page, limit, total } or cursor-based?  
- **Error Response** (try to trigger one):  
    
  { "error": "Validation failed", "details": \[...\] }

\#\#\# 2.2 — Data Model Extraction

From all the API responses collected, build an entity list:

\`\`\`markdown

\#\#\# Entity: User

\- id: number (primary key)

\- name: string

\- email: string (unique)

\- role: enum (admin, user, manager)

\- created\_at: timestamp

\- updated\_at: timestamp

\#\#\# Relationships:

\- User has many Projects

\- Project has many Tasks

\- Task belongs to User (assignee)

### 2.3 — Authentication API

Specifically document:

- Login endpoint (request/response)  
- Token refresh endpoint  
- Logout endpoint  
- How tokens are stored (localStorage? httpOnly cookie?)  
- Token format (JWT? opaque?)

### 2.4 — File Uploads

If the app handles file uploads:

- What endpoint?  
- Multipart form data or base64?  
- File size limits?  
- Allowed file types?  
- Where are files stored? (S3? local?)

### Phase 2 Checklist

- [ ] Every API endpoint documented with method, URL, request, response  
- [ ] All data entities identified with their fields and types  
- [ ] All entity relationships mapped  
- [ ] Auth API fully documented  
- [ ] File upload mechanism documented (if applicable)  
- [ ] Pagination patterns documented  
- [ ] Error response patterns documented  
- [ ] API map document (`audit/api_map.md`) is complete

---

## PHASE 3: Architecture & Database Design

**Goal**: Design the database schema and application architecture.  
**Deliverable**: `src/lib/server/db/schema.ts` (Drizzle schema) \+ `audit/architecture.md`

### 3.1 — Database Schema (Drizzle ORM)

Convert every entity from Phase 2 into a Drizzle table:

// src/lib/server/db/schema.ts

import { pgTable, serial, text, timestamp, integer, boolean, pgEnum } from 'drizzle-orm/pg-core';

export const roleEnum \= pgEnum('role', \['admin', 'user', 'manager'\]);

export const users \= pgTable('users', {

  id: serial('id').primaryKey(),

  name: text('name').notNull(),

  email: text('email').notNull().unique(),

  passwordHash: text('password\_hash').notNull(),

  role: roleEnum('role').notNull().default('user'),

  createdAt: timestamp('created\_at').defaultNow().notNull(),

  updatedAt: timestamp('updated\_at').defaultNow().notNull(),

});

**Rules:**

- Every table MUST have a primary key  
- Every foreign key MUST have `.references(() => otherTable.id)`  
- Use `timestamp` for dates, not `text`  
- Use enums for fields with fixed options  
- Add `.notNull()` to every field that should be required  
- Add indexes on fields used in WHERE clauses or JOINs

### 3.2 — Database Connection

// src/lib/server/db/index.ts

import { neon } from '@neondatabase/serverless';

import { drizzle } from 'drizzle-orm/neon-http';

import \* as schema from './schema';

export function getDb(databaseUrl: string) {

  const sql \= neon(databaseUrl);

  return drizzle(sql, { schema });

}

### 3.3 — Drizzle Config

// drizzle.config.ts

import type { Config } from 'drizzle-kit';

export default {

  schema: './src/lib/server/db/schema.ts',

  out: './drizzle',

  dialect: 'postgresql',

  dbCredentials: {

    url: process.env.DATABASE\_URL\!,

  },

} satisfies Config;

### 3.4 — Route Architecture

Map every page to a SvelteKit route:

src/routes/

├── (auth)/                    \# Auth layout group

│   ├── login/+page.svelte

│   ├── register/+page.svelte

│   └── forgot-password/+page.svelte

├── (app)/                     \# Main app layout group (requires auth)

│   ├── \+layout.svelte         \# Sidebar \+ top bar

│   ├── \+layout.server.ts      \# Auth guard

│   ├── dashboard/+page.svelte

│   ├── users/

│   │   ├── \+page.svelte       \# List

│   │   ├── \+page.server.ts    \# Load data

│   │   ├── \[id\]/

│   │   │   ├── \+page.svelte   \# Detail

│   │   │   └── \+page.server.ts

│   └── settings/+page.svelte

├── api/                       \# API routes (Pages Functions)

│   ├── auth/

│   │   ├── login/+server.ts

│   │   ├── register/+server.ts

│   │   └── logout/+server.ts

│   └── \[resource\]/

│       └── \+server.ts

└── \+layout.svelte             \# Root layout

### 3.5 — Auth Guard Pattern

// src/routes/(app)/+layout.server.ts

import { redirect } from '@sveltejs/kit';

import type { LayoutServerLoad } from './$types';

export const load: LayoutServerLoad \= async ({ cookies, platform }) \=\> {

  const sessionToken \= cookies.get('session');

  if (\!sessionToken) throw redirect(302, '/login');

  // Validate session against DB

  const db \= getDb(platform?.env?.DATABASE\_URL);

  const session \= await db.query.sessions.findFirst({

    where: eq(sessions.token, sessionToken),

    with: { user: true }

  });

  if (\!session || session.expiresAt \< new Date()) {

    cookies.delete('session', { path: '/' });

    throw redirect(302, '/login');

  }

  return { user: session.user };

};

### 3.6 — Environment Variables in Cloudflare

Access env vars via `platform.env` in SvelteKit:

// In \+page.server.ts or \+server.ts

export const load \= async ({ platform }) \=\> {

  const dbUrl \= platform?.env?.DATABASE\_URL;

  // ...

};

In `app.d.ts`:

declare global {

  namespace App {

    interface Platform {

      env?: {

        DATABASE\_URL: string;

        // add others

      };

    }

  }

}

### Phase 3 Checklist

- [ ] Every entity has a Drizzle schema table  
- [ ] All relationships defined with proper foreign keys  
- [ ] Database connection module created  
- [ ] Drizzle config created  
- [ ] Route structure mirrors target app's navigation  
- [ ] Auth guard implemented  
- [ ] `app.d.ts` types defined for Cloudflare platform env  
- [ ] Architecture document (`audit/architecture.md`) is complete

---

## PHASE 4: Build

**Goal**: Build every page and feature, one at a time.  
**Rule**: Build in this order — shared components first, then pages.  
**Rule**: After building each page, run `npm run build` to catch errors immediately.

### 4.1 — Build Order

1\. Design system (CSS variables, global styles)

2\. Shared UI components (Button, Input, Table, Modal, etc.)

3\. Layout components (Sidebar, TopBar, AppShell)

4\. Auth pages (Login, Register, Forgot Password)

5\. Auth API routes

6\. Database migrations (npx drizzle-kit push)

7\. Dashboard / home page

8\. Each feature section (one at a time, fully complete before moving on)

9\. PWA manifest and service worker

10\. Final polish (animations, loading states, error states, empty states)

### 4.2 — Design System First

Create `src/lib/styles/variables.css` with ALL values from Phase 1.6:

:root {

  /\* Use exact values extracted from the target app \*/

  \--color-primary: \#...;

  \--color-primary-hover: \#...;

  \--color-secondary: \#...;

  \--color-bg: \#...;

  \--color-surface: \#...;

  \--color-text: \#...;

  \--color-text-muted: \#...;

  \--color-border: \#...;

  \--color-error: \#...;

  \--color-success: \#...;

  \--color-warning: \#...;

  \--font-family: 'Inter', sans-serif;

  \--font-size-xs: 0.75rem;

  \--font-size-sm: 0.875rem;

  \--font-size-md: 1rem;

  \--font-size-lg: 1.125rem;

  \--font-size-xl: 1.25rem;

  \--font-size-2xl: 1.5rem;

  \--radius-sm: 4px;

  \--radius-md: 8px;

  \--radius-lg: 12px;

  \--shadow-sm: 0 1px 2px rgba(0,0,0,0.05);

  \--shadow-md: 0 4px 6px rgba(0,0,0,0.1);

  \--shadow-lg: 0 10px 15px rgba(0,0,0,0.1);

  \--sidebar-width: 260px;

  \--topbar-height: 60px;

}

### 4.3 — Component Template

Every component MUST follow this pattern:

\<\!-- src/lib/components/Button.svelte \--\>

\<script lang="ts"\>

  export let variant: 'primary' | 'secondary' | 'danger' \= 'primary';

  export let size: 'sm' | 'md' | 'lg' \= 'md';

  export let disabled \= false;

  export let loading \= false;

  export let type: 'button' | 'submit' \= 'button';

\</script\>

\<button

  {type}

  class="btn btn-{variant} btn-{size}"

  {disabled}

  disabled={disabled || loading}

  on:click

\>

  {\#if loading}

    \<span class="spinner" /\>

  {/if}

  \<slot /\>

\</button\>

\<style\>

  /\* Component-scoped styles using CSS variables \*/

\</style\>

### 4.4 — API Route Template

Every API route MUST follow this pattern:

// src/routes/api/\[resource\]/+server.ts

import { json, error } from '@sveltejs/kit';

import type { RequestHandler } from './$types';

import { getDb } from '$lib/server/db';

export const GET: RequestHandler \= async ({ url, platform, cookies }) \=\> {

  try {

    const db \= getDb(platform?.env?.DATABASE\_URL\!);

    // ... query logic

    return json({ data: results });

  } catch (err) {

    console.error('GET /api/resource error:', err);

    throw error(500, 'Internal server error');

  }

};

export const POST: RequestHandler \= async ({ request, platform, cookies }) \=\> {

  try {

    const body \= await request.json();

    // ... validate body

    // ... insert logic

    const db \= getDb(platform?.env?.DATABASE\_URL\!);

    return json({ data: result }, { status: 201 });

  } catch (err) {

    console.error('POST /api/resource error:', err);

    throw error(500, 'Internal server error');

  }

};

### 4.5 — Page Template

Every page MUST follow this pattern:

\<\!-- src/routes/(app)/feature/+page.svelte \--\>

\<script lang="ts"\>

  import type { PageData } from './$types';

  export let data: PageData;

  // Component state

  let loading \= false;

  let error \= '';

\</script\>

\<svelte:head\>

  \<title\>Page Title | App Name\</title\>

\</svelte:head\>

\<div class="page"\>

  \<div class="page-header"\>

    \<h1\>Page Title\</h1\>

    \<\!-- Action buttons \--\>

  \</div\>

  \<div class="page-content"\>

    {\#if loading}

      \<\!-- Loading skeleton \--\>

    {:else if error}

      \<\!-- Error state \--\>

    {:else if data.items.length \=== 0}

      \<\!-- Empty state \--\>

    {:else}

      \<\!-- Content \--\>

    {/if}

  \</div\>

\</div\>

\<style\>

  /\* Page-specific styles \*/

\</style\>

### 4.6 — Validation Rules

\[\!WARNING\] After EVERY page/feature you build, run these checks before moving on:

\# 1\. Type check

npx tsc \--noEmit

\# 2\. Build check

npm run build

\# 3\. Dev server runs without errors

npm run dev

If ANY of these fail, fix the errors BEFORE moving to the next feature.

### Phase 4 Checklist

- [ ] Design system CSS created with exact values from audit  
- [ ] All shared UI components built  
- [ ] App layout (sidebar \+ topbar) built  
- [ ] Auth pages built and working  
- [ ] Auth API routes built and working  
- [ ] Database migrations applied  
- [ ] Every page from Phase 1 site map has been built  
- [ ] Every feature from Phase 1 feature inventory works  
- [ ] Every API from Phase 2 has been implemented  
- [ ] All role-based access control works  
- [ ] PWA manifest and service worker configured  
- [ ] `npm run build` passes with zero errors  
- [ ] `npx tsc --noEmit` passes with zero errors

---

## PHASE 5: Deployment

### 5.1 — Cloudflare Pages Setup

1. Create the Pages project via Wrangler:

npx wrangler pages project create PROJECT\_NAME \--production-branch main

2. Set environment variables:

npx wrangler pages secret put DATABASE\_URL \--project-name PROJECT\_NAME

### 5.2 — GitHub Setup

git init

git add .

git commit \-m "Initial commit"

gh repo create REPO\_NAME \--private \--source=. \--push

### 5.3 — Set GitHub Secrets

gh secret set CLOUDFLARE\_API\_TOKEN \--body "your-token"

gh secret set CLOUDFLARE\_ACCOUNT\_ID \--body "your-account-id"

### 5.4 — Trigger Deploy

git push origin main

\# GitHub Actions will automatically build and deploy

### 5.5 — Verify Deployment

1. Check GitHub Actions tab — workflow should be green  
2. Check Cloudflare Pages dashboard — deployment should show "Success"  
3. Open the deployed URL  
4. Test login flow  
5. Test every major feature

### Phase 5 Checklist

- [ ] Cloudflare Pages project created  
- [ ] Environment variables set on Cloudflare  
- [ ] GitHub private repo created  
- [ ] GitHub secrets configured  
- [ ] Push triggers successful build and deploy  
- [ ] Deployed site loads correctly  
- [ ] Login works on production  
- [ ] Database operations work on production

---

## PHASE 6: QA Verification

**Goal**: Verify every single page and feature works on the deployed site.  
**Rule**: Go through the ENTIRE Phase 1 site map and test each item.

### 6.1 — Verification Process

For EACH page in the site map:

\#\#\# Page: \[Name\] — \[URL\]

\- \[ \] Page loads without errors

\- \[ \] Layout matches target (compare screenshots)

\- \[ \] All data displays correctly

\- \[ \] All interactive elements work (buttons, forms, etc.)

\- \[ \] Loading states display properly

\- \[ \] Error states display properly

\- \[ \] Empty states display properly

\- \[ \] Mobile responsive

\- \[ \] Role-based visibility correct

### 6.2 — Cross-Cutting Concerns

- [ ] Auth: Login works  
- [ ] Auth: Registration works  
- [ ] Auth: Password reset works  
- [ ] Auth: Session persists across page reloads  
- [ ] Auth: Logout clears session  
- [ ] Auth: Protected routes redirect to login  
- [ ] PWA: App is installable  
- [ ] PWA: Manifest is valid  
- [ ] PWA: Service worker registers  
- [ ] Performance: Pages load in \< 3 seconds  
- [ ] No console errors on any page

### 6.3 — Fix Any Issues

If any check fails:

1. Identify the root cause  
2. Fix it locally  
3. Run `npm run build` to verify  
4. Push to GitHub  
5. Wait for deployment  
6. Re-verify the fix on production

---

## Appendix: Common Pitfalls

\[\!CAUTION\] Read these BEFORE you start building. These are the most common mistakes.

### A. Cloudflare Pages Functions Limits

- Max 100ms CPU time per request (free plan)  
- No persistent connections — use Neon's HTTP driver (`@neondatabase/serverless`), NOT `pg` or `postgres`  
- Max 1MB request/response body  
- No file system access at runtime

### B. SvelteKit on Cloudflare Gotchas

- `process.env` does NOT work — use `platform.env` instead  
- Access `platform` via `load` functions and `RequestHandler` params  
- `$env/static/private` does NOT work on Cloudflare — use `platform.env`  
- Forms with file uploads need special handling (no tmp directory)

### C. Drizzle \+ Neon Gotchas

- Use `drizzle-orm/neon-http` driver, NOT `drizzle-orm/node-postgres`  
- Connection is per-request (no persistent pool)  
- Use `drizzle-kit push` for development, `drizzle-kit generate` \+ `drizzle-kit migrate` for production

### D. TypeScript Strictness

- Enable `"strict": true` in `tsconfig.json`  
- Never use `any` — define proper types for everything  
- Use Zod or similar for runtime validation of API inputs

### E. Don't Skip States

Every data-displaying component MUST handle:

1. **Loading** state (skeleton or spinner)  
2. **Empty** state (friendly message \+ action)  
3. **Error** state (retry button)  
4. **Success** state (the actual data)

---

## Quick Reference: File Structure

project-root/

├── .github/workflows/deploy.yml

├── drizzle/                          \# Generated migrations

├── drizzle.config.ts

├── src/

│   ├── app.d.ts                      \# Cloudflare platform types

│   ├── app.html

│   ├── lib/

│   │   ├── components/               \# Shared UI components

│   │   │   ├── Button.svelte

│   │   │   ├── Input.svelte

│   │   │   ├── Modal.svelte

│   │   │   ├── Table.svelte

│   │   │   ├── Sidebar.svelte

│   │   │   └── ...

│   │   ├── server/

│   │   │   ├── db/

│   │   │   │   ├── index.ts          \# DB connection

│   │   │   │   └── schema.ts         \# Drizzle schema

│   │   │   └── auth.ts               \# Auth utilities

│   │   ├── stores/                   \# Svelte stores

│   │   ├── types/                    \# TypeScript types

│   │   ├── utils/                    \# Utility functions

│   │   └── styles/

│   │       └── variables.css         \# Design tokens

│   └── routes/

│       ├── (auth)/                   \# Public auth pages

│       ├── (app)/                    \# Protected app pages

│       └── api/                      \# API endpoints

├── static/

│   ├── favicon.ico

│   ├── manifest.json                 \# PWA manifest

│   └── icons/                        \# PWA icons

├── svelte.config.js

├── tsconfig.json

├── vite.config.ts

├── wrangler.toml

├── package.json

└── .env                              \# Local only, gitignored

