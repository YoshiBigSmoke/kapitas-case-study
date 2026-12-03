# Kapitas: Amateur Soccer League Platform

> **Case study.** I designed, built and run this full-stack web platform in production as its only developer. The source code is private because it's a commercial project, so this repo covers what the platform does, how it's built and why I made the choices I did.

Kapitas runs amateur soccer leagues from start to finish. Organizers create a competition, generate the fixture list, schedule matches on real fields without double-booking, and record results live from the sideline. Team owners manage their rosters. Players and their families check fixtures, standings and stats on their phones. I built it alone, working with a business partner who runs the product side and the relationship with the leagues. It has been in production since August 2026, opened a public beta in September, and a real league has been playing its season on it since October 2026.

**Live:** https://kapi-liga.com

| | |
|---|---|
| **Role** | Only full-stack developer: requirements, design, build, deploy and support |
| **Stack** | Next.js 16 (App Router) · React 19 · TypeScript · PostgreSQL on Neon · Prisma 7 · Auth.js v5 · Argon2id · Upstash Redis · Zod · Tailwind CSS 4 · Vercel · Cloudflare |
| **Timeline** | First commit Aug 20, 2026 · in production Aug 2026 · public beta Sep 26, 2026 · still shipping |
| **Audience** | Spanish-speaking players, teams and organizers, mostly on phone browsers |

