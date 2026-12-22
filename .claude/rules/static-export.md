---
paths:
  - "next.config.ts"
  - "src/app/**"
  - "src/lib/supabase.ts"
  - "src/lib/contact-submit.ts"
  - "public/_redirects"
  - "public/_headers"
---

# Static export constraints

`next.config.ts` sets `output: "export"` (`NEXT_OUTPUT=standalone` selects the Docker
output instead). The background is in `docs/ARCHITECTURE.md` §21.

- Every route must prerender. A new dynamic segment needs `generateStaticParams` and
  `dynamicParams = false`.
- `manifest.ts`, `robots.ts`, `sitemap.ts`, `llms.txt/route.ts` and the
  `opengraph-image.tsx` files declare `dynamic = "force-static"`; a new metadata route
  needs the same. Do not use `generateImageMetadata` on a dynamic route.
- Open Graph images export without a file extension. `public/_headers` pins their
  `Content-Type`; add a line there for a new OG image route.
- Redirects live in `public/_redirects`, not `next.config.ts`.
- Images are served as-is (`images.unoptimized`). Run new photos through
  `npm run optimize:photos` or `npm run optimize:images` before committing them.
- `typedRoutes` is on: internal links must be real routes, typed as `Route`.
- The contact form submits from the browser. Its client-side validation is for the
  visitor's benefit; the security boundary is the insert-only RLS policy on
  `contact_submissions`. The site must still render with no Supabase variables set.
- Do not add `@cloudflare/next-on-pages` or bring back the OpenNext/Workers chain.
