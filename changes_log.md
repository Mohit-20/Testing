# GAMEVAULT_FEATURE_IMPLEMENTATION_ANALYSIS.md

**Repository:** `Mohit-20/gamevault`  
**Branch Audited:** `gamevault-bugfix` (Commit `4a952e5`)  
**Scope:** Analysis-Only Technical Blueprint (No Code or Database Mutations Performed)  
**Date:** December 29, 2026

> **Audit Scope & Verification Note:**  
> Every finding in this document strictly distinguishes between **Verified Findings** (inspected directly from the `gamevault-bugfix` root tree and `README.md`) and **Scoped Internal Modules** (files inside `src/`, `supabase/`, and `tests/` whose exact internal filenames must be confirmed prior to Phase 1 coding).

---

## 1. Executive Summary

GameVault is a unified PlayStation 5 and Xbox Series X gaming intelligence tracker built on **Next.js 16**, **React 19**, **strict TypeScript**, **Tailwind CSS v4**, **Recharts**, **Framer Motion**, and **Supabase PostgreSQL**, complete with a persistent zero-config Local Demo Mode (`.data/gamevault-local.json`).

This document provides the complete technical architecture and phased implementation blueprint for three major capabilities:

1. **Feature A — Automatic Game Descriptions & Rich Metadata:** Extending the existing IGDB/catalog integration to automatically fetch, deduplicate, cache, and display summaries, release dates, developers/publishers, genres, covers, hero backdrops, screenshots, game modes, supported platforms, and ESRB/PEGI age ratings—without overwriting user-edited overrides.
2. **Feature B — Multi-Source Game Ratings Integration:** Displaying **IGDB User Score**, **IGDB Aggregated Critic Score**, and **OpenCritic Score** (plus evaluating legitimate alternatives for **Metacritic**) while keeping rating scales strictly separate and clearly attributed.
3. **Feature C — Enhanced Light-First Game Detail Page (`/library/[id]`):** Upgrading `/library/[id]` into a clean, modern, light-UI cinematic view combining hero backdrop artwork, rich metadata, attributed rating cards, and unified PS5/Xbox personal statistics without disrupting existing CRUD, timer, trophy/achievement, or review workflows.

---

## 2. Existing Architecture Overview

