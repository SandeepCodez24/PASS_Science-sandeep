# Project Documentation: Astro Static Architecture & CI/CD Pipeline

> **Target Usage:** Hand this updated specification to VS Code / Codex as the authoritative blueprint for switching the documentation rendering layer to **Astro (Static Mode)** while keeping the existing `content/` folder and validation scripts.

## 1. Architectural Decision: Hybrid Next.js + Astro Split

Because this repository is dedicated strictly to documenting programming language syntax and ~3,000+ standard library/IDE functions (with **no interactive windows** required inside the docs), we decouple the documentation from the main interactive application:

* **Interactive App (Separate Repo):** Remains on **Next.js** to power the main front window, interactive IDE/sandbox, and application state.
* **Documentation (This Repo):** Uses **Astro (`output: 'static'`)** to compile Markdown/MDX directly into pure HTML/CSS with **0 KB of baseline framework JavaScript**.

### Connecting Next.js & Astro
Choose one of the following deployment topologies:
1. **Subdomain (Recommended — Simplest & Fastest):**
   * Main App (Next.js): `yourdomain.com`
   * Docs (Astro static CDN): `docs.yourdomain.com`
2. **Subpath via Rewrites (Single Domain):**
   * Host Astro on a static CDN/edge origin and add a rewrite in the Next.js app's `next.config.mjs` (or reverse proxy/CDN) to route `yourdomain.com/docs/:path*` to the Astro origin.

---

## 2. Objectives & Performance Benchmarks (3,000-Page Scale)

Benchmarking against **MDN Web Docs** and **Stripe Docs**, every documentation route (`/docs/[...slug]`) must meet these strict budgets:

| Metric | Target Budget | Measurement Tool |
| :--- | :--- | :--- |
| **TTFB (Time to First Byte)** | `< 100 ms` (Edge/CDN cached) | WebPageTest / Lighthouse |
| **LCP (Largest Contentful Paint)** | `< 1.0 s` | Lighthouse CI |
| **INP (Interaction to Next Paint)** | `< 100 ms` | Core Web Vitals |
| **CLS (Cumulative Layout Shift)** | `< 0.05` | Lighthouse CI |
| **Initial JS Payload (Pure Doc Page)** | **`0 KB`** (strictly HTML + CSS; search UI loads lazily on click) | Build Output / CI Gate |
| **Git Repository Size (`.git` + working tree)** | `< 50 MB` (strictly source & `.md`/`.mdx`) | CI Repo Size Gate |

---

## 3. Repository Hygiene & Minimal Volume Strategy

Keep the repository clean and lightweight as it scales to 3,000+ pages:

### 3.1 Mandatory `.gitignore` Policy
* **Ignore completely:** `node_modules/`, `.env`, `.env.*` (except `.env.example`), `dist/`, `.astro/`, `coverage/`, `*.log`, `*.zip`, `*.tar.gz`.
* **Example Folders:** Never commit compiled binaries, datasets, plots, or local virtual environments (`examples/**/venv`, `examples/**/node_modules`, `examples/**/output`).

### 3.2 Secret & Asset Sanitization
* Keep a single `.env.example` with dummy placeholder keys only.
* Run **Gitleaks** in pre-commit hooks and CI to block secrets or accidental environment dumps.
* Host heavy media (videos, large datasets, high-res diagrams) on external object storage (Cloudflare R2 / AWS S3) and link via CDN URLs.

---

## 4. Directory Structure & Markdown Rendering

Preserve the existing root `content/` directory and `scripts/` folder, and wire Astro's Content Layer (`glob()` loader) directly to `content/`.

```text
docs-repo/
├── .github/
│   └── workflows/
│       ├── ci-pr-checks.yml       # Hygiene, schema validation, 0 KB JS & Lighthouse gates
│       └── deploy-docs.yml        # Static Astro build + Pagefind + Edge CDN deploy
├── content/                       # Single source of truth (3,000+ sharded .md/.mdx files)
│   ├── getting-started/
│   │   └── installation.md
│   ├── syntax/
│   │   └── control-flow.md
│   └── stdlib/                    # 1 file per function/symbol
│       ├── fft.md
│       └── matrix-mul.md
├── scripts/
│   ├── generate-manifest.ts       # Builds lightweight sidebar metadata
│   └── validate-frontmatter.ts    # Enforces required Zod schema on all Markdown files
├── src/
│   ├── content.config.ts          # Astro Content Layer config reading from ./content/
│   ├── layouts/
│   │   └── DocLayout.astro        # Pure HTML/CSS shell (0 KB client JS)
│   ├── components/
│   │   ├── Sidebar.astro          # Static sidebar rendered from manifest
│   │   ├── SearchTrigger.astro    # Lazy-loads Pagefind UI only on click/focus
│   │   └── SeeAlso.astro          # Cross-reference links
│   └── pages/
│       └── docs/
│           └── [...slug].astro    # Static route generating all 3,000+ pages
├── astro.config.mjs               # Static output + built-in Shiki syntax highlighting
├── .env.example
├── .gitignore
└── package.json
```

