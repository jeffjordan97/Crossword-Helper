# Crossword Helper — Design Document

**Date:** 2026-04-15
**Status:** Design approved, pending implementation plan
**Author:** Jeff Jordan (with Claude)

## Purpose

A distraction-free, accessible web app that helps elderly users solve crossword clues. Built in response to the observation that existing crossword solver sites (wordplays.com, crosswordsolver.com, etc.) are frustrating for older users because they are ad-heavy, cluttered with too many features, use small low-contrast text, and feel slow.

The primary user is the author's grandad, who solves UK quick crosswords (with some cryptic) on paper and turns to the web when stuck. The design generalises to other elderly users with similar needs.

## Principles

Every decision in this document traces back to one of these principles:

1. **One job, done well.** The app solves crossword clues. It does not also: sell anagrams, host Wordle, run ads, collect email addresses, or gamify the experience.
2. **Large, legible, high contrast.** Body text is at least 20px. Primary inputs and buttons are at least 52px tall. Contrast meets WCAG AAA (7:1) where feasible, AA (4.5:1) minimum.
3. **Fast feedback, no surprises.** Typical interactions return in under 2 seconds. No unexpected navigation, no modal dialogs, no carousels, no animations that demand attention.
4. **Forgiving input.** Typos, extra spaces, odd punctuation, and multi-word length specifiers (e.g., "5, 3") all work.
5. **Free, no signup.** Zero friction to start using. No account required. No paywall. No dark patterns.

## Scope

**In v1:**
- Clue solver (the core feature)
- Synonym lookup (secondary mode, toggle)
- Recent searches (local-only, last 5)
- "Show more answers" expansion with LLM fallback
- "Explain more" per-answer on-demand explanation (LLM)

**Deliberately out of v1 (YAGNI):**
- Anagram solver
- Pattern/known-letters input (grandad rarely uses this)
- Digital/interactive crosswords
- User accounts, settings, sync across devices
- Mobile-native apps
- Analytics, tracking, A/B testing

**Potential v2+ (ideas for later, not commitments):**
- Digital crossword grid with integrated solver
- Known-letters pattern input
- Shareable puzzle progress
- Offline mode (PWA)

## Architecture

A minimalist serverless web app:

```
Browser (Next.js SSR page)
   │
   │ POST /api/solve   { clue, length }
   ▼
Serverless function
   ├── 1. Query SQLite clue database (bundled)
   │      → return matches ranked by frequency
   ├── 2. If < 3 strong matches, call Claude Haiku 4.5
   │      → append LLM candidates to result set
   └── return merged, deduped, ranked candidates

Browser renders result cards
   │
   │ POST /api/explain   { clue, answer }  (on demand)
   ▼
Serverless function → Claude Haiku 4.5 → short explanation
```

No persistent user state on the server. Recent searches live in `localStorage`. No database writes at runtime.

## Tech Stack

| Layer          | Choice                                     | Rationale                                                                 |
|----------------|--------------------------------------------|---------------------------------------------------------------------------|
| Framework      | Next.js 15 (App Router)                    | Unified UI + API, zero-config Vercel deploy, typed end-to-end             |
| Language       | TypeScript (strict mode)                   | Type safety, matches Next.js ecosystem                                    |
| UI components  | Ark UI (headless) + Tailwind CSS           | Ark's accessibility primitives (ARIA, focus, keyboard); Tailwind for rapid styling |
| Data store     | SQLite (bundled, read-only)                | Millions of clues fit comfortably; zero hosting cost; sub-ms query time  |
| LLM            | Anthropic Claude Haiku 4.5                 | Cheapest smart Claude model, ~1-2s latency, strong at definition/cryptic reasoning |
| Hosting        | Vercel (free tier)                         | Free for personal traffic; serverless functions built in; zero ops       |
| State (client) | React `useState` + `localStorage`          | No global store needed for v1                                            |
| Testing        | Vitest (unit), Playwright (E2E)            | Standard stack for Next.js                                                |

## Data Source

The clue database is built at build-time (not at runtime) from public datasets:

1. **xd.saul.pw** (`https://xd.saul.pw/data/`) — ~6M historical crossword clue/answer pairs, public dataset, US/UK coverage.
2. **cryptics.georgeho.org** — ~1M UK cryptic clue/answer pairs (CC0 license).

A build script normalises these into a single SQLite file at `data/clues.db`:

