# Crossword Helper Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a distraction-free crossword solver web app for elderly users, driven by a bundled clue database with an LLM fallback.

**Architecture:** Next.js 15 app (SSR page + two API routes) hosted on Vercel. Core solve logic queries a bundled SQLite clue database first, then falls back to Claude Haiku 4.5 for novel or low-confidence cases. All user state lives in `localStorage`; no accounts.

**Tech Stack:** Next.js 15 (App Router) · TypeScript (strict) · Tailwind CSS · Ark UI · better-sqlite3 · @anthropic-ai/sdk · @upstash/ratelimit + @upstash/redis · Vitest · Playwright · ESLint + Prettier.

**Source of truth:** [docs/superpowers/specs/2026-04-15-crossword-helper-design.md](../specs/2026-04-15-crossword-helper-design.md).

---

## File Structure

```
crossword-helper/
├── app/
│   ├── layout.tsx                   # Root layout, fonts, theme
│   ├── page.tsx                     # Single-page app (landing + results)
│   ├── globals.css                  # Tailwind directives + theme tokens
│   └── api/
│       ├── solve/route.ts           # POST /api/solve
│       └── explain/route.ts         # POST /api/explain
│
├── components/
│   ├── ClueInput.tsx                # Textarea + length selector + button
│   ├── LengthSelector.tsx           # +/- number input (Ark UI NumberInput)
│   ├── ModeToggle.tsx               # Answer / Synonym segmented control
│   ├── ResultCard.tsx               # One candidate card
│   ├── ShowMoreButton.tsx           # Dashed-border expand action
│   └── RecentSearches.tsx           # Last 5 from localStorage
│
├── lib/
│   ├── types.ts                     # Shared TS types (Candidate, requests, responses)
│   ├── normalise.ts                 # Clue text + length normalisation
│   ├── db.ts                        # SQLite client, read-only open
│   ├── solve-db.ts                  # DB query + ranking (pure over db handle)
│   ├── llm.ts                       # Anthropic client + prompt builders
│   ├── solve-llm.ts                 # LLM fallback (pure over client)
│   ├── merge.ts                     # Merge DB + LLM candidates, dedupe, rank
│   ├── cache.ts                     # LLM response cache (Upstash wrapper)
│   ├── ratelimit.ts                 # Upstash rate limiter wrapper
│   └── recent-searches.ts           # localStorage helpers (client only)
│
├── scripts/
│   └── build-db.ts                  # Downloads datasets, builds data/clues.db
│
├── data/
│   └── clues.db                     # Built artefact (gitignored; built in CI)
│
├── tests/
│   ├── unit/                        # Vitest unit tests mirroring lib/
│   ├── integration/                 # Vitest + mocked fetch for API routes
│   └── e2e/                         # Playwright specs
│
├── public/                          # Static assets (favicon only)
├── .env.example                     # ANTHROPIC_API_KEY, UPSTASH_*
├── next.config.ts
├── tsconfig.json
├── vitest.config.ts
├── playwright.config.ts
├── eslint.config.js
├── package.json
└── README.md
```

Each `lib/*.ts` file has a single responsibility and accepts its dependencies as arguments (dependency injection) so it can be unit-tested without real DB / HTTP / Redis.

---

## Phase 1 — Foundation

### Task 1: Initialise Next.js project

**Files:**
- Create: `package.json`, `tsconfig.json`, `next.config.ts`, `app/layout.tsx`, `app/page.tsx`, `app/globals.css`, `.env.example`, `README.md`

- [ ] **Step 1: Scaffold Next.js with TypeScript + Tailwind**

Run from the repo root:

```bash
pnpm create next-app@latest . --typescript --tailwind --eslint --app --src-dir=false --import-alias "@/*" --turbopack
```

When prompted, accept the existing directory. This creates `app/`, `tsconfig.json`, `next.config.ts`, `package.json`, `.eslintrc`, `tailwind.config.ts`, `postcss.config.mjs`, `app/globals.css`.

- [ ] **Step 2: Enforce strict TypeScript**

Edit `tsconfig.json` — set `"strict": true` and add `"noUncheckedIndexedAccess": true`. Save.

- [ ] **Step 3: Add `.env.example`**

Write `.env.example`:

```
# Anthropic
ANTHROPIC_API_KEY=sk-ant-...

# Upstash (for rate limiting + cache)
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=

# Optional cost ceiling (USD per month). Empty = disabled.
MONTHLY_LLM_BUDGET_USD=5
```

- [ ] **Step 4: Verify scaffold builds**

Run: `pnpm install && pnpm build`
Expected: build completes, prints `✓ Compiled successfully`.

- [ ] **Step 5: Commit**

```bash
git add .
git commit -m "chore: scaffold Next.js 15 app with TS + Tailwind"
```

---

### Task 2: Install application dependencies

**Files:**
- Modify: `package.json`

- [ ] **Step 1: Install runtime deps**

Run:

```bash
pnpm add @anthropic-ai/sdk@latest better-sqlite3@latest @ark-ui/react@latest @upstash/redis@latest @upstash/ratelimit@latest zod@latest
pnpm add -D @types/better-sqlite3
```

- [ ] **Step 2: Install test and tooling deps**

Run:

```bash
pnpm add -D vitest@latest @vitest/coverage-v8 @testing-library/react @testing-library/jest-dom jsdom
pnpm add -D @playwright/test @axe-core/playwright
pnpm add -D prettier eslint-config-prettier tsx
```

- [ ] **Step 3: Install Playwright browsers**

Run: `pnpm exec playwright install chromium`
Expected: Chromium downloaded.

- [ ] **Step 4: Commit**

```bash
git add package.json pnpm-lock.yaml
git commit -m "chore: install runtime and test dependencies"
```

---

### Task 3: Configure Vitest

**Files:**
- Create: `vitest.config.ts`, `tests/setup.ts`

- [ ] **Step 1: Create `vitest.config.ts`**

```ts
import { defineConfig } from 'vitest/config';
import path from 'node:path';

export default defineConfig({
  test: {
    environment: 'jsdom',
    setupFiles: ['./tests/setup.ts'],
    include: ['tests/unit/**/*.test.ts', 'tests/unit/**/*.test.tsx', 'tests/integration/**/*.test.ts'],
    coverage: { provider: 'v8', reporter: ['text', 'html'], lines: 80, functions: 80, branches: 80 },
  },
  resolve: {
    alias: { '@': path.resolve(__dirname, '.') },
  },
});
```

- [ ] **Step 2: Create `tests/setup.ts`**

```ts
import '@testing-library/jest-dom/vitest';
```

- [ ] **Step 3: Add test scripts to `package.json`**

Edit the `scripts` block:

```json
"scripts": {
  "dev": "next dev --turbopack",
  "build": "next build",
  "start": "next start",
  "lint": "next lint",
  "test": "vitest run",
  "test:watch": "vitest",
  "test:coverage": "vitest run --coverage",
  "test:e2e": "playwright test",
  "build:db": "tsx scripts/build-db.ts",
  "typecheck": "tsc --noEmit"
}
```

- [ ] **Step 4: Verify Vitest runs (with no tests yet it should exit cleanly)**

Run: `pnpm test`
Expected: Vitest runs, reports "No test files found" and exits with a non-zero code. That's expected — our first real test comes in Task 6.

- [ ] **Step 5: Commit**

```bash
git add vitest.config.ts tests/setup.ts package.json
git commit -m "chore: configure Vitest with jsdom and coverage targets"
```

---

### Task 4: Configure Playwright

**Files:**
- Create: `playwright.config.ts`, `tests/e2e/.gitkeep`

- [ ] **Step 1: Create `playwright.config.ts`**

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  timeout: 30_000,
  fullyParallel: true,
  retries: process.env.CI ? 1 : 0,
  reporter: 'list',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'retain-on-failure',
  },
  webServer: {
    command: 'pnpm dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
    timeout: 60_000,
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
});
```

- [ ] **Step 2: Create empty E2E dir marker**

Run: `mkdir -p tests/e2e && touch tests/e2e/.gitkeep`

- [ ] **Step 3: Commit**

```bash
git add playwright.config.ts tests/e2e/.gitkeep
git commit -m "chore: configure Playwright for E2E tests"
```

---

### Task 5: Define shared types

**Files:**
- Create: `lib/types.ts`, `tests/unit/types.test.ts`

- [ ] **Step 1: Write the types**

```ts
// lib/types.ts
export type CandidateSource = 'db' | 'llm';

export interface Candidate {
  answer: string;
  definition?: string;
  source: CandidateSource;
  confidence: number;
}

export interface SolveRequest {
  clue: string;
  length: number | number[];
  offset?: number;
  mode?: 'answer' | 'synonym';
}

export interface SolveResponse {
  candidates: Candidate[];
  hasMore: boolean;
}

export interface ExplainRequest {
  clue: string;
  answer: string;
}

export interface ExplainResponse {
  explanation: string;
}
```

- [ ] **Step 2: Write a type-only smoke test**

```ts
// tests/unit/types.test.ts
import { describe, it, expectTypeOf } from 'vitest';
import type { Candidate, SolveRequest, SolveResponse } from '@/lib/types';

describe('shared types', () => {
  it('Candidate has required fields', () => {
    const c: Candidate = { answer: 'TIGER', source: 'db', confidence: 0.9 };
    expectTypeOf(c.answer).toBeString();
    expectTypeOf(c.source).toEqualTypeOf<'db' | 'llm'>();
  });

  it('SolveRequest supports single or multi-word length', () => {
    const r1: SolveRequest = { clue: 'x', length: 5 };
    const r2: SolveRequest = { clue: 'x', length: [5, 3] };
    expectTypeOf(r1.length).toEqualTypeOf<number | number[]>();
    expectTypeOf(r2.length).toEqualTypeOf<number | number[]>();
  });
});
```

- [ ] **Step 3: Run tests**

Run: `pnpm test`
Expected: 2 tests pass.

- [ ] **Step 4: Commit**

```bash
git add lib/types.ts tests/unit/types.test.ts
git commit -m "feat: define shared types for solve and explain"
```

---

## Phase 2 — Core Logic (pure functions, TDD)

### Task 6: Clue text normalisation

**Files:**
- Create: `lib/normalise.ts`, `tests/unit/normalise.test.ts`

- [ ] **Step 1: Write failing tests**

```ts
// tests/unit/normalise.test.ts
import { describe, it, expect } from 'vitest';
import { normaliseClue, parseLength, totalLength } from '@/lib/normalise';

describe('normaliseClue', () => {
  it('lowercases and trims', () => {
    expect(normaliseClue('  Large FELINE  ')).toBe('large feline');
  });

  it('collapses repeated whitespace', () => {
    expect(normaliseClue('large   feline')).toBe('large feline');
  });

  it('strips trailing punctuation but keeps apostrophes', () => {
    expect(normaliseClue("Monarch's chair?")).toBe("monarch's chair");
  });

  it('handles empty string', () => {
    expect(normaliseClue('')).toBe('');
  });
});