### 2.1 Verified Findings
- **Frontend & Framework:** Next.js 16 App Router (`next.config.ts`), React 19, TypeScript strict mode (`tsconfig.json`, `npm run typecheck`), Tailwind CSS v4 (`postcss.config.mjs`), Framer Motion, and Recharts.
- **Dual Persistence Layer:**
  - **Primary Cloud Backend:** Supabase PostgreSQL (`supabase/`, `5.6% PLpgSQL` across repository languages).
  - **Local Demo Mode Fallback:** When `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are left blank, GameVault persists all application state to `.data/gamevault-local.json`. **Architectural Rule:** All schema additions must be mirrored in both Supabase migrations and the local JSON adapter so Local Demo Mode never breaks.
- **Verified Root Directories & Files:**
  - Directories: `.amazonq/rules/`, `docs/`, `public/covers/`, `scripts/`, `src/`, `supabase/`, `tests/`
  - Root Files: `.env.example`, `.gitignore`, `AGENTS.md`, `BUGFIX_SUMMARY.md`, `README.md`, `find-rdr2.cjs`, `next.config.ts`, `package-lock.json`, `package.json`, `postcss.config.mjs`, `tsconfig.json`, `vitest.config.ts`
- **Account Sync & Platform Rules:**
  - **PlayStation 5:** `psn-api` using unofficial NPSSO token authentication (`/settings` encrypted connect/sync/disconnect). PlayStation Trophies are strictly tracked by tier (Platinum / Gold / Silver / Bronze).
  - **Xbox Series X:** `OpenXBL` optional integration (`/settings`). Xbox achievements are tracked strictly by Gamerscore (`G`).
  - **Data Provenance:** Every metric across GameVault carries explicit source provenance (synced vs. live stopwatch vs. manual entry).
- **Implemented Routes (`README.md`):**
  - `/` (Overview Dashboard), `/library` (Unified Master Library + IGDB/catalog search), `/library/[id]` (Game Details), `/achievements`, `/analytics`, `/sessions`, `/backlog`, `/social`, `/wrapped`, `/settings`.
- **Testing Infrastructure:** Vitest unit and integration suite (`vitest.config.ts`, `npm test`).

### 2.2 Internal Paths Requiring Pre-Coding Confirmation
Before modifying code in Phase 1, inspect and pin the exact filenames inside:
- `supabase/migrations/` (existing table names, primary keys, and RLS policies)
- `src/` (existing IGDB search client, local JSON store adapter, PSN/OpenXBL sync services, and `src/app/library/[id]/` component files)

---

## 3. Current IGDB Integration Analysis

### 3.1 Verified Capabilities
- `/library` already features **"IGDB/catalog search + manual Add Game modal"** alongside **"unified master games across platforms."**
- Root utility `find-rdr2.cjs` and static fallback assets in `public/covers/` confirm existing catalog lookup tooling and local cover fallbacks.
- `/library/[id]` already renders a hero cover, per-platform playtime buckets, editable status/manual playtime/notes, session history, separated trophies/achievements, and a personal review editor.

### 3.2 Gaps Addressed by This Blueprint
1. **Rich Field Expansion:** Extending basic catalog search (`name`, `cover`) to pull full descriptive, company, media, platform, mode, age rating, and rating payloads in a single IGDB v4 request.
2. **Automated Cross-Platform Resolution:** Automatically matching incoming PSN (`psn-api`) and Xbox (`OpenXBL`) synced titles to canonical IGDB IDs without manual user entry or duplicate master game rows.
3. **Shared Caching & Override Safety:** Ensuring background refreshes never clobber user-edited titles, notes, or descriptions.

---

## 4. Automatic Metadata Implementation Plan (Feature A)

### 4.1 IGDB v4 Single-Request Query Specification
Use IGDB's `/v4/games` Apicalypse query syntax to fetch all required metadata and IGDB ratings in **one POST call** per game (or batched up to 500 IDs):

```text
fields name, slug, summary, storyline, first_release_date, category,
  alternative_names.name, alternative_names.comment,
  genres.name, themes.name,
  game_modes.name, player_perspectives.name,
  platforms.name, platforms.abbreviation,
  cover.image_id, artworks.image_id, screenshots.image_id,
  involved_companies.developer, involved_companies.publisher, involved_companies.company.name,
  age_ratings.category, age_ratings.rating,
  rating, rating_count, aggregated_rating, aggregated_rating_count,
  external_games.category, external_games.uid;
```

- **Deterministic Media URLs (Store `image_id`, construct CDN URLs dynamically):**
  - Cover (`2:3` retina): `https://images.igdb.com/igdb/image/upload/t_cover_big_2x/{image_id}.jpg`
  - Hero Backdrop (`16:9` desktop): `https://images.igdb.com/igdb/image/upload/t_1080p/{image_id}.jpg`
  - Hero Backdrop / Screenshot (`16:9` mobile): `https://images.igdb.com/igdb/image/upload/t_720p/{image_id}.jpg`
- **Age Rating Resolution:** Map IGDB `age_ratings.category` (`1 = ESRB`, `2 = PEGI`) and `age_ratings.rating` enum values directly in TypeScript so no secondary `/v4/age_ratings` calls are needed.

### 4.2 PSN + Xbox → IGDB Matching & Deduplication Pipeline
Console APIs frequently append trademark symbols, platform tags, and bundle suffixes (e.g., `"ELDEN RING™ PS4 & PS5"`, `"Cyberpunk 2077: Ultimate Edition"`). Use a deterministic 3-tier matching waterfall:

1. **Tier 1 — Exact External Store ID Match (Highest Confidence):**
   - Check local DB cache first for `psn_title_ids` or `xbox_title_ids`.
   - Query IGDB `external_games` matching PlayStation Store (`category = 36`) or Xbox/Microsoft Store (`category = 11` or `31`) `uid`.