### 4.1 Standardized Frontmatter Schema (Required per File)
```yaml
---
title: "fft"
slug: "stdlib/fft"
category: "Signal Processing"
signature: "Y = fft(X, n, dim)"
summary: "Compute the discrete Fourier transform using a fast Fourier transform algorithm."
related: ["stdlib/ifft", "stdlib/fftshift"]
lastUpdated: "2026-12-23"
---
```

---

## 5. High-Speed Static Architecture (3,000+ Pages)

1. **Zero-JS Static Output (`output: 'static'`):**
   * Astro compiles every `.md`/`.mdx` file into a standalone static HTML file in `dist/` with shared, minified CSS.
   * No React runtime, no hydration, and no `.rsc` JSON payload duplication.
2. **Build-Time Syntax Highlighting (Shiki):**
   * Use Astro's built-in Shiki integration in `astro.config.mjs`. Code blocks are highlighted at build time into plain HTML/CSS.
3. **Chunked Static Search (Pagefind):**
   * Run `npx pagefind --site dist` immediately after `astro build`.
   * Pagefind indexes all 3,000 pages into tiny, chunked WebAssembly shards. The browser downloads **0 KB of search data** until the user actively opens the search box.
4. **Lightweight Sidebar Navigation:**
   * Keep `scripts/generate-manifest.ts` to emit a compact category/slug index so sidebar rendering stays fast during builds and lightweight in HTML.

---

## 6. Regular-Update CI/CD Pipeline

### Stage 1: Pull Request Validation (`ci-pr-checks.yml`)
1. **Hygiene & Security Gate:**
   * Fail if any tracked file exceeds `2 MB` or if `.env` / `node_modules` are staged.
   * Run Gitleaks secret scan.
2. **Content & Schema Validation:**
   * Run `validate-frontmatter.ts` (Zod schema) across `content/`.
   * Run Markdown linter (`markdownlint-cli2`) and broken internal link checker.
3. **Build & Zero-JS Budget Gate:**
   * Run `astro build`.
   * Assert that generated doc pages in `dist/docs/` ship **`0 KB` of page-level JS** (excluding lazy-loaded Pagefind assets).
   * Run Lighthouse CI against the static preview (fail if Performance `< 95`).

### Stage 2: Main Branch Deployment (`deploy-docs.yml`)
1. Run `generate-manifest.ts`.
2. Run `astro build` (outputs static `dist/`).
3. Run `npx pagefind --site dist` to generate the sharded search index inside `dist/pagefind/`.
4. Deploy `dist/` directly to Edge CDN (Cloudflare Pages, Vercel Static, or Netlify).

---

## 7. Execution Checklist for VS Code / Codex

Execute in this order to switch the empty pipeline from Next.js to Astro:

- [ ] **Step 1 (Preserve Content & Scripts):** Keep `content/`, `scripts/`, `.gitignore`, `.env.example`, and CI hygiene gates intact.
- [ ] **Step 2 (Swap Framework to Astro):** Remove Next.js/React dependencies (`next`, `react`, `react-dom`, `@next/bundle-analyzer`) and install `astro` (plus `@astrojs/mdx` if MDX components are needed, and Tailwind CSS via `@tailwindcss/vite` if using Tailwind).
- [ ] **Step 3 (Configure Astro):** Create `astro.config.mjs` with `output: 'static'` and built-in Shiki syntax highlighting.
- [ ] **Step 4 (Wire Content Layer):** Create `src/content.config.ts` using Astro's `glob()` loader pointing to `./content` and matching the existing Zod frontmatter schema.
- [ ] **Step 5 (Build Static Doc Route):** Implement `src/layouts/DocLayout.astro` and `src/pages/docs/[...slug].astro` using `getStaticPaths()` with zero client-side JavaScript.
- [ ] **Step 6 (Integrate Pagefind):** Update the build script to run `astro build && npx pagefind --site dist`, and add a lazy-loaded search trigger.
- [ ] **Step 7 (Update CI Budgets):** Update `.github/workflows/ci-pr-checks.yml` to enforce the `0 KB` initial JS budget on `/docs/*` routes and deploy `dist/` in `deploy-docs.yml`.