```sql
CREATE TABLE clues (
  id INTEGER PRIMARY KEY,
  clue_text TEXT NOT NULL,           -- lowercase, normalised
  answer TEXT NOT NULL,              -- uppercase, no spaces
  answer_length INTEGER NOT NULL,    -- for fast filter
  frequency INTEGER NOT NULL DEFAULT 1,  -- dedup count, used for ranking
  source TEXT NOT NULL               -- 'xd' | 'cryptics'
);

CREATE INDEX idx_length_clue ON clues(answer_length, clue_text);
CREATE VIRTUAL TABLE clues_fts USING fts5(clue_text, content='clues');
```

Query flow:
1. Exact match (`WHERE clue_text = ? AND answer_length = ?`) — top priority.
2. FTS5 match on clue text with length filter — ranked by BM25 score × frequency.
3. Deduplicate by answer, keep top 5.
4. If result count < 3 or top confidence is low, trigger LLM fallback.

Expected DB size: 50-200 MB after normalisation. Within Vercel's 250 MB serverless bundle limit. If we outgrow it, the escape hatches are (a) Turso/libsql for hosted SQLite, or (b) splitting infrequent clues out and querying lazily.

## User Flow

### Landing (first visit, no history)

```
       [ Type your clue           ]
                   5 letters
            [ Find the answer ]
```

Centered on page, no other UI elements. The app title is small and non-dominant (or omitted entirely — TBD in implementation based on feel).

### Landing (has recent searches)

Below the primary input (only visible when input is empty and history exists):

```
       [ Type your clue           ]
                   5 letters
            [ Find the answer ]

          Recent searches
     ┌─────────────────────────┐
     │ "Monarch's chair" → THRONE│
     │ "Small stream" → BROOK    │
     └─────────────────────────┘
```

Tapping a recent search re-runs it.

### Results

```
       [ Large feline            ]     ← input slides up, stays visible
                   5 letters
            [ Find the answer ]

     ┌─────────────────────────┐
     │  TIGER                   │      ← primary answer, highlighted
     │  A large striped feline. │
     └─────────────────────────┘
     ┌─────────────────────────┐
     │  LIGER                   │
     │  Lion-tiger hybrid.      │
     └─────────────────────────┘
     ┌─────────────────────────┐
     │  PANTH                   │
     │  Short for panther.      │
     └─────────────────────────┘

     [ - - - Show more answers - - - ]
```

Each answer card:
- Answer word: 30px+, bold, letter-spaced for clarity
- One-line definition below
- Tap anywhere on card → shows full explanation (calls `/api/explain` if not cached)

### Synonym mode

A single toggle above the clue input: **Find answer** / **Find synonym**.

When switched:
- Input placeholder becomes "Type a word"
- Length input hidden (length optional for synonyms)
- Button label becomes "Find similar words"
- Result cards show synonyms (no DB — LLM direct)

## Visual Theme

**Classic Newspaper** — warm, paper-like, familiar:

| Element          | Value                                 |
|------------------|---------------------------------------|
| Background       | `#faf5ea` (warm cream)                |
| Card background  | `#fffdf7` (near-white cream)          |
| Text primary     | `#2a1f14` (deep brown-black)          |
| Text secondary   | `#5a4a36` (softer brown)              |
| Accent / borders | `#8b4513` (saddle brown)              |
| Body font        | Georgia, 'Times New Roman', serif     |
| UI font          | Georgia (consistent)                  |
| Base font size   | 18px (body), 22px+ for inputs         |
| Heading size     | 28px+                                 |
| Primary button height | 60px minimum                     |
| Input height     | 56px minimum                          |
| Border radius    | 6px (subtle, paper-like)              |

Contrast: primary text on cream = ~12:1 (AAA). Accent on cream = ~7.2:1 (AAA for text, AAA for UI).

## Components (high-level)

The app is small enough that a flat component structure works:

- `<ClueInput>` — clue textarea + length selector (Ark UI NumberInput) + primary button
- `<ModeToggle>` — Ark UI SegmentedControl: Find answer / Find synonym
- `<ResultCard>` — one answer with definition, tappable to expand
- `<ShowMoreButton>` — dashed-border expansion action
- `<RecentSearches>` — list of up to 5 prior searches from localStorage
- `<Page>` — composes the above into the single-page layout

Each component owns its state; data flows top-down via props. No context, no store.

## API Surface

Two endpoints, both `POST` with JSON:

### `POST /api/solve`

Request:
```json
{
  "clue": "Large feline",
  "length": 5,
  "offset": 0
}
```

Response:
```json
{
  "candidates": [
    { "answer": "TIGER", "definition": "A large striped feline.", "source": "db", "confidence": 0.94 },
    { "answer": "LIGER", "definition": "Lion-tiger hybrid.",       "source": "db", "confidence": 0.62 }
  ],
  "hasMore": true
}
```

- `length` can be a single integer or array `[5, 3]` for multi-word.
- `offset` supports pagination for "Show more".
- `source` is `"db"` or `"llm"`, useful for debugging and display differentiation.

