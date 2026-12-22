---
paths:
  - "src/content/**"
  - "src/app/products/**"
  - "src/components/pricing/**"
  - "src/lib/seo.ts"
---

# Content layer

- The product roster is defined in two files. `src/content/platforms-nav.ts` holds the
  `PlatformSlug` union and the small nav-facing record (name, taglines, accent colours,
  app URL, images); it stays small because the client-side header imports it.
  `src/content/products.ts` spreads those records into the full ones (features, steps,
  stats, testimonial). Do not import `products.ts` into a client component.
- `/products/[slug]` enumerates the roster through `generateStaticParams` with
  `dynamicParams = false`. The same list feeds the sitemap, `llms.txt`, the navigation
  and the per-product Open Graph image.
- Adding a product: extend `PlatformSlug` and `PLATFORM_NAV_MAP`/`PLATFORM_NAV`, add the
  full record in `products.ts` and its plans in `pricing.ts`, then let `tsc` find the
  remaining `Record<PlatformSlug, …>` maps (for example in
  `src/app/get-started/page.tsx`). Photography goes under `public/images/photos/`.
- Accent colours: `color` is decorative only; use `colorDeep` wherever the accent
  carries or backs text.
- `src/content/site.ts` holds brand, contact details, navigation and footer. Edit the
  plain WhatsApp prefill string there, never an encoded URL.
- Paid tiers use `PLACEHOLDER_MONTHLY` / `PLACEHOLDER_YEARLY` while
  `PRICES_ARE_PLACEHOLDER` is true. The plan structure (names, capacities, trial
  lengths) is real; only the money is stubbed. See `docs/ARCHITECTURE.md` §18.
- JSON-LD and page metadata are built in `src/lib/seo.ts` from the content modules. Do
  not write structured data by hand in a page.
- Legal pages are MDX in `src/content/legal/`; headings get ids from `rehype-slug` and
  drive the table of contents.