**Contents:** [My role](#my-role) · [The problem](#the-problem) · [What it does](#what-it-does) · [Architecture](#architecture) · [Key engineering decisions](#key-engineering-decisions) · [By the numbers](#by-the-numbers) · [What I'd do next](#what-id-do-next)

---

## My role

I'm the only developer on Kapitas. I work directly with my business partner, who brings requirements (often relayed from league organizers) as written briefs, sketches and voice notes. I handle every step:

- **Requirements:** I turn each brief into a plan and check every request against what's already built. When a request conflicts with an earlier decision, I flag it and get it settled before I write any code.
- **Scope:** A 94-item brief arrived eight days before the beta launch. I checked every item against the code (12 already existed, 36 were partly built, 41 were missing and 5 were waiting on material from my business partner). I estimated about 55–70 person-days of work against 8 calendar days, so I planned the delivery to ship the must-have items first.
- **Build:** Database design, backend, frontend, a mobile API and the app-store wrappers.
- **Deploy and operate:** Production database migrations, deploys, uptime and error alerts, and security reviews.
- **Support:** I fix the problems users report, especially on match day, often within a day.

I built Kapitas with an AI-assisted workflow (Claude Code). The architecture and the engineering decisions in this document are mine, and I can explain the reasoning behind any of them.

## The problem

Amateur leagues usually run on WhatsApp groups, spreadsheets and paper. That breaks down in predictable ways:

- Fixtures typed by hand repeat some pairings and skip others.
- One field gets two matches at the same time, or a team gets two overlapping matches.
- When the calendar changes mid-season, rebuilding it by hand creates new conflicts. In one real case, an organizer moved matches by hand and ended up with teams playing twice in the same matchday.
- Results, standings and player stats live in someone's notebook, so players and families can't follow along.

## What it does

- **Competitions:** Round-robin leagues (1 to 6 legs), groups plus knockout, and playoffs seeded by table position with an optional play-in round. Points and tiebreakers are configurable, and champions keep permanent titles.
- **Scheduling:** A catalog of fields with weekly availability and time-slot reservations. Organizers can draw time slots automatically, schedule by hand with clash detection, re-draw the rest of a season, or swap slots within a matchday.
- **Match day:** QR check-in, live score and card capture, and a digital match sheet that updates standings and player stats.
- **Teams and players:** Owners manage rosters through join requests and invitations. Players get profiles with stats and ratings, and there are public directories of players, teams and competitions.
- **Communication:** In-app notifications and web push for schedule changes, direct messages (adults only) and a support chat.
- **Engagement:** Achievements, a match-predictions game, a 3D penalty-shootout mini-game that players play for their team (scores are checked on the server and feed a weekly team ranking), and an idle "next step" guide that points users to their next action across the app.
- **Premium:** Profile cosmetics unlocked by a premium rank that an admin grants. I also built a Stripe subscription paywall; it's switched off because my business partner decided to keep the beta free.
- **Operations:** An admin panel with usage analytics, moderation tools (block and report) and a Discord bot for admin tasks and alerts.

---

## Architecture

```mermaid
flowchart LR
    subgraph clients["Clients"]
        web["Phone & desktop browsers"]
        shells["Android TWA / iOS WebView shell"]
        rn["Earlier React Native app (Expo)"]
    end

    subgraph cf["Cloudflare"]
        dns["DNS"]
        watch["Worker: uptime monitor, every 5 min"]
    end

    subgraph vercel["Vercel (functions in the database's region)"]
        next["Next.js 16 App Router<br/>Server Components + Server Actions"]
        mapi["Mobile REST API<br/>Bearer JWT"]
        cron["Cron jobs<br/>daily summary, push reminders"]
        blob[("Vercel Blob<br/>images")]
    end

    db[("PostgreSQL on Neon<br/>via Prisma 7")]
    redis[("Upstash Redis<br/>rate limits, one-time codes")]
    oauth["Google / Apple sign-in"]
    mail["Transactional email<br/>primary + fallback provider"]
    discord["Discord<br/>alerts + admin bot"]

    web --> dns
    shells --> dns
    rn --> dns
    dns --> next
    dns --> mapi
    next --> db
    mapi --> db
    cron --> db
    next --> redis
    mapi --> redis
    next --> blob
    next --> mail
    next <--> oauth
    next --> discord
    watch --> next
    watch --> discord
```

- **One app, one deploy.** Pages are React Server Components. Changes to data go through Server Actions (or API routes, for the mobile app), and each one checks the session and permissions again and validates input with Zod on the server. Hiding a button is never the security check.
- **Functions run where the data lives.** I pinned the Vercel functions to the same AWS region as the Neon database after I noticed that every query was crossing regions.
- **Business rules have no imports.** Scheduling, scoring and validation rules live in modules with no database or server dependencies. The same rule runs in the browser, on the server and in tests.
- **Calendar edits are serialized.** Every operation that changes a calendar runs in a transaction that locks the competition's row first. Two organizers, or one organizer double-tapping on a phone, can't interleave edits.
- **Monitoring runs outside the host.** A Cloudflare Worker checks the home page, a database health endpoint and the auth service every 5 minutes, and posts to Discord when something goes down and when it recovers. Server errors from Next.js's instrumentation hook are grouped, rate-limited and sent to Discord. Deploy status comes from GitHub webhooks.
- **The store apps wrap the website.** The Android app is a Trusted Web Activity and the iOS app is a thin WebView shell, so every web deploy reaches them without a new store release. I chose a TWA over a WebView because Google sign-in, web push, sharing and downloads already work in Chrome, while a WebView needs native code for each one. An earlier native client (React Native/Expo) uses a separate Bearer-token API that stays backward-compatible for copies that are still installed.

**Domain model (simplified; the real schema has 85 models):**

```mermaid
erDiagram
    USER ||--o{ COMPETITION : organizes
    USER |o--o{ TEAM : owns
    USER |o--o{ ROSTER_ENTRY : "plays as"
    TEAM ||--o{ ROSTER_ENTRY : has
    COMPETITION |o--o{ TEAM : "enrolls via join request"
    COMPETITION ||--o{ MATCHDAY : has
    MATCHDAY ||--o{ MATCH : contains
    TEAM ||--o{ MATCH : "plays home or away"
    MATCH ||--o{ MATCH_EVENT : "goals, cards"
    FIELD ||--o{ RESERVATION : "time slots"
    MATCH |o--o| RESERVATION : books
```

A roster entry can be a real account or a player the organizer typed in by name, without an account. A reservation belongs to exactly one match, pickup game or playoff tie, which keeps one field from being booked twice.

---

## Key engineering decisions

### 1. Authentication and password hashing

**Decision:** Auth.js v5 with email/password, Google and Sign in with Apple, using JWT sessions. Passwords are hashed with **Argon2id** using OWASP's recommended settings (about 19 MiB of memory, 2 iterations, parallelism 1).

**Why:** Argon2id is OWASP's first choice for password storage. Its memory cost makes GPU or ASIC cracking expensive, and the "id" variant also resists side-channel attacks. I used JWT sessions because Auth.js's email/password provider only supports them. To keep those sessions revocable, I added a version number (described below).

Hardening that sits on top:

- **No account enumeration.** "Wrong password" and "no such account" return the same message and take the same time: when an account doesn't exist, the server still runs a full Argon2 verify against a decoy hash. Registration doesn't reveal whether an email is already taken; instead, it emails the existing owner.
- **Three rate limits on login,** stored in Redis so they apply across all serverless instances: per IP and email (brute force), per IP alone (password spraying) and per account from any IP (distributed attacks). If Redis fails, each instance falls back to its own in-memory limiter, so limits keep working instead of switching off.
- **Revocable sessions.** Each user has a session version that's sealed into every web and mobile token. Raising it signs out every device at once. A password reset, an admin's "close all sessions" and an account suspension all do this. Roles are re-read from the database on every request, so a role change takes effect right away.
- **Pre-account-takeover protection.** Suppose someone registers with your email and never verifies it. When you later sign in with Google, the unverified password they planted is deleted.
- **Step-up confirmation.** Sensitive actions (creating or closing a competition, leaving a team, changing the captain, deleting your account) need a 6-digit code sent by email. The server stores only a hash of the code for 10 minutes, and it works once, for that one action.
- **The password hash is never returned by default.** The database client leaves it out of every user query, and only the code that needs it asks for it explicitly.

### 2. Roles: one global role plus per-object authority

The model separates four questions, each answered in one place:

| Question | Answered by |
|---|---|
| What kind of account is this? | One **global role**: fan, player, team rep, referee, coach, organizer or admin |
| What extra things can it do? | **Additive capability flags**: team rep (can own teams), field manager, referee, premium |
| Can it run *this* competition? | The competition's organizer, or that competition's staff (admin assistant or field assistant, with different powers); platform admins can always step in |
| Can it run *this* team? | The team's **owner**. "Captain" is only a per-team label. |

**Why capability flags instead of a role array:** Only two permissions depend on the global role, and dozens of files read it. Switching to a role array would have touched all of them. A flag can only add a capability, never take one away, which also enforced a product rule for free: users can't downgrade their own role.

**Why per-object authority:** Every check asks "can this user act on this object?", which closes off the IDOR-style bugs (one user acting on another user's records). All the checks live in one permissions module, and every Server Action and mobile route enforces them on the server.

**How it paid off:** My business partner changed the team model twice around the beta launch. First, an explicit owner replaced the captain as the person who runs a team. Then teams stopped approving match times; they get notified instead. Because the captain was always a per-team relationship rather than a global role, each change took a migration and a few edits in the permissions module, not a rewrite.

### 3. Fixtures: the circle method

A round-robin with N teams needs N−1 matchdays, where every team plays once per matchday and every pair meets exactly once. Assigning pairs greedily or at random can paint itself into a corner. The **circle (polygon) method** builds a valid schedule directly, with no search.

```text
make_fixture(teams, legs):
    if team count is odd: add a REST placeholder      # whoever draws it sits out that matchday
    n      = team count
    anchor = first team;  ring = the other n-1 teams
    repeat n-1 times:                                 # one pass per matchday
        line = anchor followed by ring
        pair line[i] with line[n-1-i] for i in 0 .. n/2-1   # fold the line in half
        skip any pair that includes REST
        alternate which side is home on each pass
        rotate ring one step                          # the anchor never moves
    legs 2..6 repeat leg 1; even-numbered legs swap home and away
```

- **Odd team counts** get a "rest" placeholder, so every team rests exactly once per leg.
- **A matchday 1 that was already announced:** One league had published its first matchday before the season was entered in Kapitas. Instead of special-casing it, I compute the input order that makes the circle method's first pass produce exactly those pairings and home sides: the resting team first, then the home teams, then the away teams in reverse. The method builds the rest of the season, so no pair repeats.

### 4. Schedule-clash validation

**Decision:** Check each proposed time slot when the organizer sets it, instead of running an optimization solver.

**Why:** An amateur league has tens of teams, not thousands. Validating one slot at a time is fast enough and easy to explain to the organizer ("Team X already plays at 7:00").

```text
on schedule(match, start, field):
    hard errors (never overridable):
        outside the season dates or on a no-play day
        the match is already played or cancelled
    clashes (collected together):
        another active match on this field at this start time
        for each team in the match:
            any of its matches that started in the previous 24h or starts before this one ends,
            where (that match's reservation end, or its start + duration) > start
            -> "team already playing"        # a true interval overlap, also across midnight
        an overlapping field reservation (pickup game, playoff tie)
    if there are clashes and the organizer hasn't confirmed: return all of them at once
    otherwise: save, book or move the field reservation, notify both teams' owners and players
```

- **The organizer can override clashes.** This was my partner's call: a club can enter two competitions whose schedules overlap, and the organizer knows things the system doesn't. Rules that can never be valid stay hard errors.
- **A same-day double-header** only produces a warning. It's allowed as long as the two matches don't overlap.
- **The timezone bug.** Matches were being saved five hours early in production. The form sends a wall-clock time with no offset ("19:00"). Parsing it with the server's local time worked on my machine, which runs on the league's time zone (UTC-5), but Vercel runs in UTC. The fix: a single dependency-free module now holds the league's offset (UTC-5 year-round; that state hasn't observed daylight saving time since 2015), and every wall-clock conversion goes through it. Date-related tests now run twice, once in local time and once with `TZ=UTC`.

### 5. Re-drawing a live season from matchday N

**Problem:** Mid-season, an organizer hand-moved matches between matchdays and ended up with teams playing twice in one matchday. He needed to reshuffle from matchday N onward without touching anything already played.

```text
preview(competition, N, seed):
    require N > the last matchday with anything played, started or on a match sheet
    fixed = every match before N, plus any matches the organizer pins
    quota = for each pair: legs - times the pair already appears in `fixed`
    plan  = fill matchdays N.. so that each team plays at most once per matchday
            and no pair goes over its quota; all randomness comes from a PRNG seeded
            with `seed` (with pinned matches: backtracking search, most-constrained
            team first, ties broken at random)
    return plan, seed, sha256(plan)

confirm(competition, N, seed, fingerprint):
    transaction:
        lock the competition row
        plan = preview(competition, N, seed)       # recomputed from current data
        if sha256(plan) != fingerprint: abort ("the calendar changed, review again")
        write the plan, reusing existing match rows
    notify teams whose matches moved
```

- **What you preview is exactly what gets written, or nothing is.** The seeded random generator makes the plan reproducible. The fingerprint check, run inside the locked transaction, catches anything that changed between preview and confirm.
- **Past matches are immutable by construction.** The earliest allowed N comes from the data itself, and everything before N counts toward each pair's quota, so no pair plays more often than the number of legs allows.
- **Minimal disruption.** Matches keep their IDs. A match that stays in its matchday keeps its time and field reservation. A match that changes matchday loses its time, and its teams get a notification.
- **Two more modes, from real requests:** The organizer can enter matchday N exactly as announced (for example, pasted from WhatsApp) and draw from N+1 onward, or lock specific matches and limit the reshuffle to a range of matchdays.

### 6. Evolving the schema while it's live

The schema has **133 migrations**. **71** of them were written after the public beta opened and applied to the live database.

- **Hand-written migration SQL.** For recent migrations, I generate a diff, cut it down to just the intended change, and add a header comment that explains why.
- **Additive by default.** Example: two days before the beta, my business partner decided an explicit owner should run each team, with the captain as a label only. The migration added a nullable owner column (set to null if the user is deleted) and backfilled it in the same file: the captain becomes the owner; if there's no captain, the organizer who entered the team becomes the owner; otherwise the column stays null (admin-only).
- **Data before types.** To remove a value from a database enum, the migration first updates the rows that still hold it, then swaps the type inside a transaction. Otherwise the cast fails partway through.
- **Deploy order is a rule.** I check the production migration status (read-only), apply the migrations, then push the code (a push to `main` is the deploy). Code that reads a column the database doesn't have yet would break every page.
- **Production data scripts** run read-only or as a dry run first.

### 7. Testing

- **195 automated test scripts in TypeScript.** Most run against a real local PostgreSQL (in Docker). Each one creates its own throwaway competitions, teams and users, runs the real library code, checks the results and cleans up. Many reproduce a bug that was found and fixed. Others lock in a rule my business partner decided, so it can't silently regress.
- **HTTP-level tests** call the real routes on the dev server: permission guards, web vs. mobile API parity and an end-to-end flow.
- **A headless-browser smoke test** (Playwright) runs against a production build to confirm the strict Content Security Policy (no `unsafe-eval` in production) doesn't break the page.
- **The timezone rule.** Date-related tests run in local time and again with `TZ=UTC`, because a machine already on the league's time zone hides exactly the bugs that production (UTC) exposes.

### 8. Protecting minors

Some users are minors, so the server enforces these rules no matter what the UI shows:

- New accounts require age 13 or older.
- Users under 18 can't use direct messages (only the support chat) and can't receive team invitations. They can still request to join a team themselves.
- Ages are shown publicly only for adults.

### 9. Security as a habit

- **Six rounds of white-box security review**, each documented in the repository, covering auth and sessions, authorization and IDOR, injection, file uploads, webhooks, headers and dependencies. Before launch, these reviews caught critical Next.js advisories (remote code execution) and I patched them.
- **A strict Content Security Policy.** Production allows no `eval`, blocks framing, and reports violations to an endpoint that alerts on Discord.

---

## By the numbers

All figures are as of December 2026, counted locally from the production branch with git.

| | |
|---:|---|
| **836** | commits (Aug 20 → Dec 3, 2026), on 78 different days |
| **133** | database migrations, 71 of them applied to the live database after the public beta opened |
| **85 / 47** | data models / enums in the Prisma schema |
| **1,836** | TypeScript/TSX files (excluding `node_modules`; the generated Prisma client isn't tracked) |
| **103 / 97** | pages / API route handlers (73 of the handlers belong to the mobile API) |
| **195** | automated test scripts |
| **6** | documented security-review rounds |

## What I'd do next

- **Continuous integration.** Today a push to `main` deploys, and I run the tests locally before pushing. Next step: run the type-check, the build and the database-backed tests on every push, against a throwaway Postgres.
- **A unit-test runner** (Vitest) for the import-free rule modules, which are already isolated for exactly that.
- **Preview environments with a database branch,** so my business partner can try a feature before it reaches production.

## Screenshots

<!-- screenshots: docs/img/ -->

## Source code

Source code: private (commercial project). Happy to walk through it in an interview.