### `POST /api/explain`

Request:
```json
{ "clue": "Large feline", "answer": "TIGER" }
```

Response:
```json
{ "explanation": "Tigers are among the largest of the big cats..." }
```

Both endpoints are rate-limited (see Cost Controls).

## Cost Controls

For a broader-elderly-audience scope, unbounded LLM calls are a risk. Mitigations:

1. **DB-first for solve.** Most quick-crossword queries never touch the LLM.
2. **Rate limit per IP.** 30 LLM calls per hour via Vercel KV or Upstash Redis. Enough for a full crossword session, tight enough to block automated abuse.
3. **Cache LLM responses.** Keyed by `(clue, length)` or `(clue, answer)` for explanations. 30-day TTL. Subsequent users asking the same clue get instant free answers.
4. **Maximum output tokens.** Cap explanation responses at ~100 tokens (~75 words). Keeps costs predictable.
5. **Cost budget alerting.** Vercel env var `MONTHLY_LLM_BUDGET_USD` — if exceeded, LLM fallback returns a polite message ("Showing database results only today") instead of calling the API.

Expected monthly cost with moderate traffic (a few hundred users, a few queries each): under £5.

## Error Handling

- **Network error or API timeout on /api/solve:** show a polite retry message, keep the input populated. Do not clear the user's work.
- **LLM failure:** fall back to DB-only results silently; log server-side for monitoring.
- **Empty DB result + LLM unavailable:** show a friendly "Hmm, couldn't find this one. Try rephrasing?" with the input still populated. Suggest trying broader clue text.
- **Rate limit hit:** show "You've used a lot of help today — please try again in an hour." with DB results still served.
- **Input validation:** clue must be 1-200 chars. Length must be 1-30 (single) or an array summing to 1-30 (multi). Client validates first; server re-validates.

Errors never display stack traces or cryptic codes to the user.

## Testing

Aiming for ≥80% coverage, per user's global testing rules.

- **Unit tests (Vitest):**
  - Clue normalisation (lowercase, trim, punctuation)
  - DB query ranking logic
  - Result deduplication and merging
  - Multi-word length parsing ("5, 3" → `[5, 3]`)
  - LocalStorage recent-searches helpers
- **Integration tests:**
  - `/api/solve` with mocked SQLite + mocked LLM (various scenarios: DB-hit, DB-miss-LLM-hit, both-miss, rate-limited)
  - `/api/explain` with mocked LLM + cache
- **E2E tests (Playwright):**
  - Landing → search → results (happy path)
  - Show more answers expansion
  - Mode toggle (clue ↔ synonym)
  - Recent searches persist and replay
  - Keyboard-only navigation (accessibility)
  - Axe-core accessibility audit on each page

## Accessibility

A first-class concern, not a bolt-on:

- All interactive elements reachable by keyboard; visible focus rings at all times.
- Ark UI components ensure proper ARIA roles and announcements.
- Colour is never the only signal (the highlighted primary answer also has a thicker border).
- `prefers-reduced-motion` respected — no animations for users who disable them.
- Base font size respects browser zoom; no `px`-locked layouts that break at 150%.
- Screen-reader-friendly labels on every form element.
- No `autoplay`, no pop-ups, no modals that steal focus.

## Deployment

- **Repo:** single Git repo, Next.js at root.
- **CI:** GitHub Actions — typecheck, lint, unit tests, Playwright E2E on every PR.
- **Deploy:** Vercel — auto-deploy from `main`, preview deploys on PRs.
- **Secrets:** `ANTHROPIC_API_KEY`, `UPSTASH_REDIS_URL`, `UPSTASH_REDIS_TOKEN`, `MONTHLY_LLM_BUDGET_USD` — all in Vercel env vars.
- **DB build:** `pnpm run build:db` as part of CI before `next build`. Downloads datasets, normalises, writes `data/clues.db`. The built DB is committed via Git LFS *or* built fresh in CI (TBD at implementation time).
- **Domain:** TBD (personal subdomain or a cheap `.app` / `.uk` domain).

## Open Questions (to resolve during implementation)

1. Should the app title be visible on the landing page, or omitted entirely for maximum minimalism? Lean: small, top-left, skippable.
2. Git LFS for the SQLite file, or rebuild from source datasets on every CI run? Lean: rebuild — keeps repo lean, datasets are a single download.
3. Do we need a "settings" page at all (font size preference, theme), or is the default good enough? Lean: ship without, add only if grandad asks.
4. When a multi-word length is entered (e.g., "5, 3"), do we query the DB for joined forms too? Lean: yes, normalise by stripping spaces in the answer column.

None of these block starting implementation.
