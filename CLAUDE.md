# FlowZa website (Next.js build)

A Next.js rebuild of the FlowZa AI marketing site: home, nine product pages, pricing,
about, contact, help/docs/status and the legal pages. Next.js 16 App Router, React 19,
TypeScript strict, Tailwind v4. It builds to a fully static export (`out/`) for
Cloudflare Pages; nothing runs on a server at request time. The contact form writes to
Supabase from the browser.

`README.md` is the quick tour; `docs/ARCHITECTURE.md` is the dated decision log (design
system, content reconciliation, pricing, the move to static export). Read the relevant
section there before reversing a decision.

## Commands

Node 24 (`.node-version`, `engines`). Run `npm ci` first in a fresh checkout. No `.env`
file is needed: without the Supabase variables the site builds and runs, and the contact
form shows its WhatsApp fallback.

| Task              | Command                                         |
| ----------------- | ----------------------------------------------- |
| Dev server        | `npm run dev`                                   |
| Format check      | `npm run format:check` (`npm run format` fixes) |
| Lint              | `npm run lint`                                  |
| Type check        | `npm run typecheck`                             |
| Build (to `out/`) | `npm run build`                                 |
| Preview the build | `npm run pages:preview`                         |

CI (`.github/workflows/ci.yml`) runs format check, lint, typecheck and build on every
pull request; `/verify` runs the same four. There is no test suite: check UI changes in
the browser. Do not run `npm run pages:deploy`; deployment is not automated on purpose.

## Layout

- `src/app/` — routes, plus `sitemap.ts`, `robots.ts`, `manifest.ts`, `llms.txt/` and
  the Open Graph images. Product pages are one template: `products/[slug]/page.tsx`.
- `src/content/` — all copy and data: `site.ts` (brand, contact, nav, footer),
  `products.ts`, `pricing.ts`, `faqs.ts`, `contact.ts`, `legal/*.mdx`.
- `src/components/` — `ui/` (Radix primitives), `layout/`, `sections/`, `platform/`
  (product template), `finance/`, `pricing/`, `contact/`, `legal/`, `motion/`, `seo/`.
- `src/lib/` — `seo.ts` (metadata and JSON-LD builders), `supabase.ts`,
  `contact-submit.ts`, `fonts.ts`.
- `src/styles/globals.css` — every design token (Tailwind v4 `@theme`).
- `public/` — images, plus `_redirects` and `_headers` for Cloudflare Pages.
- `scripts/` — the `sharp` image pipelines behind the `optimize:*` and
  `generate:page-images` scripts.

## Rules that are easy to get wrong

- **It is a static export.** No server actions, route handlers that read the request,
  `redirects()` in `next.config.ts`, or `next/image` optimisation. Redirects go in
  `public/_redirects`. Metadata routes need `export const dynamic = "force-static"`.
- **Copy lives in `src/content/`.** Components take typed props from those modules; do
  not hard-code visible text, contact details or prices in a component.
- **Every `NEXT_PUBLIC_*` value ships to visitors.** Only the site URL and the Supabase
  URL and anon key belong there. Never add a service-role key or any other secret.
- **The contact form's row shape is a contract** with the admin portal that reads
  `contact_submissions`. Do not change `SERVICE_OPTIONS` in `src/content/contact.ts` or
  the insert mapping in `src/lib/contact-submit.ts` without checking the portal.
- **Prices are placeholders.** `PRICES_ARE_PLACEHOLDER` in `src/content/pricing.ts`
  gates every place a figure could read as a commercial claim; keep new price surfaces
  behind it.
- **Publish only confirmed facts.** No invented ratings, customer counts, awards or
  compliance claims; the reconciled facts are in `docs/ARCHITECTURE.md` §10.
- **Prettier is a CI gate**, including for Markdown. Run `npm run format` before
  committing.
- Spell the brand **FlowZa** in visible copy.

More detail loads when the matching files are touched: `.claude/rules/content.md`,
`.claude/rules/static-export.md`.

## Git

Branch from `main` and open a pull request; CI must pass. Commit messages say what
changed in a plain sentence (see `git log`).