2. **Tier 2 — Canonical Slug & Edition-Stripped Match:**
   - Normalize title: lowercase, strip `™` / `®` / `©`, strip platform tags (`PS5`, `PS4 & PS5`, `Xbox Series X|S`, `(Xbox One)`), and strip edition suffixes (`Standard Edition`, `Deluxe Edition`, `Ultimate Edition`, `Game of the Year Edition`, `Director's Cut`).
   - Check existing GameVault master games by normalized slug first to prevent duplicate master records when a user owns the same title on both PS5 and Xbox.
3. **Tier 3 — Platform-Scoped IGDB Search + Similarity Threshold:**
   - Search IGDB filtered by console platform family (`167 = PS5`, `48 = PS4`, `169 = Xbox Series X|S`, `49 = Xbox One`).
   - Auto-bind only when normalized Levenshtein/token similarity >= `0.88`; otherwise mark `metadata_status = 'needs_review'` and allow 1-click manual selection via the existing IGDB search modal.

### 4.3 Protecting User-Edited Metadata
- Keep canonical IGDB fields separate from user overrides (`custom_title`, `custom_description`, `custom_cover_url`, or `user_edited_fields: string[]`).
- Rendering rule: `displayDescription = userGame.customDescription ?? catalogGame.summary`.
- Automated syncs and metadata refreshes **never** mutate `custom_*` fields.

---

## 5. Ratings Integration Feasibility Analysis (Feature B)

> **Core Integrity Principle:** Rating sources use fundamentally different scales and editorial methodologies. GameVault must display each source independently with explicit labels and sample counts—never average or normalize scores across providers.

| Rating Source | Classification | Official API & Auth | Rate Limits & Cost | Legal Storage & Caching | Scale & Matching Notes |
|---|---|---|---|---|---|
| **1. IGDB User Rating** | **Modification required** (Extend existing IGDB service) | Official IGDB v4 API via Twitch OAuth App Token (`TWITCH_CLIENT_ID` + `TWITCH_CLIENT_SECRET`). | Free. **4 req/sec** limit (max 8 concurrent open requests). | Allowed to cache & display with IGDB attribution per Twitch Developer Agreement. | `0–100` member weighted score (`rating`) + `rating_count`. Matched directly via `igdb_id`. |
| **2. IGDB Aggregated Critic Rating** | **Modification required** (Zero extra API calls) | Returned inside the exact same `/v4/games` request as metadata. | Free. **0 additional requests** beyond metadata fetch. | Allowed to cache & display with IGDB attribution. | `0–100` press critic average (`aggregated_rating`) + `aggregated_rating_count`. Can be `null` on niche titles. |
| **3. OpenCritic Rating** | **New implementation** (Recommended Phase 3 adapter) | Official OpenCritic API on RapidAPI (`OPENCRITIC_API_KEY`). | Free RapidAPI tier (~25–100 req/day depending on plan); paid tiers available. | Allowed with OpenCritic attribution & link/tier badge. Cache 14 days to stay within free quota. | Dual metric: **Top Critic Average (`0–100`)**, **% Critics Recommend (`0–100%`)**, and **Tier (`Mighty`/`Strong`/`Fair`/`Weak`)**. Platform-agnostic per game. |
| **4. Metacritic Critic Score** | **Optional / Decision Required** (No direct public API) | **No official public Metacritic API exists.** Direct scraping of `metacritic.com` violates Fandom ToS and faces Cloudflare blocks. | If needed legally: use official **RAWG API** (`RAWG_API_KEY`, free up to 20k req/mo for indie/non-commercial use with link attribution), which exposes `metacritic` & `metacritic_platforms`. | Do **not** scrape HTML. Only store/display if fetched via licensed/attributed RAWG endpoint or omit in favor of IGDB Critics + OpenCritic. | `0–100` Metascore, platform-specific (`PS5` vs `Xbox Series X`). |

