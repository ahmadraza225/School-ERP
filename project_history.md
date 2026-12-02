# Project History — Kid School System Fee ERP

> Archive of the full Claude Code session for the `School-ERP` repository.
> Source: the session transcript `~/.claude/projects/-home-user-School-ERP/a44fbc96-2270-592a-b71c-86fb86b84d8e.jsonl`
> (one file, 17 Nov 2026 → 2 Dec 2026, **no context compactions**), git history, and the session scratchpad.
>
> **Real timeline:** the request described a 3–4 month history. The transcript and git log show the actual
> span is **about two weeks** (2026‑11‑17 to 2026‑12‑02). This document covers all of it.

## Table of Contents
1. [Project at a glance](#1-project-at-a-glance)
2. [Phase 1 — Discovery & research (17 Nov)](#2-phase-1--discovery--research-17-nov)
3. [Phase 2 — Requirements & clarifications (17 Nov)](#3-phase-2--requirements--clarifications-17-nov)
4. [Phase 3 — Build v1: database & fee logic (17 Nov)](#4-phase-3--build-v1-database--fee-logic-17-nov)
5. [Phase 4 — Build v1: web app (17 Nov)](#5-phase-4--build-v1-web-app-17-nov)
6. [Phase 5 — End-to-end testing (17 Nov)](#6-phase-5--end-to-end-testing-17-nov)
7. [Phase 6 — Cloud deployment: Supabase + Netlify (20 Nov)](#7-phase-6--cloud-deployment-supabase--netlify-20-nov)
8. [Phase 7 — Pivot to running locally on a Mac (21 Nov)](#8-phase-7--pivot-to-running-locally-on-a-mac-21-nov)
9. [Phase 8 — User acceptance testing & the "Loading…" hang (21–22 Nov)](#9-phase-8--user-acceptance-testing--the-loading-hang-2122-nov)
10. [Final architecture reference](#10-final-architecture-reference)
11. [Bugs & fixes log](#11-bugs--fixes-log)
12. [Decisions & trade-offs log](#12-decisions--trade-offs-log)
13. [Open items, TODOs & technical debt](#13-open-items-todos--technical-debt)
14. [Deliverables index](#14-deliverables-index)
15. [Commit history](#15-commit-history)

---

## 1. Project at a glance

| Item | Value |
|---|---|
| School | Kid School System, 2 campuses: **Kid School System Boys Branch** and **Kid School System Girls Branch**. The names are labels only; students are mixed in both. |
| Size | ~1,000 students, 40–50 faculty; records were on paper |
| Users | Owner, Principal, Accountants (5–6 devices, Chrome only, no mobile apps) |
| Scope v1 | Fee collection & management, including the fee challan. Everything else later. |
| Stack | React 19 + TypeScript + Vite (frontend), Supabase (Postgres + Auth + Row Level Security) |
| Hosting | First Netlify (20 Nov), then **local on the user's Mac** (21 Nov) with the cloud Supabase database |
| Repo / branch | `ahmadraza225/School-ERP`, branch `claude/admiring-mccarthy-thuc6h` (no PR created) |
| Status at end | Live on the Mac, signed in as Owner; user ran acceptance tests and confirmed it works (22 Nov) |

---

## 2. Phase 1 — Discovery & research (17 Nov)

**User goal (verbatim intent):** build something like `https://ourschoolsoftware.com/tour/` for their school.
Constraints stated up front:
- No Android/iOS apps. Everything in Chrome, coordinating 5–6 devices at most.
- "We do not want something off the shelf that is legacy software. Nothing too complicated, definitely nothing too sophisticated."
- The school is moving **from paper**, so a big jump in complexity would be a problem.
- Do due diligence first, then ask questions.

**What was done:**
- A web-fetch sub-agent read the tour page (captions only) plus the vendor's `/features/` index and the fee, exam and WhatsApp feature pages.
- Repo inspection: the repository was **empty** (branch had no commits).

**Research findings (vendor marketing, unverified):** about 22 modules, cloud-based, Pakistan market:
- **Fees:** one-click monthly vouchers; 1, 2 or 3 per page; family vouchers; thermal slips; late fee with "pay without fine"; discounts and scholarships; parent wallet; defaulters with SMS; JazzCash, Easypaisa and Kuickpay.
- **Attendance:** biometric, face or QR, with WhatsApp absence alerts.
- **Exams:** date sheets, admit cards, marks entry by subject teacher, grading, positions, tabulation, marksheets, AI remarks.
- **Other modules:** tests, WhatsApp/SMS with a bot, parent/teacher/student portals, homework diary, admissions, ID cards and certificates, payroll/HR, accounts, transport (live map), library, hostel, timetable and substitutions, question papers, multi-campus, website, POS, AI assistant, backups and roles.

**Recommendation given:** don't replicate all 22 modules. Build a simple Chrome web app on one central
database, starting with **Students, Fees, Attendance, Exams, Printing**. Ten questions were asked (users,
modules, hosting, fee structure, results, messaging, size, language, campuses, maintenance), plus a request
for photos of the paper forms.

---

## 3. Phase 2 — Requirements & clarifications (17 Nov)

### Round 1 answers (user)
1. Users: principal, school owner, accountants.
2. Modules: **fee collection and management (fee bill challan included)**; everything else later.
3. Hosting: office PCs are on during school days, but data must also be reachable on holidays. Fine with **Supabase** or another cloud database.
4. Fees: monthly, per class, sibling discounts, late fines.
5. No report cards for now.
6. No WhatsApp/SMS.
7. 1,000 students and 40–50 faculty, all on paper. They will be converted to `.xlsx`/`.csv` and uploaded.
8. English only. Urdu possibly later.
9. Two campuses (names above).
10. Maintenance: "I will maintain from you."

### Plan proposed
- Supabase (database, auth, backups) plus free static hosting (Vercel/Netlify).
- Roles: owner (all, both campuses), principal (all but settings), accountant (collect and print).
- Every student belongs to one campus; every screen can be filtered by campus or show both combined.
- v1 modules: students/families + Excel import; fee structure per class, sibling discount and late fine;
  one-click monthly challans (bank/school/parent copies); collection with full or partial payment and
  receipts; defaulters, daily collection and monthly summary.
- Nine fee questions asked (fee heads, sibling rule, fine rule, arrears, payment place, layout, family challan, per-campus fees, class list) and a suggested Excel column layout.

### Round 2 answers (user)
1. **Monthly tuition fee only** for now.
2. Sibling discount: **set aside**.
3. Late fine **Rs. 200 per day** after the due date.
4. **Unpaid balances carry over** to the next bill.
5. Payment **at the counter only** (bank formats or APIs later).
6. Challan layout: like the vendor's tour page.
7. **No family challan.**
8. Same fee for a class in both campuses.
9. Classes include **"First Year (11th)" and "Second Year (12th)"**.
- Requested: double-check the answers, ask instead of taking risks, and **flag anything that would be costly to change later**, since requirements may change (e.g. family challans).

### Clarification round (assistant asked 8 questions and listed what is costly to change)
**Easy to change later** (designed in from the start): family challans, sibling discounts, more fee heads,
bank challans, Urdu, more roles, other modules.

**Costly to change later:**
1. The choice of Supabase as the database (a migration project).
2. "One school, two campuses" (splitting into separate businesses is significant).
3. Rewriting money rules for challans already paid.
4. **Admission number as the permanent unique ID** across both campuses.

### Round 3 answers (user), with a sample challan image (vendor's 3-copy design)
1. Due date: "yes", taken as **due on the 10th, fine from the 11th** (made configurable).
2. **Maximum fine Rs 2,000.**
3. Fine on arrears **keeps growing** and is carried into next month's bill.
4. **Only the owner can waive** fines (not accountants, not the principal).
5. **No partial payments.**
6. Uploaded a challan image; **2 copies for now**.
7. **Classes only for now; sections later.**
8. Mid-month joins and leavers: set aside.
- "All good to go, let's do it."

**Interpretation chosen (flagged to the user afterwards):** the Rs 2,000 cap applies **per unpaid month (per
due)**, so a student two months behind can have up to Rs 4,000 in fines. Changing it to a per-student cap is one function.

---

## 4. Phase 3 — Build v1: database & fee logic (17 Nov)

**Key design decision:** all money logic (fines, carry-forward, payment) lives in **Postgres functions** in
`supabase/schema.sql`, so every PC computes identical amounts and accountants can't bypass rules from the browser.

### Data model (`supabase/schema.sql`)
| Table | Purpose / notable columns |
|---|---|
| `settings` (single row, `id=1`) | `school_name`, `due_day` (default 10, 1–28), `fine_per_day` (200), `max_fine` (2000), `voucher_notice` |
| `campuses` | seeded: Boys Branch, Girls Branch; `address`, `phone` (printed on challans) |
| `classes` | `name` unique, `sort_order`, `monthly_fee`; seeded Playgroup, Nursery, Prep, Class 1–10, First Year (11th), Second Year (12th) |
| `profiles` | one per auth user; `role ∈ owner/principal/accountant/pending`; created by trigger `on_auth_user_created` as `pending` |
| `students` | `admission_no` **unique** (permanent ID), name, father, phone, CNIC, `campus_id`, `class_id`, `family_code` (reserved for family challans), `monthly_fee_override` (null = class fee), `status active/left`, notes |
| `dues` | **one row per student × month × head** (`unique(student_id, month, head)`), `head` default `tuition` (reserved for more fee heads), `amount`, `due_date`, `fine_waived`, `payment_id` (null = unpaid), `fine_charged` (frozen at payment) |
| `challans` | printed voucher record, `challan_no` = `YYMM-<student id padded to 5>` (e.g. `2611-00042`), `unique(student_id, month)` |
| `challan_lines` | frozen snapshot of the lines printed on a challan |
| `payments` | receipt; `fees_total`, `fine_total`, `total`, `collected_by`, `voided`, `void_reason`; receipt shown as `R-000001` |
| `fine_waivers` | audit log of owner waivers (due, amount, reason, who, when) |

### Functions (the single source of truth)
- `calc_fine(due_date, as_of, waived)`: `max(0, min(max_fine, fine_per_day × days_late) − waived)`.
- `student_outstanding(student_id, as_of)`: unpaid dues with the live fine.
- `generate_challans(month, campus_id?, due_date?)`: for each **active** student without a challan that month, inserts
  the tuition due (class fee or override) and a challan whose lines are all unpaid dues up to that month. Earlier months
  are labelled "Previous dues – Mon YYYY", plus one line "Late fine on previous dues", computed **as of the new due date**.
  **Idempotent**: running it twice creates 0 new challans.
- `collect_payment(student_id, paid_on)`: **full payment only**. Locks the unpaid dues (`for update`), sums fees and live
  fines, inserts the payment and stamps `payment_id` + `fine_charged` on every due. Only owner/principal may use a date other than today.
- `void_payment(payment_id, reason)`: **owner only**. Marks the payment voided and makes its dues unpaid again.
- `waive_fine(due_id, amount, reason)`: **owner only**. Adds to `fine_waived` and logs it.
- `defaulters(campus_id?, as_of)`: students with unpaid dues past the due date, with months, fees, fine and total.
- Helpers `my_role()` and `is_staff()` (security definer).

### Row Level Security
- All tables: `select` only for staff (`is_staff()`).
- `students`: any staff can write. `classes`, `campuses`: owner and principal. `settings`: owner only.
- `profiles`: originally visible only to self or owner; **changed during the build** to `id = auth.uid() or is_staff()` so receipts and the payments report can show collector names. Only the owner can update roles.
- `dues`, `challans` and `payments` have **no direct write policies**; they change only through the functions.

### Verification (local Postgres 16 with a stub `auth` schema)
- First load failed: `ERROR: relation "profiles" does not exist`. Root cause: psql (running as the `postgres`
  user) couldn't read the files in the scratchpad (`Permission denied`), so a partial run left the database half-built.
  **Fix:** copied the SQL to a world-readable `/tmp/pgt/` and recreated the database.
- Test scenario (fee Rs 3,000, as of 17 Nov):
  - An accountant back-dating a payment → `Only the owner or principal can record a payment for another date` ✅
  - Owner pays Oct on 13 Oct → fees 3000 + fine 600 (3 days) = **3600** ✅
  - Second `generate_challans` for Oct → **0** ✅
  - Nov challan for the unpaid student: Previous dues Oct 3000, Monthly Nov 3000, Late fine 2000 (capped) ✅
  - Defaulters as of 20 Nov: 10,000 for the 2-month student ✅
  - Waive 500, then collect on 17 Nov: fees 6000, fine 1500 (Oct) + 1400 (Nov, 7 days) = 2900 → **8900** ✅

---

## 5. Phase 4 — Build v1: web app (17 Nov)

**Scaffold:** `npm create vite@latest app -- --template react-ts`, with dependencies `react-router-dom`,
`@supabase/supabase-js`, `qrcode`, `xlsx` (SheetJS **0.20.3 from cdn.sheetjs.com**, because the npm `xlsx` 0.18.5 is
outdated and has known vulnerabilities) and `@types/qrcode`. Plain CSS (no Tailwind) to keep maintenance simple.

### Source layout (`app/src`)
| File | Role |
|---|---|
| `lib/supabase.ts` | client and `check()` helper that throws Supabase error messages (later: key validation, see Phase 6) |
| `lib/auth.tsx` | `AuthProvider` (session + profile), `useAuth`, `useRole` (later: timeout and `resetLogin`, see Phase 8) |
| `lib/data.ts` | `useLoad` hook, `loadLookups` (settings, campuses, classes), `fetchAll` (pages through the 1000-row Supabase limit) |
| `lib/format.ts` | `rs()`, `monthLabel()`, `dmy()`, `today()`, `thisMonth()` |
| `lib/types.ts` | TypeScript types for every table |
| `lib/vouchers.ts` | loads lines, students and 12-month due history in batches of 200 for printing |
| `lib/csv.ts` | `downloadXlsx()` export |
| `components/ChallanVoucher.tsx` | the challan: **2 copies (SCHOOL COPY purple, PARENT COPY green)** on A4 landscape; school/campus header, "FEE VOUCHER · MON YYYY", No., "PAYABLE BY dd/mm/yyyy" total, "After due date + Rs 200/day (max Rs 2,000 per month)", student, admission no, father, class, line table, total bar, 12-month paid/unpaid history strip, QR code of the challan no, notice, signature and stamp lines |
| `components/Receipt.tsx` | receipt with month, fee and fine lines, totals, collector, VOID badge |
| `components/CampusSelect.tsx` | campus filter and `Err` message component |
| `pages/Login.tsx` | email + password sign-in |
| `pages/Dashboard.tsx` | collected today (count), collected this month, defaulters, outstanding with fines, active students; campus filter |
| `pages/Students.tsx`, `StudentForm.tsx` | list with search and filters (campus/class/status); add/edit; special fee marked `*` |
| `pages/ImportStudents.tsx` | `.xlsx/.xls/.csv` import; flexible header matching; campus "Boys"/"Girls"; class "5"/"Class 5"/"First Year"/"11"; per-row problem report; **upsert on `admission_no`** in batches of 500 |
| `pages/Classes.tsx` | edit class names, order and fees (owner/principal); new fees apply only to future challans |
| `pages/GenerateChallans.tsx` | month, campus and due date (defaults to the `due_day` setting); confirm dialog |
| `pages/Challans.tsx` | list by month/campus/class/search; print one or all |
| `pages/CollectFee.tsx` | search by challan no (`YYMM-NNNNN` → student id), admission no, name, father or phone; outstanding table with live fine; owner **Waive fine**; owner/principal payment date; full-payment **Receive**; receipt |
| `pages/Defaulters.tsx` | campus/class/as-of filters, totals, print, Excel export |
| `pages/Payments.tsx` | date range, campus, show voided, totals and per-staff totals, receipt reprint, owner **Void**, Excel export |
| `pages/Settings.tsx` | owner only: school and fee rules, campus address and phone, user roles |
| `App.tsx` | routes and role-gated menu (Classes for owner/principal, Settings for owner); "Setup needed" and "Waiting for access" screens |

### Build-time issues fixed
- **Class matching bug in import** (found in review before testing): `norm()` stripped the parentheses before the
  `\(.*\)` regex ran, so "First Year (11th)" could never match "First Year" or "11". Rewritten to compare against the
  full name, the name without the parenthesised part, and the inner text with and without "th".
- **Search injection:** user text went into a PostgREST `.or()` filter. Characters `, ( ) % *` are now stripped.
- **TypeScript error in `fetchAll`:** Supabase's inferred join type (`students: {campus_id}[]`) didn't match `PayRow`.
  The `fetchAll` signature now accepts `data: any` and casts to `T[]`.

---

## 6. Phase 5 — End-to-end testing (17 Nov)

- `dockerd` was started by hand, then a local Supabase stack was started with `npx supabase@2 start`, excluding studio, imgproxy, storage, edge runtime, logflare, vector, supavisor, realtime, mailpit and meta.
- Loaded the schema; created `owner@test.local` and `acct@test.local` through the Auth admin API; set roles and fees (`2000 + sort_order × 200`).
- Built a dummy `students.xlsx`: 10 valid rows covering class spellings like "Playgroup", "1", "Class 5", "First Year" and "Second Year (12th)", one special fee, and **one bad row** with no admission number and "Class 99".
- A Playwright script ran the whole flow as the owner, then as the accountant:
  - Import: "10 rows ready, 1 rows with problems"; row 12 flagged ✅
  - Generate Oct: 10, then Nov: 10 ✅
  - Collect for 1001 on 17 Nov: Oct 2200 + fine 2000, Nov 2200 + fine 1400 = **7,800**. Waive 2,000 → **5,800** ✅
  - Receipt R-000001 printed ✅; 10 challans rendered and saved as a 10-page A4 landscape PDF ✅
  - Accountant: no Classes/Settings in the menu, no Waive link, no date picker ✅
  - No console or page errors ✅
- Repo docs: root `README.md` (features, roles, Supabase and Netlify setup, monthly routine, notes), root `.gitignore`,
  `app/.env.example`. SPA routing support: `app/public/_redirects` and `app/vercel.json`. Removed the Vite boilerplate `app/README.md`.
- **Commit `ad1a38c`** pushed. The sample challan PDF was sent to the user.

### Caveats raised with the user at hand-off
1. The Rs 2,000 cap is **per month**, not per student.
2. The due day is assumed to be the 10th (configurable).
3. A printed challan shows the amount as of printing; the counter computes the live fine, so the amount collected can be higher.
4. Supabase's free tier **pauses after about a week idle** and has no self-service backups. The Pro plan is about $25/month.
- **Costly to change later:** the database choice, one school with two campuses, rewriting paid fees, admission numbers that can't repeat across campuses.

---

## 7. Phase 6 — Cloud deployment: Supabase + Netlify (20 Nov)

The user asked for step-by-step run instructions, where the project stands, and what it can do. The answer: a
stage table, a capabilities list, and setup steps in Part A (Supabase), Part B (Netlify) and Part C (first use, adding staff).

| # | User report | Root cause | Fix |
|---|---|---|---|
| 1 | Supabase "API Keys" page shows a publishable key, a secret key and a legacy notice. "These?" | The new Supabase UI renamed "anon public" to **Publishable key** | Use `sb_publishable_…` as `VITE_SUPABASE_ANON_KEY`. **Never use `sb_secret_…`.** The Project URL is under **Connect** or **Project Settings → Data API** |
| 2 | Netlify: "no add new site option" (was on the Domains page) | Wrong page | Go to **Apps → Add new → Import an existing project → GitHub** |
| 3 | Netlify "How should School-ERP be built? We couldn't find a framework…" | The app lives in the `app/` subfolder | Added root **`netlify.toml`** (`base = "app"`, `command = "npm run build"`, `publish = "dist"`, SPA redirect `/* → /index.html 200`). Told the user to use **Configure manually**, not "Set up with an agent". **Commit `fd64740`** |
| 4 | Sign-in error: `Failed to execute 'fetch' on 'Window': Failed to read the 'headers' property from 'RequestInit': String contains non ISO-8859-1 code point.` | A non-ASCII character in the key header, most likely the **truncated key with "…"** copied from the screen, or a stray space or quote | User told to re-copy with the copy button and **Trigger deploy**. The app now trims spaces and quotes and checks that the URL starts with `https://` and both values are ASCII. A bad value shows a "Setup needed" screen saying which variable is wrong. **Commit `a735a43`** |
| 5 | The new deploy showed a clean login (user thought "dont see anything") | Expected: everything is behind sign-in | Explained the three outcomes (Dashboard / "Waiting for access" / "Invalid login credentials") and the owner SQL. Netlify "Private" site → **Make public** for other PCs (data still protected by Supabase login) |
| 6 | Sign-in error: `Invalid path specified in request URL` | `VITE_SUPABASE_URL` had a path appended, e.g. `/rest/v1/` | The app now keeps only the **origin** (`new URL(raw).origin`). **Commit `6c501dc`** |
| 7 | The Dashboard loaded: "all done what to do next" | Working | Sent **`Student-Import-Template.xlsx`** (3 sample rows: Boys/Nursery, Girls/Class 5, Boys/First Year (11th) with fee 2500). Gave an 8-step test plan, including "ask for a dummy-data cleanup query before going live" |

Netlify site: `school-erp-kgcy.netlify.app` (private), deploying from branch `claude/admiring-mccarthy-thuc6h`.
Note: during this phase the container was recycled, and `npm run build` first failed with
`TS2688: Cannot find type definition file for 'vite/client'` / `'node'` because `node_modules` was missing. `npm ci` fixed it.

---

## 8. Phase 7 — Pivot to running locally on a Mac (21 Nov)

**User request:** "running out of credits on Netlify… run this locally on my mac… tell me all the steps."

**Decision:** keep the **cloud Supabase** database (free, already configured, reachable during holidays) and move only
the frontend to the Mac. This avoids running a local Postgres or Docker on the Mac and loses no data.

**Added `start-mac.command`** (repo root, executable). **Commit `43f9521`**. It:
1. Checks for `npm`, and points to nodejs.org LTS if it's missing.
2. **First run:** prompts for the Supabase URL and publishable key and writes `app/.env`.
3. Runs `npm install` if `node_modules` is missing, then `npm run build`.
4. Prints `http://localhost:5173` and the LAN address (`ipconfig getifaddr en0/en1`) for other office PCs.
5. Opens the browser and runs `npx vite preview --host --port 5173 --strictPort`. Closing the window stops it.

The README gained a "Running on a Mac (no Netlify needed)" section. The script was syntax-checked with `bash -n`
but **never executed on macOS** from the session.

**Instructions given:**
- Stop Netlify builds (Project configuration → Build & deploy → Stop builds) or delete the site.
- Install Node LTS; download the ZIP of the branch; right-click → Open the first time (Gatekeeper) or `bash start-mac.command`.
- To update: re-download the ZIP and copy the hidden `.env` (Cmd+Shift+. in Finder).

---

## 9. Phase 8 — User acceptance testing & the "Loading…" hang (21–22 Nov)

- The user opened `localhost:5173` successfully and received a **7-part UAT checklist**: settings; classes; import with a deliberate bad row and special fee; generate Oct then Nov, regenerate gives 0, print; collect with a waive of 500 and a receipt; reports, exports and void; accountant role restrictions. Expected values were included, e.g. Nov fine 11 days × 200 = 2,200, capped at 2,000.
- The user's Dashboard showed **Rs 2,100 collected in Nov, 2 defaulters, Rs 5,800 outstanding, 3 active students**, then asked where Defaulters, Payments and Void were.
  - Answer: they are separate pages in the sidebar. **Payments Report defaults to today only**; change "From" to the 1st of the month to see earlier receipts.
- **Bug: the app stuck on "Loading…" after several refreshes.**
  - Root cause, most likely one of: (a) the free Supabase project paused or was briefly unreachable, or (b) a stuck
    saved session or token refresh. In both cases `supabase.auth.getSession()` never settled and there was no `.catch`, so `loading` stayed true forever.
  - **Fix (commit `ed28a0f`):** `lib/auth.tsx` wraps `getSession` and the profile query in a **15-second timeout**
    (`withTimeout`) and catches errors into `error` state. `App.tsx` shows **"Can't reach the database"** with an explanation
    (restore a paused Supabase project, check the internet), a **Retry** button, and **Sign in again** (`resetLogin()` clears `sb-*` localStorage keys and reloads).
    The build was verified, but **the timeout path was not exercised** against an unreachable database.
  - Immediate workaround given: restore the project in Supabase, clear the site data for localhost (or use Incognito), sign in again.
  - User: "all good now". Explained that the exact cause couldn't be confirmed because both remedies were applied together.
    Advice: open the app at least weekly, or use Supabase Pro (~$25/month) for no pausing and daily backups.

---

## 10. Final architecture reference

```
Chrome (Mac, or other PCs on the LAN via http://<mac-ip>:5173)
   │  React SPA (app/, built by Vite, served by "vite preview")
   ▼
Supabase (cloud): Auth (email+password) · PostgREST · Postgres
   └─ schema.sql: tables + RLS + fee functions (calc_fine, generate_challans,
      collect_payment, void_payment, waive_fine, defaulters, student_outstanding)
```

### Repository layout
| Path | Purpose |
|---|---|
| `supabase/schema.sql` | entire database: run once in the Supabase SQL Editor (idempotent-ish: `if not exists`, `create or replace`, `on conflict do nothing`) |
| `app/` | React + Vite app (`npm run build` → `app/dist`) |
| `app/.env` (not committed) | `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` (the publishable key) |
| `app/.env.example` | template for the above |
| `start-mac.command` | one-click Mac launcher |
| `netlify.toml`, `app/public/_redirects`, `app/vercel.json` | hosting configs (Netlify / Vercel SPA routing) |
| `README.md` | setup, roles, monthly routine, Mac instructions |

### Key commands & SQL
```bash
# Mac (normal use)
./start-mac.command            # or right-click → Open; or: bash start-mac.command
# Developer
cd app && cp .env.example .env && npm install && npm run dev
npm run build                  # tsc -b && vite build
```
```sql
-- make the first owner (after creating the user in Supabase Auth, "Auto Confirm" ticked)
update profiles set role = 'owner', full_name = 'Owner' where email = '<owner email>';
```

### Roles matrix
| Action | Owner | Principal | Accountant |
|---|---|---|---|
| Students add/edit/import, generate/print challans, collect fee, reports | ✅ | ✅ | ✅ |
| Payment dated other than today | ✅ | ✅ | ❌ |
| Classes & fees, campuses | ✅ | ✅ | ❌ |
| Settings, user roles, waive fine, void payment | ✅ | ❌ | ❌ |
| New login with role `pending` | sees "Waiting for access" only | | |

### Fee rules as implemented
- Monthly tuition per class (same for both campuses); optional per-student override.
- Due date = `due_day` of the month (default 10th); fine = Rs `fine_per_day` (200) per day late, capped at `max_fine` (2000) **per month's due**, minus waivers. It keeps growing on every unpaid month until paid.
- Unpaid months roll onto every new challan as "Previous dues" plus "Late fine on previous dues".
- Full payment only. It settles **all** outstanding dues and freezes `fine_charged`.
- Challan numbers `YYMM-NNNNN` (student id), receipts `R-NNNNNN` (payment id).

---

## 11. Bugs & fixes log

| # | Date | Symptom (exact message where it mattered) | Root cause | Fix / commit |
|---|---|---|---|---|
| 1 | 17 Nov | `ERROR: relation "profiles" does not exist` while loading the schema locally | psql as `postgres` couldn't read scratchpad files → partial load | Copied SQL to readable dir, fresh DB (test env only) |
| 2 | 17 Nov | Import couldn't match "First Year (11th)" | `norm()` removed parens before the paren-stripping regex | Rewrote `findClass` (pre-commit) |
| 3 | 17 Nov | Search text could break PostgREST `.or()` filter | Unescaped `, ( ) % *` | Strip those characters (pre-commit) |
| 4 | 17 Nov | TS error assigning Supabase join type to `PayRow[]` | Inferred types make embedded relations arrays | Loosened `fetchAll` typing (pre-commit) |
| 5 | 20 Nov | Netlify couldn't detect the build | App in `app/` subfolder | `netlify.toml` — `fd64740` |
| 6 | 20 Nov | `String contains non ISO-8859-1 code point` | Non-ASCII char (likely "…") in key | Re-copy key; app-side validation — `a735a43` |
| 7 | 20 Nov | `TS2688: Cannot find type definition file for 'vite/client'` | Fresh container, no node_modules | `npm ci` (environment only) |
| 8 | 20 Nov | `Invalid path specified in request URL` | URL env var included a path (e.g. `/rest/v1/`) | Use URL origin only — `6c501dc` |
| 9 | 22 Nov | Stuck forever on "Loading…" | getSession/profile never resolved (paused Supabase or stuck token), no timeout/catch | 15 s timeout + error screen + Retry / Sign in again — `ed28a0f` |

---

## 12. Decisions & trade-offs log

| Decision | Why | Alternatives rejected |
|---|---|---|
| Build only the fee module first | Paper→ERP shift must be gentle; user prioritised fees | Replicating all ~22 vendor modules |
| Supabase (Postgres + Auth + RLS) | Cloud access on holidays, free tier fits 1,000 students, exportable, no server to run | Office-PC-only LAN server (no holiday access); custom backend |
| Money logic in SQL functions | One source of truth for all PCs; enforces roles & full-payment server-side | Calculating fines in the browser |
| `dues` table (per student/month/head) + snapshot `challan_lines` | Arrears carry forward naturally; each month keeps its own growing fine; reprints stay stable; `head` allows more fee types later | Storing only challan totals |
| Fine cap per month | Simplest reading of "max fine 2000" per challan | Per-student cap (flagged; one-function change) |
| `family_code` column reserved | Family challans expected later | Separate families table now |
| Admission number = unique permanent ID | Matches paper records, used for import upsert | Campus-prefixed IDs (offered if numbers collide) |
| 2 copies per A4 landscape (school + parent) | Counter payment only; user asked for 2 | Vendor's 3-copy bank/school/parent |
| QR code instead of a barcode | No bank integration yet; QR encodes the challan no | Barcode |
| SheetJS from cdn.sheetjs.com 0.20.3 | npm `xlsx` 0.18.5 is outdated with known vulnerabilities | npm `xlsx`, CSV-only import |
| Plain CSS, no UI framework | Easier for a non-developer maintainer | Tailwind / component libraries |
| Netlify → local Mac (frontend only), Supabase kept | Netlify credits running out; keeps data and holiday access | Local Postgres/Docker on the Mac |
| `vite preview --host` | Lets other office PCs on the LAN use the Mac | Mac-only access |

---

## 13. Open items, TODOs & technical debt

- **Confirm the fine-cap interpretation** (per month vs per student). Not explicitly confirmed by the user.
- **Dummy-data cleanup SQL before go-live**: promised on request, **not yet provided**.
- Real student import (about 1,000 rows), including whether admission numbers collide across campuses.
- Deferred features: sections, sibling discounts, family challans, more fee heads (admission/annual/exam), bank challan formats / online payment, Urdu, mid-month joins and leavers, staff/payroll, attendance and the other modules.
- Partial payments are deliberately unsupported.
- A printed challan doesn't show "PAID" if it is reprinted after payment (the fee-history strip does show it).
- Reprinting after a payment shows the original snapshot lines.
- Users must be created in the Supabase dashboard; there is no in-app invite (needs a service key or Edge Function).
- **Backups:** the Supabase free tier has no self-service backups, and the project pauses after ~1 week idle. Consider Pro (~5/month) or regular Excel exports.
- `start-mac.command` has never been run on macOS from the session (only `bash -n`); the user did get it running.
- The 15 s timeout / error screen was never exercised against an unreachable database.
- No automated test suite is committed: the SQL and Playwright tests were ad-hoc scripts in the scratchpad (now lost).
- Netlify site `school-erp-kgcy.netlify.app` may still exist; the user was advised to stop builds or delete it.
- The work is on branch `claude/admiring-mccarthy-thuc6h`; there is no PR and it isn't merged to `main`.
- Updating the Mac means re-downloading the ZIP and copying `.env`; a `git pull` workflow would be smoother.

---

## 14. Deliverables index

Folder: `./.deliverables/` (only generated, non-code files under 25 MB).

| File | Size | Created | Purpose | Path |
|---|---|---|---|---|
| Student-Import-Template.xlsx | 17504 bytes (~17 KB) | 2026-11-20 | Excel template for student import (8 columns, 3 sample rows), sent to the user | `.deliverables/Student-Import-Template.xlsx` |
| vouchers.pdf | — | 2026-11-17 | 10-page sample of printed challans from the E2E test, sent to the user | **MISSING**: scratchpad was cleared when the container was recycled; never in git |

Not collected (not user deliverables, or lost in the same scratchpad cleanup): test screenshots (`students.png`,
`collect.png`, `receipt.png`, `vouchers.png`, `defaulters.png`, `payments.png`, `dashboard.png`, `settings.png`,
`pg-01.png`), the dummy `students.xlsx`, and test scripts `stub.sql`, `test.sql` and `e2e.cjs`. Their content is described in Phases 3 and 5.
The user's own uploaded screenshots (`images/1.webp` … `12.webp`) are inputs, not deliverables.
Code deliverables live in git (see below).

---

## 15. Commit history

| Commit | Date (UTC) | Message |
|---|---|---|
| `ad1a38c` | 2026-11-17 14:18 | Fee management web app: students, challans, fee collection, defaulters |
| `fd64740` | 2026-11-20 17:23 | Add Netlify build config |
| `a735a43` | 2026-11-20 17:41 | Validate Supabase keys and explain bad values |
| `6c501dc` | 2026-11-20 17:44 | Use only the origin of the Supabase URL |
| `43f9521` | 2026-11-21 12:28 | Add one-click Mac start script |
| `ed28a0f` | 2026-11-22 10:33 | Show a clear error instead of hanging on Loading when the database is unreachable |

_End of archive._