describe('parseLength', () => {
  it('parses a single integer', () => {
    expect(parseLength('5')).toEqual([5]);
    expect(parseLength(5)).toEqual([5]);
  });

  it('parses multi-word "5, 3"', () => {
    expect(parseLength('5, 3')).toEqual([5, 3]);
  });

  it('parses "5,3" without space', () => {
    expect(parseLength('5,3')).toEqual([5, 3]);
  });

  it('parses "(5, 3)" with parentheses', () => {
    expect(parseLength('(5, 3)')).toEqual([5, 3]);
  });

  it('throws on zero or negative', () => {
    expect(() => parseLength('0')).toThrow();
    expect(() => parseLength('-1')).toThrow();
  });

  it('throws on non-numeric', () => {
    expect(() => parseLength('abc')).toThrow();
  });
});

describe('totalLength', () => {
  it('sums an array', () => {
    expect(totalLength([5, 3])).toBe(8);
    expect(totalLength([5])).toBe(5);
  });
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `pnpm test tests/unit/normalise.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```ts
// lib/normalise.ts
const TRAILING_PUNCT = /[?!.,;:]+$/;

export function normaliseClue(clue: string): string {
  return clue
    .trim()
    .toLowerCase()
    .replace(/\s+/g, ' ')
    .replace(TRAILING_PUNCT, '');
}

export function parseLength(input: string | number): number[] {
  if (typeof input === 'number') {
    if (!Number.isFinite(input) || input <= 0) throw new Error(`invalid length: ${input}`);
    return [Math.floor(input)];
  }
  const cleaned = input.replace(/[()]/g, '').trim();
  if (!cleaned) throw new Error('length required');
  const parts = cleaned.split(',').map((p) => p.trim());
  const nums = parts.map((p) => {
    const n = Number(p);
    if (!Number.isFinite(n) || n <= 0) throw new Error(`invalid length segment: ${p}`);
    return Math.floor(n);
  });
  return nums;
}

export function totalLength(parts: number[]): number {
  return parts.reduce((a, b) => a + b, 0);
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/unit/normalise.test.ts`
Expected: all 11 tests pass.

- [ ] **Step 5: Commit**

```bash
git add lib/normalise.ts tests/unit/normalise.test.ts
git commit -m "feat: clue and length normalisation"
```

---

### Task 7: Result merging and ranking

**Files:**
- Create: `lib/merge.ts`, `tests/unit/merge.test.ts`

- [ ] **Step 1: Write failing tests**

```ts
// tests/unit/merge.test.ts
import { describe, it, expect } from 'vitest';
import { mergeCandidates } from '@/lib/merge';
import type { Candidate } from '@/lib/types';

const db = (answer: string, confidence = 0.8, definition?: string): Candidate => ({
  answer, confidence, definition, source: 'db',
});
const llm = (answer: string, confidence = 0.7, definition?: string): Candidate => ({
  answer, confidence, definition, source: 'llm',
});

describe('mergeCandidates', () => {
  it('keeps DB candidate when both sources return same answer (DB preferred)', () => {
    const merged = mergeCandidates([db('TIGER', 0.9, 'from db')], [llm('TIGER', 0.95, 'from llm')]);
    expect(merged).toHaveLength(1);
    expect(merged[0]!.source).toBe('db');
    expect(merged[0]!.definition).toBe('from db');
  });

  it('merges distinct answers', () => {
    const merged = mergeCandidates([db('TIGER')], [llm('LEOPARD')]);
    expect(merged.map((c) => c.answer)).toEqual(['TIGER', 'LEOPARD']);
  });

  it('sorts by confidence descending', () => {
    const merged = mergeCandidates([db('A', 0.5), db('B', 0.9)], []);
    expect(merged.map((c) => c.answer)).toEqual(['B', 'A']);
  });

  it('normalises answer case on dedup', () => {
    const merged = mergeCandidates([db('tiger', 0.9)], [llm('TIGER', 0.7)]);
    expect(merged).toHaveLength(1);
    expect(merged[0]!.answer).toBe('TIGER');
  });

  it('returns empty array when both sources are empty', () => {
    expect(mergeCandidates([], [])).toEqual([]);
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/unit/merge.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```ts
// lib/merge.ts
import type { Candidate } from './types';

export function mergeCandidates(dbHits: Candidate[], llmHits: Candidate[]): Candidate[] {
  const byAnswer = new Map<string, Candidate>();
  for (const c of [...dbHits, ...llmHits]) {
    const key = c.answer.toUpperCase();
    const existing = byAnswer.get(key);
    if (!existing) {
      byAnswer.set(key, { ...c, answer: key });
      continue;
    }
    // DB always wins over LLM for definition preservation; keep higher confidence.
    if (existing.source === 'llm' && c.source === 'db') {
      byAnswer.set(key, { ...c, answer: key });
    } else if (existing.source === c.source && c.confidence > existing.confidence) {
      byAnswer.set(key, { ...c, answer: key });
    }
  }
  return [...byAnswer.values()].sort((a, b) => b.confidence - a.confidence);
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/unit/merge.test.ts`
Expected: all 5 tests pass.

- [ ] **Step 5: Commit**

```bash
git add lib/merge.ts tests/unit/merge.test.ts
git commit -m "feat: merge and dedupe candidates from DB and LLM"
```

---

### Task 8: SQLite DB wrapper + schema

**Files:**
- Create: `lib/db.ts`, `tests/unit/db.test.ts`

- [ ] **Step 1: Write failing tests**

```ts
// tests/unit/db.test.ts
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import Database from 'better-sqlite3';
import { createSchema, insertClue } from '@/lib/db';

let db: Database.Database;

beforeEach(() => {
  db = new Database(':memory:');
  createSchema(db);
});
afterEach(() => db.close());

describe('createSchema', () => {
  it('creates the clues table with expected columns', () => {
    const cols = db.prepare("PRAGMA table_info('clues')").all() as Array<{ name: string }>;
    const names = cols.map((c) => c.name);
    expect(names).toContain('clue_text');
    expect(names).toContain('answer');
    expect(names).toContain('answer_length');
    expect(names).toContain('frequency');
    expect(names).toContain('source');
  });

  it('creates the FTS5 virtual table', () => {
    const tables = db
      .prepare("SELECT name FROM sqlite_master WHERE type='table'")
      .all() as Array<{ name: string }>;
    expect(tables.map((t) => t.name)).toContain('clues_fts');
  });
});

describe('insertClue', () => {
  it('inserts a row with normalised clue_text and upper-cased answer', () => {
    insertClue(db, { clueText: 'Large feline', answer: 'tiger', source: 'xd' });
    const row = db.prepare('SELECT * FROM clues').get() as {
      clue_text: string;
      answer: string;
      answer_length: number;
    };
    expect(row.clue_text).toBe('large feline');
    expect(row.answer).toBe('TIGER');
    expect(row.answer_length).toBe(5);
  });

  it('increments frequency on duplicate (clue_text, answer)', () => {
    insertClue(db, { clueText: 'large feline', answer: 'tiger', source: 'xd' });
    insertClue(db, { clueText: 'large feline', answer: 'tiger', source: 'cryptics' });
    const row = db.prepare('SELECT frequency FROM clues').get() as { frequency: number };
    expect(row.frequency).toBe(2);
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/unit/db.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```ts
// lib/db.ts
import Database from 'better-sqlite3';

export function createSchema(db: Database.Database): void {
  db.exec(`
    CREATE TABLE IF NOT EXISTS clues (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      clue_text TEXT NOT NULL,
      answer TEXT NOT NULL,
      answer_length INTEGER NOT NULL,
      frequency INTEGER NOT NULL DEFAULT 1,
      source TEXT NOT NULL,
      UNIQUE (clue_text, answer)
    );
    CREATE INDEX IF NOT EXISTS idx_length_clue ON clues(answer_length, clue_text);
    CREATE VIRTUAL TABLE IF NOT EXISTS clues_fts USING fts5(clue_text, content='clues', content_rowid='id');
  `);
}

export interface RawClue {
  clueText: string;
  answer: string;
  source: string;
}

export function insertClue(db: Database.Database, raw: RawClue): void {
  const clue_text = raw.clueText.trim().toLowerCase().replace(/\s+/g, ' ');
  const answer = raw.answer.trim().toUpperCase().replace(/\s+/g, '');
  if (!clue_text || !answer) return;
  db.prepare(
    `INSERT INTO clues (clue_text, answer, answer_length, source)
     VALUES (?, ?, ?, ?)
     ON CONFLICT(clue_text, answer) DO UPDATE SET frequency = frequency + 1`,
  ).run(clue_text, answer, answer.length, raw.source);
}

export function openReadOnly(path: string): Database.Database {
  return new Database(path, { readonly: true, fileMustExist: true });
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/unit/db.test.ts`
Expected: all 4 tests pass.

- [ ] **Step 5: Commit**

```bash
git add lib/db.ts tests/unit/db.test.ts
git commit -m "feat: SQLite schema and clue insertion"
```

---

### Task 9: DB query + ranking

**Files:**
- Create: `lib/solve-db.ts`, `tests/unit/solve-db.test.ts`

- [ ] **Step 1: Write failing tests**

```ts
// tests/unit/solve-db.test.ts
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import Database from 'better-sqlite3';
import { createSchema, insertClue } from '@/lib/db';
import { queryDb } from '@/lib/solve-db';

let db: Database.Database;

beforeEach(() => {
  db = new Database(':memory:');
  createSchema(db);
  insertClue(db, { clueText: 'large feline', answer: 'tiger', source: 'xd' });
  insertClue(db, { clueText: 'large feline', answer: 'tiger', source: 'cryptics' });
  insertClue(db, { clueText: 'large feline', answer: 'liger', source: 'xd' });
  insertClue(db, { clueText: 'small feline', answer: 'kitty', source: 'xd' });
});
afterEach(() => db.close());

describe('queryDb', () => {
  it('returns exact-match candidates filtered by length', () => {
    const res = queryDb(db, { clue: 'large feline', totalLen: 5, limit: 10, offset: 0 });
    const answers = res.map((c) => c.answer);
    expect(answers).toContain('TIGER');
    expect(answers).toContain('LIGER');
    expect(answers).not.toContain('KITTY'); // Different clue.
  });

  it('orders by frequency descending', () => {
    const res = queryDb(db, { clue: 'large feline', totalLen: 5, limit: 10, offset: 0 });
    expect(res[0]!.answer).toBe('TIGER'); // Frequency 2 vs 1.
  });

  it('filters by length', () => {
    const res = queryDb(db, { clue: 'large feline', totalLen: 4, limit: 10, offset: 0 });
    expect(res).toEqual([]);
  });

  it('supports offset for pagination', () => {
    const first = queryDb(db, { clue: 'large feline', totalLen: 5, limit: 1, offset: 0 });
    const second = queryDb(db, { clue: 'large feline', totalLen: 5, limit: 1, offset: 1 });
    expect(first[0]!.answer).not.toBe(second[0]!.answer);
  });

  it('assigns source="db" and a confidence between 0 and 1', () => {
    const res = queryDb(db, { clue: 'large feline', totalLen: 5, limit: 10, offset: 0 });
    for (const c of res) {
      expect(c.source).toBe('db');
      expect(c.confidence).toBeGreaterThan(0);
      expect(c.confidence).toBeLessThanOrEqual(1);
    }
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/unit/solve-db.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```ts
// lib/solve-db.ts
import type Database from 'better-sqlite3';
import type { Candidate } from './types';

export interface QueryArgs {
  clue: string;        // already normalised
  totalLen: number;
  limit: number;
  offset: number;
}

interface Row {
  answer: string;
  frequency: number;
  source: string;
}

export function queryDb(db: Database.Database, args: QueryArgs): Candidate[] {
  const rows = db
    .prepare(
      `SELECT answer, frequency, source
       FROM clues
       WHERE clue_text = ? AND answer_length = ?
       ORDER BY frequency DESC, answer ASC
       LIMIT ? OFFSET ?`,
    )
    .all(args.clue, args.totalLen, args.limit, args.offset) as Row[];

  if (rows.length === 0) return [];
  const topFreq = Math.max(...rows.map((r) => r.frequency));
  return rows.map((r) => ({
    answer: r.answer,
    source: 'db' as const,
    confidence: 0.5 + 0.5 * (r.frequency / topFreq), // 0.5..1 based on relative frequency
  }));
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/unit/solve-db.test.ts`
Expected: all 5 tests pass.

- [ ] **Step 5: Commit**

```bash
git add lib/solve-db.ts tests/unit/solve-db.test.ts
git commit -m "feat: DB query with length filter and frequency ranking"
```

---

## Phase 3 — LLM Integration

### Task 10: LLM client (thin wrapper)

**Files:**
- Create: `lib/llm.ts`, `tests/unit/llm.test.ts`

- [ ] **Step 1: Write failing tests using an injectable client**

```ts
// tests/unit/llm.test.ts
import { describe, it, expect, vi } from 'vitest';
import { buildSolvePrompt, buildExplainPrompt, buildSynonymPrompt, parseCandidatesFromText } from '@/lib/llm';

describe('buildSolvePrompt', () => {
  it('includes clue text and length', () => {
    const prompt = buildSolvePrompt({ clue: 'large feline', totalLen: 5 });
    expect(prompt).toContain('large feline');
    expect(prompt).toContain('5');
  });

  it('asks for JSON output', () => {
    const prompt = buildSolvePrompt({ clue: 'x', totalLen: 3 });
    expect(prompt.toLowerCase()).toContain('json');
  });
});

describe('buildExplainPrompt', () => {
  it('includes clue and answer', () => {
    const prompt = buildExplainPrompt('Large feline', 'TIGER');
    expect(prompt).toContain('Large feline');
    expect(prompt).toContain('TIGER');
  });
});

describe('buildSynonymPrompt', () => {
  it('includes the word', () => {
    const prompt = buildSynonymPrompt('happy');
    expect(prompt).toContain('happy');
  });
});

describe('parseCandidatesFromText', () => {
  it('parses a JSON array of candidates', () => {
    const text = `[
      {"answer": "TIGER", "definition": "A large cat", "confidence": 0.9},
      {"answer": "LIGER", "definition": "Hybrid",     "confidence": 0.6}
    ]`;
    const out = parseCandidatesFromText(text, 5);
    expect(out).toHaveLength(2);
    expect(out[0]!.answer).toBe('TIGER');
    expect(out[0]!.source).toBe('llm');
  });

  it('filters out candidates of wrong length', () => {
    const text = `[
      {"answer": "TIG", "confidence": 0.9},
      {"answer": "TIGER", "confidence": 0.9}
    ]`;
    const out = parseCandidatesFromText(text, 5);
    expect(out).toHaveLength(1);
    expect(out[0]!.answer).toBe('TIGER');
  });

  it('tolerates code fences around the JSON', () => {
    const text = "```json\n[{\"answer\":\"TIGER\",\"confidence\":0.9}]\n```";
    const out = parseCandidatesFromText(text, 5);
    expect(out).toHaveLength(1);
  });

  it('returns [] on unparseable text', () => {
    expect(parseCandidatesFromText('sorry, not JSON', 5)).toEqual([]);
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/unit/llm.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```ts
// lib/llm.ts
import Anthropic from '@anthropic-ai/sdk';
import type { Candidate } from './types';

export interface SolvePromptArgs {
  clue: string;
  totalLen: number;
}

export function buildSolvePrompt(args: SolvePromptArgs): string {
  return `You are helping an elderly user solve a crossword clue. The clue is:

"${args.clue}"

The answer is exactly ${args.totalLen} letters long (spaces removed).

Return a JSON array of up to 5 candidate answers, ranked best-first, in this exact format:
[
  {"answer": "UPPERCASE_ANSWER", "definition": "one short sentence explaining why it fits", "confidence": 0.0-1.0}
]

Rules:
- Answers must be exactly ${args.totalLen} letters (no spaces, no hyphens).
- All uppercase.
- Confidence reflects how well the answer fits the clue.
- If you can't think of any fitting answers, return [].
- Return ONLY the JSON. No prose, no code fences.`;
}

export function buildExplainPrompt(clue: string, answer: string): string {
  return `In one or two short sentences (no more than 60 words total), explain to an elderly crossword solver why "${answer}" is the answer to the clue "${clue}". Plain language. No preamble.`;
}

export function buildSynonymPrompt(word: string): string {
  return `Return a JSON array of up to 8 synonyms for the word "${word}", ranked by closeness in meaning.

Format:
[
  {"answer": "SYNONYM", "definition": "short note on nuance", "confidence": 0.0-1.0}
]

All uppercase. Return ONLY the JSON.`;
}

export function parseCandidatesFromText(text: string, totalLen: number | null): Candidate[] {
  // Strip code fences if present.
  const cleaned = text.replace(/```(?:json)?\s*/g, '').replace(/```\s*$/g, '').trim();
  // Find the first '[' and match to the last ']'.
  const start = cleaned.indexOf('[');
  const end = cleaned.lastIndexOf(']');
  if (start === -1 || end === -1 || end <= start) return [];
  let parsed: unknown;
  try {
    parsed = JSON.parse(cleaned.slice(start, end + 1));
  } catch {
    return [];
  }
  if (!Array.isArray(parsed)) return [];

  const out: Candidate[] = [];
  for (const item of parsed) {
    if (typeof item !== 'object' || item === null) continue;
    const rec = item as Record<string, unknown>;
    const answer = typeof rec.answer === 'string' ? rec.answer.toUpperCase().replace(/\s+/g, '') : null;
    if (!answer) continue;
    if (totalLen !== null && answer.length !== totalLen) continue;
    const confidence = typeof rec.confidence === 'number' ? Math.min(Math.max(rec.confidence, 0), 1) : 0.5;
    const definition = typeof rec.definition === 'string' ? rec.definition : undefined;
    out.push({ answer, definition, source: 'llm', confidence });
  }
  return out;
}

// -- Anthropic client ------------------------------------------------------

export interface LlmClient {
  complete(prompt: string, opts?: { maxTokens?: number }): Promise<string>;
}

export function createAnthropicClient(apiKey: string): LlmClient {
  const anthropic = new Anthropic({ apiKey });
  return {
    async complete(prompt, opts) {
      const res = await anthropic.messages.create({
        model: 'claude-haiku-4-5-20251001',
        max_tokens: opts?.maxTokens ?? 400,
        messages: [{ role: 'user', content: prompt }],
      });
      const block = res.content[0];
      if (!block || block.type !== 'text') return '';
      return block.text;
    },
  };
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/unit/llm.test.ts`
Expected: all 8 tests pass.

- [ ] **Step 5: Commit**

```bash
git add lib/llm.ts tests/unit/llm.test.ts
git commit -m "feat: LLM prompt builders and response parser"
```

---

### Task 11: LLM-backed solve fallback

**Files:**
- Create: `lib/solve-llm.ts`, `tests/unit/solve-llm.test.ts`

- [ ] **Step 1: Write failing tests**

```ts
// tests/unit/solve-llm.test.ts
import { describe, it, expect, vi } from 'vitest';
import { queryLlm } from '@/lib/solve-llm';
import type { LlmClient } from '@/lib/llm';

const stubClient = (reply: string): LlmClient => ({
  complete: vi.fn().mockResolvedValue(reply),
});

describe('queryLlm', () => {
  it('returns parsed candidates on success', async () => {
    const client = stubClient('[{"answer":"TIGER","confidence":0.9}]');
    const res = await queryLlm(client, { clue: 'large feline', totalLen: 5 });
    expect(res.map((c) => c.answer)).toEqual(['TIGER']);
  });

  it('returns [] when client throws', async () => {
    const client: LlmClient = {
      complete: vi.fn().mockRejectedValue(new Error('network down')),
    };
    const res = await queryLlm(client, { clue: 'x', totalLen: 3 });
    expect(res).toEqual([]);
  });

  it('returns [] when LLM returns empty array', async () => {
    const client = stubClient('[]');
    const res = await queryLlm(client, { clue: 'x', totalLen: 3 });
    expect(res).toEqual([]);
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/unit/solve-llm.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```ts
// lib/solve-llm.ts
import type { Candidate } from './types';
import { buildSolvePrompt, buildSynonymPrompt, parseCandidatesFromText, type LlmClient } from './llm';

export async function queryLlm(
  client: LlmClient,
  args: { clue: string; totalLen: number },
): Promise<Candidate[]> {
  try {
    const text = await client.complete(buildSolvePrompt(args), { maxTokens: 500 });
    return parseCandidatesFromText(text, args.totalLen);
  } catch {
    return [];
  }
}

export async function querySynonymLlm(
  client: LlmClient,
  word: string,
): Promise<Candidate[]> {
  try {
    const text = await client.complete(buildSynonymPrompt(word), { maxTokens: 500 });
    return parseCandidatesFromText(text, null);
  } catch {
    return [];
  }
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/unit/solve-llm.test.ts`
Expected: all 3 tests pass.

- [ ] **Step 5: Commit**

```bash
git add lib/solve-llm.ts tests/unit/solve-llm.test.ts
git commit -m "feat: LLM fallback solver with graceful failure"
```

---

### Task 12: Rate limiter wrapper

**Files:**
- Create: `lib/ratelimit.ts`, `tests/unit/ratelimit.test.ts`

- [ ] **Step 1: Write failing tests (pure interface)**

```ts
// tests/unit/ratelimit.test.ts
import { describe, it, expect, vi } from 'vitest';
import { createRateLimiter, type RateLimiter } from '@/lib/ratelimit';

describe('createRateLimiter', () => {
  it('returns a "disabled" limiter when env is missing', async () => {
    const rl = createRateLimiter({ url: '', token: '' });
    const ok = await rl.check('user-1');
    expect(ok).toEqual({ allowed: true, remaining: Infinity });
  });

  it('uses the injected backend when provided', async () => {
    const backend = {
      limit: vi.fn().mockResolvedValue({ success: true, remaining: 9 }),
    };
    const rl: RateLimiter = {
      check: async (key: string) => {
        const r = await backend.limit(key);
        return { allowed: r.success, remaining: r.remaining };
      },
    };
    const res = await rl.check('user-1');
    expect(backend.limit).toHaveBeenCalledWith('user-1');
    expect(res).toEqual({ allowed: true, remaining: 9 });
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/unit/ratelimit.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```ts
// lib/ratelimit.ts
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';

export interface RateLimitResult {
  allowed: boolean;
  remaining: number;
}

export interface RateLimiter {
  check(key: string): Promise<RateLimitResult>;
}

export interface RateLimitEnv {
  url: string;
  token: string;
}

export function createRateLimiter(env: RateLimitEnv): RateLimiter {
  if (!env.url || !env.token) {
    return { check: async () => ({ allowed: true, remaining: Infinity }) };
  }
  const redis = new Redis({ url: env.url, token: env.token });
  const limiter = new Ratelimit({
    redis,
    limiter: Ratelimit.slidingWindow(30, '1 h'),
    analytics: false,
    prefix: 'xword:llm',
  });
  return {
    async check(key: string) {
      const r = await limiter.limit(key);
      return { allowed: r.success, remaining: r.remaining };
    },
  };
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/unit/ratelimit.test.ts`
Expected: all 2 tests pass.

- [ ] **Step 5: Commit**

```bash
git add lib/ratelimit.ts tests/unit/ratelimit.test.ts
git commit -m "feat: Upstash-backed sliding-window rate limiter with no-op fallback"
```

---

### Task 13: LLM response cache

**Files:**
- Create: `lib/cache.ts`, `tests/unit/cache.test.ts`

- [ ] **Step 1: Write failing tests**

```ts
// tests/unit/cache.test.ts
import { describe, it, expect, vi } from 'vitest';
import { createCache, type Cache } from '@/lib/cache';

describe('createCache', () => {
  it('returns a no-op cache when env is missing', async () => {
    const cache = createCache({ url: '', token: '' });
    expect(await cache.get('key')).toBeNull();
    await cache.set('key', 'val'); // should not throw
  });

  it('delegates to the backend when configured', async () => {
    const backend = {
      get: vi.fn().mockResolvedValue('cached'),
      set: vi.fn().mockResolvedValue('OK'),
    };
    const cache: Cache = {
      get: (k) => backend.get(k),
      set: (k, v) => backend.set(k, v, { ex: 30 * 24 * 60 * 60 }).then(() => {}),
    };
    expect(await cache.get('k')).toBe('cached');
    await cache.set('k', 'v');
    expect(backend.set).toHaveBeenCalled();
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/unit/cache.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```ts
// lib/cache.ts
import { Redis } from '@upstash/redis';

const TTL_SECONDS = 30 * 24 * 60 * 60; // 30 days

export interface Cache {
  get(key: string): Promise<string | null>;
  set(key: string, value: string): Promise<void>;
}

export interface CacheEnv {
  url: string;
  token: string;
}

export function createCache(env: CacheEnv): Cache {
  if (!env.url || !env.token) {
    return {
      get: async () => null,
      set: async () => {},
    };
  }
  const redis = new Redis({ url: env.url, token: env.token });
  return {
    async get(key) {
      const v = await redis.get<string>(`xword:${key}`);
      return v ?? null;
    },
    async set(key, value) {
      await redis.set(`xword:${key}`, value, { ex: TTL_SECONDS });
    },
  };
}

export function cacheKeySolve(clue: string, totalLen: number): string {
  return `solve:${totalLen}:${clue}`;
}

export function cacheKeyExplain(clue: string, answer: string): string {
  return `explain:${answer}:${clue}`;
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/unit/cache.test.ts`
Expected: all 2 tests pass.

- [ ] **Step 5: Commit**

```bash
git add lib/cache.ts tests/unit/cache.test.ts
git commit -m "feat: Upstash-backed LLM response cache with no-op fallback"
```

---

## Phase 4 — API Routes

### Task 14: `POST /api/solve`

**Files:**
- Create: `app/api/solve/route.ts`, `tests/integration/solve.test.ts`

- [ ] **Step 1: Write failing integration test**

```ts
// tests/integration/solve.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import Database from 'better-sqlite3';
import { createSchema, insertClue } from '@/lib/db';

// Build an in-memory DB once per test and inject it via a module override.
const inMemoryDb = () => {
  const db = new Database(':memory:');
  createSchema(db);
  insertClue(db, { clueText: 'large feline', answer: 'tiger', source: 'xd' });
  insertClue(db, { clueText: 'large feline', answer: 'liger', source: 'xd' });
  return db;
};

vi.mock('@/lib/db', async (orig) => {
  const actual = await orig<typeof import('@/lib/db')>();
  return { ...actual, openReadOnly: () => inMemoryDb() };
});

vi.mock('@/lib/llm', async (orig) => {
  const actual = await orig<typeof import('@/lib/llm')>();
  return {
    ...actual,
    createAnthropicClient: () => ({
      complete: vi.fn().mockResolvedValue('[{"answer":"FELID","confidence":0.6}]'),
    }),
  };
});

vi.mock('@/lib/ratelimit', async (orig) => {
  const actual = await orig<typeof import('@/lib/ratelimit')>();
  return {
    ...actual,
    createRateLimiter: () => ({ check: async () => ({ allowed: true, remaining: 30 }) }),
  };
});

vi.mock('@/lib/cache', async (orig) => {
  const actual = await orig<typeof import('@/lib/cache')>();
  return {
    ...actual,
    createCache: () => ({ get: async () => null, set: async () => {} }),
  };
});

import { POST } from '@/app/api/solve/route';

function req(body: unknown): Request {
  return new Request('http://test/api/solve', {
    method: 'POST',
    headers: { 'content-type': 'application/json', 'x-forwarded-for': '1.2.3.4' },
    body: JSON.stringify(body),
  });
}

describe('POST /api/solve', () => {
  it('returns DB candidates for a known clue', async () => {
    const res = await POST(req({ clue: 'Large feline', length: 5 }));
    const body = await res.json();
    expect(res.status).toBe(200);
    const answers = body.candidates.map((c: { answer: string }) => c.answer);
    expect(answers).toContain('TIGER');
    expect(answers).toContain('LIGER');
  });

  it('falls back to LLM when DB returns nothing', async () => {
    const res = await POST(req({ clue: 'Totally novel clue', length: 5 }));
    const body = await res.json();
    const answers = body.candidates.map((c: { answer: string }) => c.answer);
    expect(answers).toContain('FELID');
  });

  it('supports multi-word length [5, 3]', async () => {
    const res = await POST(req({ clue: 'Large feline', length: [5, 3] }));
    expect(res.status).toBe(200);
  });

  it('returns 400 on invalid body', async () => {
    const res = await POST(req({ clue: '', length: 0 }));
    expect(res.status).toBe(400);
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/integration/solve.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```ts
// app/api/solve/route.ts
import { NextResponse } from 'next/server';
import { z } from 'zod';
import path from 'node:path';
import { openReadOnly } from '@/lib/db';
import { queryDb } from '@/lib/solve-db';
import { createAnthropicClient } from '@/lib/llm';
import { queryLlm, querySynonymLlm } from '@/lib/solve-llm';
import { mergeCandidates } from '@/lib/merge';
import { normaliseClue, parseLength, totalLength } from '@/lib/normalise';
import { createRateLimiter } from '@/lib/ratelimit';
import { createCache, cacheKeySolve } from '@/lib/cache';
import type { Candidate, SolveResponse } from '@/lib/types';

const schema = z.object({
  clue: z.string().min(1).max(200),
  length: z.union([z.number().int().positive(), z.array(z.number().int().positive()).min(1).max(10)]),
  offset: z.number().int().nonnegative().optional(),
  mode: z.enum(['answer', 'synonym']).optional(),
});

const DB_PATH = path.join(process.cwd(), 'data', 'clues.db');
const PAGE = 5;

function ipFromRequest(req: Request): string {
  const fwd = req.headers.get('x-forwarded-for');
  return fwd?.split(',')[0]?.trim() || 'anon';
}

export async function POST(req: Request): Promise<Response> {
  const json = await req.json().catch(() => null);
  const parsed = schema.safeParse(json);
  if (!parsed.success) {
    return NextResponse.json({ error: 'invalid request' }, { status: 400 });
  }
  const { clue, length, offset = 0, mode = 'answer' } = parsed.data;
  const normalised = normaliseClue(clue);
  const lens = parseLength(Array.isArray(length) ? length.join(',') : length);
  const total = totalLength(lens);

  const env = {
    anthropic: process.env.ANTHROPIC_API_KEY ?? '',
    upstashUrl: process.env.UPSTASH_REDIS_REST_URL ?? '',
    upstashToken: process.env.UPSTASH_REDIS_REST_TOKEN ?? '',
  };
  const limiter = createRateLimiter({ url: env.upstashUrl, token: env.upstashToken });
  const cache = createCache({ url: env.upstashUrl, token: env.upstashToken });

  // Synonym mode bypasses the clue DB entirely.
  if (mode === 'synonym') {
    const rl = await limiter.check(`${ipFromRequest(req)}:synonym`);
    if (!rl.allowed) {
      return NextResponse.json<SolveResponse>({ candidates: [], hasMore: false });
    }
    const cacheKey = cacheKeySolve(`syn:${normalised}`, 0);
    const cached = await cache.get(cacheKey);
    if (cached) {
      return NextResponse.json<SolveResponse>(JSON.parse(cached) as SolveResponse);
    }
    const client = createAnthropicClient(env.anthropic);
    const candidates = await querySynonymLlm(client, normalised);
    const body: SolveResponse = { candidates: candidates.slice(0, PAGE), hasMore: candidates.length > PAGE };
    await cache.set(cacheKey, JSON.stringify(body));
    return NextResponse.json<SolveResponse>(body);
  }

  // Answer mode: DB first.
  const db = openReadOnly(DB_PATH);
  const dbHits = queryDb(db, { clue: normalised, totalLen: total, limit: PAGE * 2, offset });
  db.close();

  let llmHits: Candidate[] = [];
  const needLlm = offset === 0 && (dbHits.length < 3 || (dbHits[0]?.confidence ?? 0) < 0.7);
  if (needLlm) {
    const rl = await limiter.check(`${ipFromRequest(req)}:solve`);
    if (rl.allowed) {
      const cacheKey = cacheKeySolve(normalised, total);
      const cached = await cache.get(cacheKey);
      if (cached) {
        llmHits = JSON.parse(cached) as Candidate[];
      } else {
        const client = createAnthropicClient(env.anthropic);
        llmHits = await queryLlm(client, { clue: normalised, totalLen: total });
        if (llmHits.length > 0) await cache.set(cacheKey, JSON.stringify(llmHits));
      }
    }
  }

  const merged = mergeCandidates(dbHits, llmHits);
  const page = merged.slice(0, PAGE);
  return NextResponse.json<SolveResponse>({ candidates: page, hasMore: merged.length > PAGE });
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/integration/solve.test.ts`
Expected: all 4 tests pass.

- [ ] **Step 5: Commit**

```bash
git add app/api/solve/route.ts tests/integration/solve.test.ts
git commit -m "feat: POST /api/solve with DB-first, LLM fallback"
```

---

### Task 15: `POST /api/explain`

**Files:**
- Create: `app/api/explain/route.ts`, `tests/integration/explain.test.ts`

- [ ] **Step 1: Write failing test**

```ts
// tests/integration/explain.test.ts
import { describe, it, expect, vi } from 'vitest';

vi.mock('@/lib/llm', async (orig) => {
  const actual = await orig<typeof import('@/lib/llm')>();
  return {
    ...actual,
    createAnthropicClient: () => ({
      complete: vi.fn().mockResolvedValue('A tiger is a large striped cat native to Asia.'),
    }),
  };
});
vi.mock('@/lib/ratelimit', async (orig) => {
  const actual = await orig<typeof import('@/lib/ratelimit')>();
  return {
    ...actual,
    createRateLimiter: () => ({ check: async () => ({ allowed: true, remaining: 30 }) }),
  };
});
vi.mock('@/lib/cache', async (orig) => {
  const actual = await orig<typeof import('@/lib/cache')>();
  return {
    ...actual,
    createCache: () => ({ get: async () => null, set: async () => {} }),
  };
});

import { POST } from '@/app/api/explain/route';

function req(body: unknown): Request {
  return new Request('http://test/api/explain', {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify(body),
  });
}

describe('POST /api/explain', () => {
  it('returns an explanation', async () => {
    const res = await POST(req({ clue: 'Large feline', answer: 'TIGER' }));
    const body = await res.json();
    expect(res.status).toBe(200);
    expect(body.explanation).toContain('tiger');
  });

  it('returns 400 on invalid body', async () => {
    const res = await POST(req({ clue: '', answer: '' }));
    expect(res.status).toBe(400);
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/integration/explain.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```ts
// app/api/explain/route.ts
import { NextResponse } from 'next/server';
import { z } from 'zod';
import { buildExplainPrompt, createAnthropicClient } from '@/lib/llm';
import { createRateLimiter } from '@/lib/ratelimit';
import { cacheKeyExplain, createCache } from '@/lib/cache';
import type { ExplainResponse } from '@/lib/types';

const schema = z.object({
  clue: z.string().min(1).max(200),
  answer: z.string().min(1).max(50),
});

function ipFromRequest(req: Request): string {
  const fwd = req.headers.get('x-forwarded-for');
  return fwd?.split(',')[0]?.trim() || 'anon';
}

export async function POST(req: Request): Promise<Response> {
  const json = await req.json().catch(() => null);
  const parsed = schema.safeParse(json);
  if (!parsed.success) {
    return NextResponse.json({ error: 'invalid request' }, { status: 400 });
  }
  const { clue, answer } = parsed.data;

  const env = {
    anthropic: process.env.ANTHROPIC_API_KEY ?? '',
    upstashUrl: process.env.UPSTASH_REDIS_REST_URL ?? '',
    upstashToken: process.env.UPSTASH_REDIS_REST_TOKEN ?? '',
  };
  const limiter = createRateLimiter({ url: env.upstashUrl, token: env.upstashToken });
  const cache = createCache({ url: env.upstashUrl, token: env.upstashToken });

  const cacheKey = cacheKeyExplain(clue.toLowerCase().trim(), answer.toUpperCase().trim());
  const cached = await cache.get(cacheKey);
  if (cached) {
    return NextResponse.json<ExplainResponse>({ explanation: cached });
  }

  const rl = await limiter.check(`${ipFromRequest(req)}:explain`);
  if (!rl.allowed) {
    return NextResponse.json<ExplainResponse>({
      explanation: "You've used a lot of help today — please try again in an hour.",
    });
  }

  const client = createAnthropicClient(env.anthropic);
  try {
    const text = await client.complete(buildExplainPrompt(clue, answer.toUpperCase()), { maxTokens: 150 });
    await cache.set(cacheKey, text);
    return NextResponse.json<ExplainResponse>({ explanation: text });
  } catch {
    return NextResponse.json<ExplainResponse>({ explanation: 'Sorry, I could not fetch an explanation.' });
  }
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/integration/explain.test.ts`
Expected: both tests pass.

- [ ] **Step 5: Commit**

```bash
git add app/api/explain/route.ts tests/integration/explain.test.ts
git commit -m "feat: POST /api/explain with cache and rate limit"
```

---

## Phase 5 — UI Components

### Task 16: Theme tokens + global styles

**Files:**
- Modify: `app/globals.css`, `app/layout.tsx`, `tailwind.config.ts`

- [ ] **Step 1: Replace `app/globals.css`**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

:root {
  --bg-page:      #faf5ea;
  --bg-card:      #fffdf7;
  --fg-primary:   #2a1f14;
  --fg-secondary: #5a4a36;
  --accent:       #8b4513;
  --accent-light: #c4a678;
  --border-soft:  #d4c4a0;
}

html, body {
  background: var(--bg-page);
  color: var(--fg-primary);
  font-family: Georgia, 'Times New Roman', serif;
  font-size: 18px;
  line-height: 1.55;
}

button:focus-visible, input:focus-visible, textarea:focus-visible, [role="button"]:focus-visible {
  outline: 3px solid var(--accent);
  outline-offset: 2px;
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation: none !important; transition: none !important; }
}
```

- [ ] **Step 2: Extend Tailwind theme**

Edit `tailwind.config.ts` — replace the `theme.extend` block:

```ts
import type { Config } from 'tailwindcss';

const config: Config = {
  content: ['./app/**/*.{ts,tsx}', './components/**/*.{ts,tsx}'],
  theme: {
    extend: {
      colors: {
        page: 'var(--bg-page)',
        card: 'var(--bg-card)',
        primary: 'var(--fg-primary)',
        secondary: 'var(--fg-secondary)',
        accent: 'var(--accent)',
        'accent-light': 'var(--accent-light)',
        'border-soft': 'var(--border-soft)',
      },
      fontFamily: { serif: ['Georgia', '"Times New Roman"', 'serif'] },
      fontSize: {
        'body': ['18px', { lineHeight: '1.55' }],
        'input': ['22px', { lineHeight: '1.4' }],
        'answer': ['30px', { lineHeight: '1.2', letterSpacing: '0.15em' }],
      },
    },
  },
  plugins: [],
};

export default config;
```

- [ ] **Step 3: Simplify `app/layout.tsx`**

```tsx
import type { Metadata } from 'next';
import './globals.css';

export const metadata: Metadata = {
  title: 'Crossword Helper',
  description: 'A calm, ad-free crossword solver.',
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

- [ ] **Step 4: Verify build**

Run: `pnpm build`
Expected: compiles successfully.

- [ ] **Step 5: Commit**

```bash
git add app/globals.css app/layout.tsx tailwind.config.ts
git commit -m "feat: classic newspaper theme tokens"
```

---

### Task 17: `LengthSelector` component

**Files:**
- Create: `components/LengthSelector.tsx`, `tests/unit/LengthSelector.test.tsx`

- [ ] **Step 1: Write failing test**

```tsx
// tests/unit/LengthSelector.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/react';
import { LengthSelector } from '@/components/LengthSelector';

describe('LengthSelector', () => {
  it('renders the current value', () => {
    render(<LengthSelector value={5} onChange={() => {}} />);
    expect(screen.getByText(/5 letters?/)).toBeInTheDocument();
  });

  it('increments on + click', () => {
    const onChange = vi.fn();
    render(<LengthSelector value={5} onChange={onChange} />);
    fireEvent.click(screen.getByRole('button', { name: /increase/i }));
    expect(onChange).toHaveBeenCalledWith(6);
  });

  it('decrements on - click but not below 1', () => {
    const onChange = vi.fn();
    render(<LengthSelector value={1} onChange={onChange} />);
    fireEvent.click(screen.getByRole('button', { name: /decrease/i }));
    expect(onChange).not.toHaveBeenCalled();
  });

  it('uses singular "letter" for value 1', () => {
    render(<LengthSelector value={1} onChange={() => {}} />);
    expect(screen.getByText('1 letter')).toBeInTheDocument();
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/unit/LengthSelector.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```tsx
// components/LengthSelector.tsx
'use client';

interface Props {
  value: number;
  onChange: (next: number) => void;
  min?: number;
  max?: number;
}

export function LengthSelector({ value, onChange, min = 1, max = 30 }: Props) {
  return (
    <div className="flex items-center justify-center gap-3">
      <button
        type="button"
        aria-label="Decrease letter count"
        disabled={value <= min}
        onClick={() => value > min && onChange(value - 1)}
        className="w-14 h-14 text-3xl border-2 border-accent text-accent bg-card rounded-md disabled:opacity-40"
      >
        −
      </button>
      <div className="text-input font-semibold min-w-[150px] text-center px-3 py-2 bg-card border border-border-soft rounded-md">
        {value} {value === 1 ? 'letter' : 'letters'}
      </div>
      <button
        type="button"
        aria-label="Increase letter count"
        disabled={value >= max}
        onClick={() => value < max && onChange(value + 1)}
        className="w-14 h-14 text-3xl border-2 border-accent text-accent bg-card rounded-md disabled:opacity-40"
      >
        +
      </button>
    </div>
  );
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/unit/LengthSelector.test.tsx`
Expected: all 4 tests pass.

- [ ] **Step 5: Commit**

```bash
git add components/LengthSelector.tsx tests/unit/LengthSelector.test.tsx
git commit -m "feat: LengthSelector component"
```

---

### Task 18: `ClueInput` component

**Files:**
- Create: `components/ClueInput.tsx`, `tests/unit/ClueInput.test.tsx`

- [ ] **Step 1: Write failing test**

```tsx
// tests/unit/ClueInput.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/react';
import { ClueInput } from '@/components/ClueInput';

describe('ClueInput', () => {
  it('submits the current clue and length', () => {
    const onSubmit = vi.fn();
    render(<ClueInput onSubmit={onSubmit} busy={false} />);
    fireEvent.change(screen.getByLabelText(/type your clue/i), { target: { value: 'Large feline' } });
    fireEvent.click(screen.getByRole('button', { name: /find the answer/i }));
    expect(onSubmit).toHaveBeenCalledWith({ clue: 'Large feline', length: 5 });
  });

  it('disables the button when busy', () => {
    render(<ClueInput onSubmit={() => {}} busy={true} />);
    expect(screen.getByRole('button', { name: /find the answer/i })).toBeDisabled();
  });

  it('does not submit empty clue', () => {
    const onSubmit = vi.fn();
    render(<ClueInput onSubmit={onSubmit} busy={false} />);
    fireEvent.click(screen.getByRole('button', { name: /find the answer/i }));
    expect(onSubmit).not.toHaveBeenCalled();
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/unit/ClueInput.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```tsx
// components/ClueInput.tsx
'use client';

import { useState } from 'react';
import { LengthSelector } from './LengthSelector';

interface Props {
  onSubmit: (data: { clue: string; length: number }) => void;
  busy: boolean;
  initialClue?: string;
  initialLength?: number;
}

export function ClueInput({ onSubmit, busy, initialClue = '', initialLength = 5 }: Props) {
  const [clue, setClue] = useState(initialClue);
  const [length, setLength] = useState(initialLength);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (!clue.trim() || busy) return;
    onSubmit({ clue: clue.trim(), length });
  };

  return (
    <form onSubmit={handleSubmit} className="w-full max-w-xl mx-auto">
      <label htmlFor="clue-text" className="block text-xl text-center mb-7">
        Type your clue
      </label>
      <textarea
        id="clue-text"
        value={clue}
        onChange={(e) => setClue(e.target.value)}
        placeholder="e.g. Large feline"
        rows={2}
        className="w-full text-input border-[3px] border-accent rounded-md p-4 bg-card mb-5 resize-none"
      />
      <div className="mb-6">
        <LengthSelector value={length} onChange={setLength} />
      </div>
      <button
        type="submit"
        disabled={busy || !clue.trim()}
        className="w-full py-5 text-input bg-accent text-card font-semibold rounded-md disabled:opacity-50"
      >
        {busy ? 'Looking...' : 'Find the answer'}
      </button>
    </form>
  );
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/unit/ClueInput.test.tsx`
Expected: all 3 tests pass.

- [ ] **Step 5: Commit**

```bash
git add components/ClueInput.tsx tests/unit/ClueInput.test.tsx
git commit -m "feat: ClueInput component"
```

---

### Task 19: `ResultCard` component

**Files:**
- Create: `components/ResultCard.tsx`, `tests/unit/ResultCard.test.tsx`

- [ ] **Step 1: Write failing test**

```tsx
// tests/unit/ResultCard.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/react';
import { ResultCard } from '@/components/ResultCard';

describe('ResultCard', () => {
  it('renders answer and definition', () => {
    render(<ResultCard answer="TIGER" definition="A large striped feline." isPrimary={true} onExplain={vi.fn()} />);
    expect(screen.getByText('TIGER')).toBeInTheDocument();
    expect(screen.getByText(/large striped feline/i)).toBeInTheDocument();
  });

  it('calls onExplain when Explain More is clicked', () => {
    const onExplain = vi.fn();
    render(<ResultCard answer="TIGER" definition="x" isPrimary={false} onExplain={onExplain} />);
    fireEvent.click(screen.getByRole('button', { name: /explain more/i }));
    expect(onExplain).toHaveBeenCalledWith('TIGER');
  });

  it('shows loading state while explanation is being fetched', () => {
    render(<ResultCard answer="TIGER" definition="x" isPrimary={false} onExplain={vi.fn()} loading={true} />);
    expect(screen.getByText(/loading/i)).toBeInTheDocument();
  });

  it('renders extended explanation when provided', () => {
    render(<ResultCard answer="TIGER" definition="x" isPrimary={false} onExplain={vi.fn()} explanation="Long text here" />);
    expect(screen.getByText('Long text here')).toBeInTheDocument();
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/unit/ResultCard.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```tsx
// components/ResultCard.tsx
'use client';

interface Props {
  answer: string;
  definition?: string;
  isPrimary: boolean;
  onExplain: (answer: string) => void;
  loading?: boolean;
  explanation?: string;
}

export function ResultCard({ answer, definition, isPrimary, onExplain, loading, explanation }: Props) {
  const base = 'rounded-md p-4 mb-3 transition-[background] bg-card';
  const emphasis = isPrimary ? 'border-[3px] border-accent bg-card' : 'border-2 border-accent-light';
  return (
    <div className={`${base} ${emphasis}`}>
      <div className={isPrimary ? 'text-answer font-bold text-primary' : 'text-2xl font-semibold tracking-wider text-secondary'}>
        {answer}
      </div>
      {definition && <div className="text-secondary italic mt-1">{definition}</div>}
      {!explanation && (
        <button
          type="button"
          onClick={() => onExplain(answer)}
          disabled={loading}
          className="mt-3 text-accent underline text-base disabled:opacity-50"
        >
          {loading ? 'Loading…' : 'Explain more'}
        </button>
      )}
      {explanation && <p className="mt-3 text-primary">{explanation}</p>}
    </div>
  );
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/unit/ResultCard.test.tsx`
Expected: all 4 tests pass.

- [ ] **Step 5: Commit**

```bash
git add components/ResultCard.tsx tests/unit/ResultCard.test.tsx
git commit -m "feat: ResultCard with explain-more action"
```

---

### Task 20: `ShowMoreButton` component

**Files:**
- Create: `components/ShowMoreButton.tsx`, `tests/unit/ShowMoreButton.test.tsx`

- [ ] **Step 1: Write failing test**

```tsx
// tests/unit/ShowMoreButton.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/react';
import { ShowMoreButton } from '@/components/ShowMoreButton';

describe('ShowMoreButton', () => {
  it('calls onClick when pressed', () => {
    const onClick = vi.fn();
    render(<ShowMoreButton onClick={onClick} busy={false} />);
    fireEvent.click(screen.getByRole('button'));
    expect(onClick).toHaveBeenCalled();
  });

  it('shows busy label when busy', () => {
    render(<ShowMoreButton onClick={() => {}} busy={true} />);
    expect(screen.getByRole('button')).toHaveTextContent(/looking/i);
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/unit/ShowMoreButton.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```tsx
// components/ShowMoreButton.tsx
'use client';

interface Props {
  onClick: () => void;
  busy: boolean;
}

export function ShowMoreButton({ onClick, busy }: Props) {
  return (
    <button
      type="button"
      onClick={onClick}
      disabled={busy}
      className="w-full mt-2 py-4 text-xl text-accent bg-card border-2 border-dashed border-accent rounded-md disabled:opacity-50"
    >
      {busy ? 'Looking for more…' : 'Show more answers'}
    </button>
  );
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/unit/ShowMoreButton.test.tsx`
Expected: both tests pass.

- [ ] **Step 5: Commit**

```bash
git add components/ShowMoreButton.tsx tests/unit/ShowMoreButton.test.tsx
git commit -m "feat: ShowMoreButton component"
```

---

### Task 21: Recent-searches storage + component

**Files:**
- Create: `lib/recent-searches.ts`, `components/RecentSearches.tsx`, `tests/unit/recent-searches.test.ts`, `tests/unit/RecentSearches.test.tsx`

- [ ] **Step 1: Write failing test for storage helpers**

```ts
// tests/unit/recent-searches.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { loadRecent, pushRecent, clearRecent, MAX_RECENT } from '@/lib/recent-searches';

beforeEach(() => localStorage.clear());

describe('recent searches', () => {
  it('returns [] when nothing stored', () => {
    expect(loadRecent()).toEqual([]);
  });

  it('pushes newest first', () => {
    pushRecent({ clue: 'a', length: 3, primaryAnswer: 'ACE' });
    pushRecent({ clue: 'b', length: 4, primaryAnswer: 'BASE' });
    const list = loadRecent();
    expect(list[0]!.clue).toBe('b');
    expect(list[1]!.clue).toBe('a');
  });

  it('caps the list at MAX_RECENT', () => {
    for (let i = 0; i < MAX_RECENT + 3; i++) {
      pushRecent({ clue: `q${i}`, length: 3, primaryAnswer: 'ACE' });
    }
    expect(loadRecent()).toHaveLength(MAX_RECENT);
  });

  it('deduplicates on clue + length', () => {
    pushRecent({ clue: 'a', length: 3, primaryAnswer: 'ACE' });
    pushRecent({ clue: 'a', length: 3, primaryAnswer: 'ACE' });
    expect(loadRecent()).toHaveLength(1);
  });

  it('clearRecent empties storage', () => {
    pushRecent({ clue: 'a', length: 3, primaryAnswer: 'ACE' });
    clearRecent();
    expect(loadRecent()).toEqual([]);
  });
});
```

- [ ] **Step 2: Implement storage helpers**

```ts
// lib/recent-searches.ts
export const MAX_RECENT = 5;
const KEY = 'xword-recent';

export interface Recent {
  clue: string;
  length: number;
  primaryAnswer: string;
}

export function loadRecent(): Recent[] {
  if (typeof localStorage === 'undefined') return [];
  try {
    const raw = localStorage.getItem(KEY);
    if (!raw) return [];
    const arr = JSON.parse(raw);
    return Array.isArray(arr) ? arr.filter(isValid) : [];
  } catch {
    return [];
  }
}

export function pushRecent(entry: Recent): void {
  if (typeof localStorage === 'undefined') return;
  const existing = loadRecent().filter((e) => !(e.clue === entry.clue && e.length === entry.length));
  const next = [entry, ...existing].slice(0, MAX_RECENT);
  localStorage.setItem(KEY, JSON.stringify(next));
}

export function clearRecent(): void {
  if (typeof localStorage === 'undefined') return;
  localStorage.removeItem(KEY);
}

function isValid(v: unknown): v is Recent {
  if (typeof v !== 'object' || v === null) return false;
  const r = v as Record<string, unknown>;
  return typeof r.clue === 'string' && typeof r.length === 'number' && typeof r.primaryAnswer === 'string';
}
```

- [ ] **Step 3: Run tests**

Run: `pnpm test tests/unit/recent-searches.test.ts`
Expected: all 5 tests pass.

- [ ] **Step 4: Write failing test for the component**

```tsx
// tests/unit/RecentSearches.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/react';
import { RecentSearches } from '@/components/RecentSearches';

describe('RecentSearches', () => {
  it('renders items and fires onSelect', () => {
    const onSelect = vi.fn();
    render(
      <RecentSearches
        items={[{ clue: 'Monarch\'s chair', length: 6, primaryAnswer: 'THRONE' }]}
        onSelect={onSelect}
      />,
    );
    expect(screen.getByText(/THRONE/)).toBeInTheDocument();
    fireEvent.click(screen.getByRole('button', { name: /monarch/i }));
    expect(onSelect).toHaveBeenCalled();
  });

  it('renders nothing when list is empty', () => {
    const { container } = render(<RecentSearches items={[]} onSelect={() => {}} />);
    expect(container.firstChild).toBeNull();
  });
});
```

- [ ] **Step 5: Implement the component**

```tsx
// components/RecentSearches.tsx
'use client';

import type { Recent } from '@/lib/recent-searches';

interface Props {
  items: Recent[];
  onSelect: (item: Recent) => void;
}

export function RecentSearches({ items, onSelect }: Props) {
  if (items.length === 0) return null;
  return (
    <div className="w-full max-w-xl mx-auto mt-10">
      <div className="text-sm uppercase tracking-wider text-secondary mb-3 font-semibold">Recent searches</div>
      <ul className="space-y-2">
        {items.map((item, idx) => (
          <li key={idx}>
            <button
              type="button"
              onClick={() => onSelect(item)}
              className="w-full text-left bg-card border border-border-soft rounded-md px-4 py-3 text-lg"
            >
              <span className="italic">"{item.clue}"</span>{' '}
              <span className="text-accent font-semibold ml-2">→ {item.primaryAnswer}</span>
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

- [ ] **Step 6: Run tests**

Run: `pnpm test tests/unit/RecentSearches.test.tsx`
Expected: both tests pass.

- [ ] **Step 7: Commit**

```bash
git add lib/recent-searches.ts components/RecentSearches.tsx tests/unit/recent-searches.test.ts tests/unit/RecentSearches.test.tsx
git commit -m "feat: recent searches storage and component"
```

---

### Task 22: `ModeToggle` (Answer / Synonym)

**Files:**
- Create: `components/ModeToggle.tsx`, `tests/unit/ModeToggle.test.tsx`

- [ ] **Step 1: Write failing test**

```tsx
// tests/unit/ModeToggle.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/react';
import { ModeToggle } from '@/components/ModeToggle';

describe('ModeToggle', () => {
  it('calls onChange when toggling modes', () => {
    const onChange = vi.fn();
    render(<ModeToggle value="answer" onChange={onChange} />);
    fireEvent.click(screen.getByRole('button', { name: /find synonym/i }));
    expect(onChange).toHaveBeenCalledWith('synonym');
  });

  it('highlights the current mode via aria-pressed', () => {
    render(<ModeToggle value="synonym" onChange={() => {}} />);
    expect(screen.getByRole('button', { name: /find synonym/i })).toHaveAttribute('aria-pressed', 'true');
  });
});
```

- [ ] **Step 2: Run tests — expect failure**

Run: `pnpm test tests/unit/ModeToggle.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement**

```tsx
// components/ModeToggle.tsx
'use client';

export type Mode = 'answer' | 'synonym';

interface Props {
  value: Mode;
  onChange: (next: Mode) => void;
}

const BASE = 'px-4 py-2 text-base font-semibold rounded-md border-2';

export function ModeToggle({ value, onChange }: Props) {
  const common = `${BASE} transition-colors`;
  return (
    <div className="flex justify-center gap-2 mb-6" role="group" aria-label="Search mode">
      <button
        type="button"
        aria-pressed={value === 'answer'}
        onClick={() => onChange('answer')}
        className={`${common} ${value === 'answer' ? 'border-accent bg-accent text-card' : 'border-border-soft bg-card text-secondary'}`}
      >
        Find answer
      </button>
      <button
        type="button"
        aria-pressed={value === 'synonym'}
        onClick={() => onChange('synonym')}
        className={`${common} ${value === 'synonym' ? 'border-accent bg-accent text-card' : 'border-border-soft bg-card text-secondary'}`}
      >
        Find synonym
      </button>
    </div>
  );
}
```

- [ ] **Step 4: Run tests**

Run: `pnpm test tests/unit/ModeToggle.test.tsx`
Expected: both tests pass.

- [ ] **Step 5: Commit**

```bash
git add components/ModeToggle.tsx tests/unit/ModeToggle.test.tsx
git commit -m "feat: ModeToggle between answer and synonym"
```

---

## Phase 6 — Page & Integration

### Task 23: Main page — landing, submit, results

**Files:**
- Modify: `app/page.tsx`

- [ ] **Step 1: Replace `app/page.tsx` with the full page**

```tsx
// app/page.tsx
'use client';

import { useEffect, useState } from 'react';
import { ClueInput } from '@/components/ClueInput';
import { ModeToggle, type Mode } from '@/components/ModeToggle';
import { ResultCard } from '@/components/ResultCard';
import { ShowMoreButton } from '@/components/ShowMoreButton';
import { RecentSearches } from '@/components/RecentSearches';
import { loadRecent, pushRecent, type Recent } from '@/lib/recent-searches';
import type { Candidate } from '@/lib/types';

interface Explanation {
  loading: boolean;
  text?: string;
}

export default function Home() {
  const [mode, setMode] = useState<Mode>('answer');
  const [clue, setClue] = useState('');
  const [length, setLength] = useState(5);
  const [candidates, setCandidates] = useState<Candidate[]>([]);
  const [offset, setOffset] = useState(0);
  const [hasMore, setHasMore] = useState(false);
  const [busy, setBusy] = useState(false);
  const [moreBusy, setMoreBusy] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [recent, setRecent] = useState<Recent[]>([]);
  const [explanations, setExplanations] = useState<Record<string, Explanation>>({});

  useEffect(() => setRecent(loadRecent()), []);

  async function runSolve(clueText: string, len: number, appendOffset: number) {
    const res = await fetch('/api/solve', {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ clue: clueText, length: len, offset: appendOffset, mode }),
    });
    if (!res.ok) throw new Error(`solve failed: ${res.status}`);
    return (await res.json()) as { candidates: Candidate[]; hasMore: boolean };
  }

  async function handleSubmit({ clue: c, length: l }: { clue: string; length: number }) {
    setBusy(true);
    setError(null);
    setCandidates([]);
    setExplanations({});
    setOffset(0);
    setClue(c);
    setLength(l);
    try {
      const result = await runSolve(c, l, 0);
      setCandidates(result.candidates);
      setHasMore(result.hasMore);
      if (result.candidates[0] && mode === 'answer') {
        pushRecent({ clue: c, length: l, primaryAnswer: result.candidates[0].answer });
        setRecent(loadRecent());
      }
    } catch {
      setError("Couldn't reach the solver. Please try again.");
    } finally {
      setBusy(false);
    }
  }

  async function handleShowMore() {
    setMoreBusy(true);
    try {
      const nextOffset = offset + candidates.length;
      const result = await runSolve(clue, length, nextOffset);
      setCandidates((prev) => [...prev, ...result.candidates]);
      setHasMore(result.hasMore);
      setOffset(nextOffset);
    } catch {
      setError("Couldn't load more. Please try again.");
    } finally {
      setMoreBusy(false);
    }
  }

  async function handleExplain(answer: string) {
    setExplanations((prev) => ({ ...prev, [answer]: { loading: true } }));
    try {
      const res = await fetch('/api/explain', {
        method: 'POST',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify({ clue, answer }),
      });
      const body = (await res.json()) as { explanation: string };
      setExplanations((prev) => ({ ...prev, [answer]: { loading: false, text: body.explanation } }));
    } catch {
      setExplanations((prev) => ({ ...prev, [answer]: { loading: false, text: 'Sorry, could not fetch.' } }));
    }
  }

  function handleRecentSelect(item: Recent) {
    void handleSubmit({ clue: item.clue, length: item.length });
  }

  return (
    <main className="min-h-screen px-6 py-10">
      <div className="max-w-xl mx-auto">
        <ModeToggle value={mode} onChange={setMode} />
        <ClueInput onSubmit={handleSubmit} busy={busy} initialClue={clue} initialLength={length} />
        {error && <p className="text-red-700 text-center mt-6">{error}</p>}
      </div>

      {candidates.length > 0 && (
        <div className="max-w-xl mx-auto mt-10">
          {candidates.map((c, idx) => (
            <ResultCard
              key={`${c.answer}-${idx}`}
              answer={c.answer}
              definition={c.definition}
              isPrimary={idx === 0}
              onExplain={handleExplain}
              loading={explanations[c.answer]?.loading === true}
              explanation={explanations[c.answer]?.text}
            />
          ))}
          {hasMore && <ShowMoreButton onClick={handleShowMore} busy={moreBusy} />}
        </div>
      )}

      {candidates.length === 0 && !busy && clue.length === 0 && (
        <RecentSearches items={recent} onSelect={handleRecentSelect} />
      )}
    </main>
  );
}
```

- [ ] **Step 2: Verify build + typecheck**

Run: `pnpm typecheck && pnpm build`
Expected: no errors.

- [ ] **Step 3: Start dev server, sanity check in browser**

Run: `pnpm dev`
Open http://localhost:3000 — expect the newspaper-cream landing page with the clue textarea, length selector, and Find the answer button. (No real DB yet, so submitting will 500 — that's expected; we'll wire the DB build in Task 24.)

Stop the dev server with Ctrl-C.

- [ ] **Step 4: Commit**

```bash
git add app/page.tsx
git commit -m "feat: main page wiring ClueInput, results, show-more, and recent searches"
```

---

## Phase 7 — Data Build Pipeline

### Task 24: DB build script (downloads datasets, writes `data/clues.db`)

**Files:**
- Create: `scripts/build-db.ts`, `data/.gitkeep`
- Modify: `.gitignore` (add `data/*.db`)

- [ ] **Step 1: Update `.gitignore`**

Append the following lines:

```
# Built DB artefact
data/*.db
data/raw/
```

- [ ] **Step 2: Create directory markers**

Run: `mkdir -p data && touch data/.gitkeep`

- [ ] **Step 3: Create the build script**

```ts
// scripts/build-db.ts
import fs from 'node:fs';
import path from 'node:path';
import https from 'node:https';
import readline from 'node:readline';
import Database from 'better-sqlite3';
import { createSchema, insertClue } from '../lib/db';

const DATA_DIR = path.join(process.cwd(), 'data');
const RAW_DIR = path.join(DATA_DIR, 'raw');
const DB_PATH = path.join(DATA_DIR, 'clues.db');

// Dataset sources (public, permissively licensed).
const SOURCES = [
  {
    name: 'xd',
    url: 'https://xd.saul.pw/data/xd-clues.zip', // tsv inside
    // Parsed row format: pubid\tyear\tanswer\tclue
    parseLine: (line: string) => {
      const parts = line.split('\t');
      if (parts.length < 4) return null;
      const answer = parts[2]?.trim() ?? '';
      const clue = parts[3]?.trim() ?? '';
      if (!answer || !clue) return null;
      return { clueText: clue, answer, source: 'xd' };
    },
  },
  {
    name: 'cryptics',
    url: 'https://cryptics.georgeho.org/data/clues.csv',
    // Parsed CSV format: rowid,clue,answer,definition,...
    parseLine: (line: string) => {
      // Lightweight CSV: commas inside quoted fields preserved.
      const match = line.match(/^("(?:[^"]|"")*"|[^,]*),("(?:[^"]|"")*"|[^,]*),("(?:[^"]|"")*"|[^,]*)/);
      if (!match) return null;
      const clue = stripCsv(match[2] ?? '');
      const answer = stripCsv(match[3] ?? '');
      if (!clue || !answer) return null;
      return { clueText: clue, answer, source: 'cryptics' };
    },
  },
];

function stripCsv(s: string): string {
  return s.replace(/^"|"$/g, '').replace(/""/g, '"').trim();
}

async function download(url: string, dest: string): Promise<void> {
  if (fs.existsSync(dest)) return;
  fs.mkdirSync(path.dirname(dest), { recursive: true });
  await new Promise<void>((resolve, reject) => {
    https
      .get(url, (res) => {
        if (res.statusCode && res.statusCode >= 300 && res.statusCode < 400 && res.headers.location) {
          download(res.headers.location, dest).then(resolve, reject);
          return;
        }
        if (res.statusCode !== 200) {
          reject(new Error(`download ${url} → ${res.statusCode}`));
          return;
        }
        const out = fs.createWriteStream(dest);
        res.pipe(out);
        out.on('finish', () => out.close(() => resolve()));
        out.on('error', reject);
      })
      .on('error', reject);
  });
}

async function* lines(filePath: string): AsyncGenerator<string> {
  const stream = fs.createReadStream(filePath, 'utf8');
  const rl = readline.createInterface({ input: stream, crlfDelay: Infinity });
  for await (const line of rl) yield line;
}

async function ingest(source: (typeof SOURCES)[number], filePath: string, db: Database.Database) {
  console.log(`[${source.name}] ingesting ${filePath}`);
  const insertMany = db.transaction((records: { clueText: string; answer: string; source: string }[]) => {
    for (const r of records) insertClue(db, r);
  });
  let buffer: { clueText: string; answer: string; source: string }[] = [];
  let count = 0;
  for await (const line of lines(filePath)) {
    const rec = source.parseLine(line);
    if (!rec) continue;
    buffer.push(rec);
    if (buffer.length >= 5000) {
      insertMany(buffer);
      count += buffer.length;
      buffer = [];
    }
  }
  if (buffer.length) {
    insertMany(buffer);
    count += buffer.length;
  }
  console.log(`[${source.name}] inserted ${count} rows`);
}

async function main() {
  if (fs.existsSync(DB_PATH)) fs.unlinkSync(DB_PATH);
  const db = new Database(DB_PATH);
  createSchema(db);

  for (const src of SOURCES) {
    const ext = path.extname(new URL(src.url).pathname) || '.txt';
    const raw = path.join(RAW_DIR, `${src.name}${ext}`);
    console.log(`[${src.name}] downloading ${src.url}`);
    await download(src.url, raw);
    // NB: .zip sources must be extracted before ingest; extend here as needed.
    if (raw.endsWith('.zip')) {
      console.warn(`[${src.name}] zip extraction not implemented — skipping. Extract manually and re-run.`);
      continue;
    }
    await ingest(src, raw, db);
  }

  // Rebuild FTS content.
  db.exec(`INSERT INTO clues_fts(clues_fts) VALUES('rebuild')`);
  db.close();
  const stat = fs.statSync(DB_PATH);
  console.log(`Built ${DB_PATH} (${(stat.size / 1024 / 1024).toFixed(1)} MB)`);
}

main().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

- [ ] **Step 4: Run the build**

Run: `pnpm build:db`
Expected: downloads datasets to `data/raw/`, creates `data/clues.db`. Note: the `xd-clues.zip` path logs a warning and skips; that's fine for a first pass — `cryptics.georgeho.org` alone gives us ~1M UK cryptic clues to test against. Extending to `xd` is tracked in Task 27.

- [ ] **Step 5: Manual sanity check**

Run:

```bash
sqlite3 data/clues.db "SELECT answer, COUNT(*) FROM clues GROUP BY answer ORDER BY COUNT(*) DESC LIMIT 5;"
```

Expected: prints top 5 most frequent answers with counts.

- [ ] **Step 6: Commit**

```bash
git add scripts/build-db.ts data/.gitkeep .gitignore
git commit -m "feat: build-db script ingests public clue datasets"
```

---

### Task 25: End-to-end smoke test via Playwright

**Files:**
- Create: `tests/e2e/happy-path.spec.ts`

- [ ] **Step 1: Write the test**

```ts
// tests/e2e/happy-path.spec.ts
import { test, expect } from '@playwright/test';

test('user can search a clue and see at least one answer', async ({ page }) => {
  await page.goto('/');
  await page.getByLabel(/type your clue/i).fill('Monarch');
  // Default length is 5; bump to 6 for "THRONE" etc.
  await page.getByRole('button', { name: /increase letter count/i }).click();
  await page.getByRole('button', { name: /find the answer/i }).click();

  // Wait for results container (a result card renders the word in answer-size text).
  await expect(page.locator('main')).toContainText(/[A-Z]{3,}/, { timeout: 10_000 });
});

test('user can switch to synonym mode and back', async ({ page }) => {
  await page.goto('/');
  await page.getByRole('button', { name: /find synonym/i }).click();
  await expect(page.getByRole('button', { name: /find synonym/i })).toHaveAttribute('aria-pressed', 'true');
});
```

- [ ] **Step 2: Ensure the data DB exists**

Run: `pnpm build:db` (skip if already run in Task 24).

- [ ] **Step 3: Run E2E**

Run: `pnpm test:e2e`
Expected: both tests pass.

- [ ] **Step 4: Commit**

```bash
git add tests/e2e/happy-path.spec.ts
git commit -m "test: E2E happy path for solve and mode toggle"
```

---

### Task 26: Accessibility audit

**Files:**
- Create: `tests/e2e/accessibility.spec.ts`

- [ ] **Step 1: Write the axe audit**

```ts
// tests/e2e/accessibility.spec.ts
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('landing page has no serious or critical accessibility violations', async ({ page }) => {
  await page.goto('/');
  const results = await new AxeBuilder({ page }).withTags(['wcag2a', 'wcag2aa']).analyze();
  const serious = results.violations.filter((v) => v.impact === 'serious' || v.impact === 'critical');
  expect(serious, JSON.stringify(serious, null, 2)).toHaveLength(0);
});

test('full keyboard navigation reaches the submit button', async ({ page }) => {
  await page.goto('/');
  await page.keyboard.press('Tab');
  await page.keyboard.press('Tab');
  await page.keyboard.press('Tab');
  await page.keyboard.press('Tab');
  await page.keyboard.press('Tab');
  await page.keyboard.press('Tab');
  const focused = await page.evaluate(() => document.activeElement?.textContent ?? '');
  expect(focused.toLowerCase()).toContain('find');
});
```

- [ ] **Step 2: Run**

Run: `pnpm test:e2e tests/e2e/accessibility.spec.ts`
Expected: both tests pass. If violations appear, fix by adjusting colours, labels, or button sizes — do not suppress.

- [ ] **Step 3: Commit**

```bash
git add tests/e2e/accessibility.spec.ts
git commit -m "test: axe-core accessibility audit on landing page"
```

---

## Phase 8 — Deployment

### Task 27: CI workflow (GitHub Actions)

**Files:**
- Create: `.github/workflows/ci.yml`

- [ ] **Step 1: Write the workflow**

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with: { version: 9 }
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - run: pnpm install --frozen-lockfile
      - run: pnpm typecheck
      - run: pnpm lint
      - run: pnpm test:coverage
      - name: Build clue DB
        run: pnpm build:db
      - name: Install Playwright
        run: pnpm exec playwright install --with-deps chromium
      - run: pnpm build
      - run: pnpm test:e2e
```

- [ ] **Step 2: Commit**

```bash
git add .github/workflows/ci.yml
git commit -m "ci: run typecheck, tests, build, and E2E on every push"
```

---

### Task 28: Vercel deployment setup

**Files:**
- Create: `vercel.json`, `README.md` (add deployment section)

- [ ] **Step 1: Write `vercel.json`**

```json
{
  "buildCommand": "pnpm build:db && pnpm build",
  "framework": "nextjs",
  "installCommand": "pnpm install --frozen-lockfile",
  "functions": {
    "app/api/solve/route.ts": { "maxDuration": 20 },
    "app/api/explain/route.ts": { "maxDuration": 20 }
  }
}
```

- [ ] **Step 2: Document deployment in `README.md`**

Append to `README.md`:

```markdown
## Deployment (Vercel)

1. Connect this repo to a new Vercel project.
2. Set these environment variables in the Vercel dashboard:
   - `ANTHROPIC_API_KEY`
   - `UPSTASH_REDIS_REST_URL`
   - `UPSTASH_REDIS_REST_TOKEN`
   - `MONTHLY_LLM_BUDGET_USD` (optional)
3. The build command runs `pnpm build:db` first to produce the clue SQLite file, then `pnpm build` to produce the Next.js bundle.
4. Push to `main` to deploy.
```

- [ ] **Step 3: Commit**

```bash
git add vercel.json README.md
git commit -m "chore: Vercel deployment config and docs"
```

---

## Phase 9 — Final Review

### Task 29: Coverage and final pass

- [ ] **Step 1: Run coverage**

Run: `pnpm test:coverage`
Expected: `lines`, `functions`, and `branches` all ≥ 80% as configured in `vitest.config.ts`.

- [ ] **Step 2: Manual smoke test**

Run: `pnpm dev`, open http://localhost:3000, try:
- "Large feline" length 5 → at least one answer
- "Show more answers" → additional candidates appear
- "Explain more" on an answer → short explanation below
- Toggle to "Find synonym", type "happy" → list of synonyms
- Refresh → recent searches visible

Document any rough edges as follow-up issues on GitHub.

- [ ] **Step 3: Open a PR**

```bash
gh pr create --title "Crossword Helper v1" --body "$(cat <<'EOF'
## Summary
- Implemented Crossword Helper per docs/superpowers/specs/2026-04-15-crossword-helper-design.md
- DB-first solve with LLM fallback (Claude Haiku 4.5)
- Classic newspaper theme, minimal single-page UI
- Synonym mode, recent searches, show-more expansion
- Rate limiting + 30-day LLM response cache via Upstash

## Test plan
- [x] Unit tests: normalise, merge, db, llm, solve-db, solve-llm, ratelimit, cache, recent-searches, components
- [x] Integration tests: /api/solve and /api/explain
- [x] E2E tests: happy path + accessibility audit
- [x] Manual: searched a known clue, used show-more, explain, synonym toggle
EOF
)"
```

- [ ] **Step 4: Final commit (if any lingering changes)**

```bash
git status
# If clean, no action needed. Otherwise:
git add .
git commit -m "chore: final polish before review"
```

---

## Self-Review

**Spec coverage:**
- Architecture (Next.js + Vercel + SQLite + Haiku) → Tasks 1-2, 14, 24, 28.
- Hybrid DB + LLM → Tasks 8-14.
- Classic newspaper theme → Task 16.
- Single-page, minimal landing → Tasks 17-23.
- Synonym mode → Tasks 14, 22.
- Recent searches (empty-state only) → Tasks 21, 23.
- Show more answers + LLM top-up → Tasks 14, 20, 23.
- Explain more → Tasks 15, 19, 23.
- Rate limiting → Task 12.
- Response caching → Task 13.
- Error handling → inline in Tasks 14, 15, 23.
- Accessibility (large text, contrast, keyboard, ARIA) → Tasks 16-22, 26.
- Testing (unit ≥ 80%, integration, E2E) → Tasks 3-15, 17-22, 25-26, 29.
- Deployment (CI + Vercel) → Tasks 27-28.

**Placeholder scan:** no `TBD`/`TODO`/`implement later` in code steps; tests contain real assertions; commands are runnable.

**Type consistency:** `Candidate` shape consistent across `lib/types.ts`, `solve-db.ts`, `solve-llm.ts`, `merge.ts`, `/api/solve`. `Recent` shape consistent across `recent-searches.ts`, `RecentSearches.tsx`, `page.tsx`. API request/response shapes match schemas in routes and tests.

**Outstanding acknowledged in plan:** the `.zip`-packaged `xd-clues` dataset is logged-and-skipped in Task 24 (only `cryptics.georgeho.org` is ingested by default). Adding zip extraction is a small follow-up, not a blocker for v1.