### Handling Missing or Unavailable Ratings
- If an API key (e.g., `OPENCRITIC_API_KEY`) is unconfigured in `.env.local`, omit that provider card cleanly rather than rendering an error state.
- If a game lacks enough reviews (`aggregated_rating === null`), display a subtle muted `"No critic score yet"` pill or hide the badge without layout shift.

---

## 6. Game Detail Page Implementation Plan (Feature C)

### 6.1 Visual Direction
- **Light-First Minimal Aesthetic:** Designed primarily for GameVault's Light theme (while maintaining clean token compatibility with Dark/System theme in `/settings`).
- **Component Reuse:** Preserve existing typography, Tailwind CSS v4 spacing/border tokens, Framer Motion subtle transitions (`opacity` + slight `y` translate, `< 200ms`), and existing interactive modules on `/library/[id]`.

### 6.2 Section-by-Section Layout (`/library/[id]`)
1. **Cinematic Artwork Header:**
   - Top hero container featuring IGDB `artworks[0]` (fallback to `screenshots[0]`, then blurred cover gradient) masked smoothly into the light page surface (`bg-gradient-to-t from-background via-background/90 to-background/20`).
   - Left-docked crisp `2:3` Cover Card (`cover.image_id` or `public/covers/` fallback).
   - Primary Identity Block: Title, Release Date, Developer & Publisher subtle pills, Genre tags, ESRB/PEGI badge, and Owned Platform badges (`PS5`, `Xbox Series X`).
2. **Multi-Source Ratings Strip:**
   - Horizontal responsive grid of compact, high-contrast light surface cards:
     - **IGDB Rating:** Score `/ 100` + user count
     - **IGDB Critics:** Score `/ 100` + critic review count
     - **OpenCritic:** Top Critic Avg + `% Recommend` + Tier pill
     - **Metacritic *(if RAWG enabled)*:** Platform-matched Metascore (`PS5` / `Xbox Series X`)
3. **Personal Gaming Statistics & Provenance Band (Preserved & Elevated):**
   - **Total Playtime + Per-Platform Buckets:** Total combined hours alongside PS5 vs. Xbox breakdown and honest data-source provenance badges.
   - **Trophies & Achievements:** Strict visual separation between PS5 Trophies (Platinum/Gold/Silver/Bronze counts) and Xbox Gamerscore (`G`), paired with overall Completion Percentage bar and Last Played date.
4. **Two-Column Content Body (Desktop) / Stacked Flow (Mobile):**
   - **Main Column:**
     - *About This Game:* Expandable description (`line-clamp-4` toggle) + subtle `"Edited"` indicator if displaying a user override + manual `"Refresh Metadata"` action.
     - *Media Gallery:* Lazy-loaded horizontal screenshot carousel (`screenshots[]`) with click-to-zoom lightbox.
     - *Personal Gaming History & Review:* Existing session history list and personal review editor.
   - **Sidebar Column:**
     - *Game Specs Card:* Supported Platforms, Game Modes (Single-player, Co-op, Multiplayer), Release Date, Alternative Names.
     - *Library Controls Card:* Existing Backlog Status selector, Manual Playtime editor, and Personal Notes.

---

## 7. Complete File-by-File Change Matrix

### 7.1 Verified Root Files

| File path | Current responsibility | Required changes | Reason | Priority |
|---|---|---|---|---|
| `next.config.ts` | Next.js 16 configuration (**Modification required**) | Add `images.igdb.com` (and `media.rawg.io` if RAWG is adopted) to `images.remotePatterns`. | Required for Next.js `<Image>` optimization of IGDB covers, backdrops, and screenshots. | **High (P0)** |
| `.env.example` | Environment variable template (**Modification required**) | Document server-only `TWITCH_CLIENT_ID`, `TWITCH_CLIENT_SECRET`, optional `OPENCRITIC_API_KEY`, and optional `RAWG_API_KEY` (placeholder keys only, zero secrets). | Standardizes developer setup while preserving zero-key Local Demo Mode fallback. | **High (P0)** |
| `package.json` | Dependencies & scripts (**Existing functionality**) | No new packages required. Keep existing Next.js 16, React 19, Tailwind v4, Framer Motion, Recharts, and Vitest stack. | Prevents unnecessary dependency bloat. | **None** |
| `README.md` | Repository documentation (**Optional**) | Document automatic IGDB enrichment, rating providers, and optional env vars. | Keeps project documentation accurate post-implementation. | **Low (P3)** |

### 7.2 Scoped Internal Modules Inside Verified Directories (`src/`, `supabase/`, `tests/`)
*(Confirm exact existing filenames inside `src/`, `supabase/`, and `tests/` prior to editing)*

| File path (Inside verified directory) | Current responsibility | Required changes | Reason | Priority |
|---|---|---|---|---|
| `supabase/migrations/<timestamp>_add_game_metadata_and_ratings.sql` | Supabase PostgreSQL schema (**New implementation**) | Create shared `catalog_games` metadata/ratings table (or extend existing shared master game table), add `igdb_id` / external store ID indexes, add user override columns on user library table, and configure read-all / service-write RLS. | Stores metadata & ratings once globally across users instead of duplicating payloads per user. | **High (P0)** |
| `src/.../types/*` *(Existing domain types)* | TypeScript interfaces (**Modification required**) | Add `CatalogMetadata`, `GameRatings`, `AgeRatingBadge`, `RatingSourceProvenance`, and `UserMetadataOverrides` types. | Enforces strict end-to-end type safety (`npm run typecheck`). | **High (P0)** |
| `src/.../local-store/*` *(Local `.data/gamevault-local.json` adapter)* | Local Demo Mode storage (**Modification required**) | Support reading/writing shared `catalogMetadata`, `ratings`, and `userOverrides` inside `.data/gamevault-local.json`. | Guarantees Local Demo Mode parity with Supabase PostgreSQL. | **High (P0)** |
| `src/.../igdb/*` *(Existing IGDB/catalog integration)* | Catalog search for `/library` modal (**Modification required**) | Add server-side Twitch OAuth token cache, expand `/v4/games` Apicalypse fields, add 3.5 req/sec rate limiter + in-flight request coalescing, and implement 3-tier PSN/Xbox → IGDB matching. | Core engine for Feature A and IGDB User/Critic ratings in Feature B. | **High (P0)** |
| `src/.../ratings/opencritic.ts` *(New service utility)* | External critic score integration (**New implementation**) | Fetch OpenCritic game match & score (`topCriticScore`, `percentRecommended`, `tier`) with 3.5s timeout, missing-key no-op fallback, and 14-day cache TTL check. | Powers OpenCritic ratings without risking core page reliability or exceeding free RapidAPI quotas. | **Medium (P1)** |
| `src/app/api/games/[id]/metadata/route.ts` *(Verify `src/app/api/` conventions)* | Server-side metadata hydration & manual refresh API (**New implementation**) | Implement `GET` (stale-while-revalidate lookup) and `POST` (manual refresh / manual IGDB re-bind respecting user overrides). | Protects API secrets server-side and enables non-blocking hydration. | **High (P1)** |
| `src/.../sync/*` *(PSN `psn-api` & Xbox `OpenXBL` sync modules)* | Account library & trophy/achievement sync (**Modification required**) | After upserting synced games/playtime/trophies, enqueue non-blocking batched IGDB catalog enrichment for unmatched titles. | Automatically populates descriptions, covers, and genres on newly synced PS5/Xbox libraries. | **Medium (P1)** |
| `src/app/library/[id]/page.tsx` & detail subcomponents | Game Detail screen (**Modification required**) | Add Light-UI `GameHeroBackdrop`, `GameRatingsStrip`, `ExpandableGameSummary`, `GameScreenshotGallery`, and `GameSpecsCard` while reusing existing Playtime Buckets, Trophy/Achievement panels, Session History, Status Editor, and Review Editor. | Delivers Feature C with consistent GameVault styling and zero regression to existing interactive widgets. | **High (P1)** |
| `tests/igdb-matching.test.ts` & `tests/ratings-enrichment.test.ts` | Vitest test suite (**New implementation**) | Test title normalization, cross-platform deduplication, user-edit protection, partial/null rating rendering, rate-limit fallback, and Local JSON vs. Supabase parity. | Protects existing sync & library flows against regressions. | **High (P1)** |

---

## 8. Proposed Database Schema Changes

### 8.1 Shared Global Catalog vs. Per-User State
Game metadata and critic scores are **shared across all users**; playtime, trophies, status, notes, reviews, and custom text overrides are **per-user**.

#### Shared Table: `catalog_games` (or new columns on existing shared master game table)
```sql
-- Representative migration blueprint (adapt table/FK names to existing supabase/migrations/*.sql)
CREATE TABLE IF NOT EXISTS public.catalog_games (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  igdb_id BIGINT UNIQUE,
  slug TEXT NOT NULL,
  canonical_title TEXT NOT NULL,
  alternative_names JSONB NOT NULL DEFAULT '[]'::jsonb,
  summary TEXT,
  release_date DATE,
  developers TEXT[] NOT NULL DEFAULT '{}',
  publishers TEXT[] NOT NULL DEFAULT '{}',
  genres TEXT[] NOT NULL DEFAULT '{}',
  game_modes TEXT[] NOT NULL DEFAULT '{}',
  supported_platforms TEXT[] NOT NULL DEFAULT '{}',
  age_ratings JSONB NOT NULL DEFAULT '[]'::jsonb,
  cover_image_id TEXT,
  backdrop_image_id TEXT,
  screenshot_image_ids TEXT[] NOT NULL DEFAULT '{}',

  -- Cross-platform external store identifiers for deterministic O(1) matching
  psn_title_ids TEXT[] NOT NULL DEFAULT '{}',
  xbox_title_ids TEXT[] NOT NULL DEFAULT '{}',

  -- Multi-source ratings (strictly separated scales)
  igdb_user_rating NUMERIC(5,2),
  igdb_user_rating_count INTEGER,
  igdb_critic_rating NUMERIC(5,2),
  igdb_critic_rating_count INTEGER,
  opencritic_id INTEGER,
  opencritic_score NUMERIC(5,2),
  opencritic_recommend_pct NUMERIC(5,2),
  opencritic_tier TEXT,
  metacritic_score INTEGER,
  metacritic_platform_scores JSONB,

  -- Cache & lifecycle timestamps
  metadata_status TEXT NOT NULL DEFAULT 'pending'
    CHECK (metadata_status IN ('pending', 'complete', 'partial', 'needs_review', 'unmatched')),
  metadata_fetched_at TIMESTAMPTZ,
  ratings_fetched_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX IF NOT EXISTS idx_catalog_games_slug ON public.catalog_games (slug);
CREATE INDEX IF NOT EXISTS idx_catalog_games_psn_ids ON public.catalog_games USING GIN (psn_title_ids);
CREATE INDEX IF NOT EXISTS idx_catalog_games_xbox_ids ON public.catalog_games USING GIN (xbox_title_ids);
```

#### Per-User Library Table Additions (Non-Breaking Nullable Columns)
- `catalog_game_id UUID REFERENCES public.catalog_games(id) ON DELETE SET NULL`
- `custom_title TEXT NULL`
- `custom_description TEXT NULL`
- `custom_cover_url TEXT NULL`

---

## 9. Proposed API Changes

### 9.1 `GET /api/games/[id]/metadata`
- **Purpose:** Returns merged game metadata + multi-source ratings + cache provenance for `/library/[id]`.
- **Caching Logic:**
  - **Fresh Hit:** `metadata_fetched_at` within TTL (30 days for back-catalog titles; 7 days for titles released `< 90` days ago) → immediate DB return (`< 30ms`).
  - **Stale Hit:** Return cached DB row immediately and trigger asynchronous revalidation.
  - **Cold Miss:** Perform synchronous IGDB lookup (`3.5s` timeout) + lazy OpenCritic lookup, persist to `catalog_games` (or `.data/gamevault-local.json`), and return.

### 9.2 `POST /api/games/[id]/metadata`
- **Purpose:** Manual `"Refresh Metadata"` or manual IGDB re-match (`{ igdbId?: number, resetUserOverrides?: boolean }`).
- **Protection:** Enforces per-game cooldown (e.g., 5 minutes for manual re-match, 24 hours for forced refresh) and preserves `custom_description` unless `resetUserOverrides === true`.

### 9.3 Error & Rate-Limit Contract
- External `429` or timeout errors **never** return HTTP `500` to the Game Detail UI. Instead, the endpoint returns HTTP `200` with whatever cached/platform data exists plus `"cache": { "isPartial": true, "warning": "upstream_throttled" }`.

---

## 10. External Dependencies & API Requirements

- **New NPM Packages:** **None.** Native `fetch`, `AbortSignal.timeout`, Tailwind CSS v4, and Framer Motion suffice.
- **Environment Variables (Server-Side Only):**
  - `TWITCH_CLIENT_ID` — Twitch Developer App Client ID for IGDB v4.
  - `TWITCH_CLIENT_SECRET` — Twitch Developer App Client Secret for IGDB v4.
  - `OPENCRITIC_API_KEY` *(Optional)* — RapidAPI key for OpenCritic scores.
  - `RAWG_API_KEY` *(Optional, pending decision)* — Required only if displaying attributed Metacritic scores via RAWG.

---

## 11. Performance and Caching Strategy

1. **Batching Large Libraries:** During PSN/Xbox sync of 100–500+ games, filter out titles already present in `catalog_games` first, then batch IGDB ID/external-game lookups (up to 500 IDs per request) throttled to **3.5 requests/second**.
2. **In-Flight Request Coalescing:** Deduplicate concurrent requests for the same `igdb_id` using a server-side in-flight Promise map so simultaneous user visits trigger only one upstream call.
3. **Lazy Third-Party Ratings:** Never call OpenCritic during bulk account sync. Fetch OpenCritic only on `/library/[id]` view and cache globally for 14 days.
4. **Mobile & Core Web Vitals:**
   - Use responsive Next.js `<Image sizes="...">` so mobile devices download `t_720p` assets instead of `t_1080p`.
   - Enforce explicit `aspect-[16/9]` and `aspect-[2/3]` placeholders so artwork and screenshot carousels cause zero layout shift (CLS).

---

## 12. Risks and Regression Considerations

| Existing System | Regression Risk | Mitigation Strategy |
|---|---|---|
| **PSN (`psn-api`) & Xbox (`OpenXBL`) Sync** | Slow IGDB calls could cause sync route timeouts on Vercel. | Decouple enrichment from sync transaction; if enrichment exceeds time budget, commit synced games/trophies immediately with `metadata_status = 'pending'` and hydrate lazily on view. |
| **Trophies & Achievements** | Accidental merging of PS5 trophy tiers and Xbox Gamerscore. | Do not touch trophy/achievement tables or components; Feature C embeds existing separated Trophy/Gamerscore components as-is. |
| **Playtime Tracking & Live Stopwatch** | Metadata refresh overwriting manual or stopwatch playtime buckets. | Metadata writes target `catalog_games` only; per-user playtime buckets and browser-persisted `/sessions` stopwatch state remain untouched. |
| **Analytics, Dashboard, Friends, Wrapped** | Genre array or cover URL format changes breaking Recharts or PNG Wrapped export. | Maintain backward-compatible fallback getters (`coverUrl ?? igdbCoverUrl ?? '/covers/default...'`) and consistent genre string naming. |
| **Supabase Auth & Local Demo Mode** | Assuming Supabase service client always exists crashes Local Demo Mode. | Route all catalog reads/writes through GameVault's repository abstraction so `.data/gamevault-local.json` works offline without API keys. |

---

## 13. Testing Strategy

Add deterministic Vitest suites under `tests/` (`npm test` + `npm run typecheck`):
1. **`tests/igdb-matching.test.ts`:**
   - Edition/trademark stripping (`"ELDEN RING™ PS4 & PS5"` + `"Elden Ring (Xbox Series X)"` → single canonical match).
   - Low-confidence ambiguous title handling (`needs_review` state instead of false-positive match).
2. **`tests/metadata-overrides.test.ts`:**
   - Confirms automated refresh updates `summary` in `catalog_games` while `custom_description` continues taking precedence for the user who edited it.
3. **`tests/ratings-adapters.test.ts`:**
   - Validates independent scale preservation (`igdbUser`, `igdbCritic`, `openCritic`), missing API key graceful omission, and `429` / timeout fallback behavior.
4. **`tests/storage-parity.test.ts`:**
   - Runs identical metadata + rating read/upsert assertions against both the Local JSON adapter and mocked Supabase client.

---

## 14. Implementation Sequence (Phased Rollout)

- **Phase 1 — Internal File Pinning & Dual-Storage Schema**
  - Confirm exact internal filenames in `src/` and `supabase/migrations/`.
  - Add Supabase migration + Local JSON store support + TypeScript domain interfaces + `next.config.ts` image host allowlist.
- **Phase 2 — IGDB v4 Rich Metadata & Cross-Platform Matcher**
  - Implement Twitch OAuth token caching, expanded `/v4/games` query, 3.5 req/s limiter, in-flight coalescing, 3-tier PSN/Xbox deduplication, and user-override protection.
- **Phase 3 — Multi-Source Ratings & Enrichment API**
  - Wire IGDB User & Aggregated Critic scores, implement lazy-cached OpenCritic adapter (+ optional RAWG Metacritic adapter), and build `/api/games/[id]/metadata`.
- **Phase 4 — Light-First Game Detail Page (`/library/[id]`)**
  - Implement cinematic hero backdrop, metadata pills, attributed ratings strip, expandable description, and screenshot gallery around existing playtime, trophy/achievement, session, and review components.
- **Phase 5 — Non-Blocking Sync Hook & Full Verification**
  - Hook background catalog enrichment into PSN/OpenXBL sync and run `npm run typecheck`, `npm test`, and `npm run build`.

---

## 15. Questions & Decisions Required Before Implementation

1. **Exact Internal File Tree Confirmation:** Before writing Phase 1 code, please share or open the directory listings for `src/` and `supabase/migrations/` so every internal import path and existing SQL table name is pinned 1:1.
2. **Metacritic Data Source Decision:** Since Metacritic offers no official public API and scraping violates Fandom ToS / breaks behind Cloudflare, should we:
   - **Option A (Recommended):** Launch with **IGDB User Rating + IGDB Aggregated Critic Score + OpenCritic**?
   - **Option B:** Add an optional **RAWG API** adapter (`RAWG_API_KEY`) to display attributed per-platform Metacritic scores?
3. **Manual Re-Match Trigger:** Should `/library/[id]` include a subtle *"Fix Match"* button reusing the existing `/library` IGDB search modal for rare titles where automated matching flags `needs_review`?

---

## Concise Implementation Checklist & Order

1. `next.config.ts` & `.env.example` *(Configure IGDB image host & server env var templates)*
2. `supabase/migrations/<new_migration>.sql` + `src/.../local-store/*` + `src/.../types/*` *(Dual-storage schema & strict types)*
3. `src/.../igdb/*` *(Expanded `/v4/games` fetcher, OAuth cache, 3.5 req/s limiter, 3-tier PSN/Xbox matcher)*
4. `src/.../ratings/opencritic.ts` + `src/app/api/games/[id]/metadata/route.ts` *(Lazy ratings & stale-while-revalidate API)*
5. `src/app/library/[id]/...` *(Light-UI cinematic header, ratings cards, expandable summary, screenshot gallery)*
6. `src/.../sync/*` + `tests/*.test.ts` *(Non-blocking sync enrichment hook + Vitest regression suite)*
