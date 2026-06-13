# CLAUDE.md — AIWEBTECH Website

> Rename this file to `CLAUDE.md` and place it at the **repo root**. It is the build spec for this project. Full architecture and copy live in `/docs/AIWEBTECH-Website-Architecture-Plan.md` and `/docs/AIWEBTECH-Website-Phase0-Brand-and-Copy.md` — read both before building.

## Project

AIWEBTECH's own marketing website. It's the agency's shopfront and a proof of capability, so quality bars are high. Positioning: AIWEBTECH doesn't sell websites — it sells **business intelligence for SMBs** (CAC, LTV, conversion by segment). The site must *feel* like a data/automation company built it.

## Stack

- **Next.js (App Router) + TypeScript**, **Tailwind CSS**, `src/` dir, import alias `@/*`.
- **i18n: next-intl.** Locales `es` (default, no path prefix) and `en` (`/en`). Use `localePrefix: 'as-needed'`. Spanish is primary and written natively, not translated.
- **Motion: Lenis** (smooth scroll) + **GSAP/ScrollTrigger** (scroll choreography) + **Framer Motion / `motion`** (component transitions). Each owns its lane — never animate one thing two ways.
- **Fonts via `next/font/google`:** Space Grotesk (display), Inter (body), Space Mono (labels/metrics).
- **Content + leads: Notion** via `@notionhq/client`, fetched at build with ISR (`revalidate`). Never call Notion on every request.
- **Forms:** React Hook Form + Zod. Spam: honeypot + submit time-trap + server-side rate limit (no Cloudflare, no external captcha). Optional Altcha (open-source, self-hosted) only if spam appears. Notify: Resend.
- **Hosting: Vercel.** Deploy via the Vercel connector; push via the GitHub connector.

## Commands

- `npm run dev` — local dev (http://localhost:3000)
- `npm run build` / `npm run start` — production build
- `npm run lint` — lint

## Directory shape (target)

```
src/
  app/[locale]/            # localized routes: page.tsx, servicios/, casos/, blog/, nosotros/, contacto/, aviso-de-privacidad/
  app/api/contact/route.ts # lead handler → Notion + Resend
  components/              # design-system primitives + page sections
  lib/notion.ts           # client, queries, image caching
  lib/i18n/               # next-intl config, messages/es.json, messages/en.json
  styles/tokens.css       # CSS variables (below)
public/                   # fonts fallback, og images
docs/                     # the two planning docs (read these)
```

## Design tokens (dark-first — put in `:root`)

```css
--bg:#08090B;            /* page background, true near-black */
--surface:#101114;       /* cards, raised sections */
--fg:#FAFAFA;            /* primary text */
--muted:#86868B;         /* secondary text (Apple gray) */
--hairline:rgba(255,255,255,.08);
--accent:#1FE5FF;        /* electric cyan — CTAs, active, key numbers, line draws */
--accent-press:#00BCD4;
--accent-glow:rgba(31,229,255,.14);
--invert-bg:#F5F5F7;     /* the ONE inverted light section */
--invert-fg:#0A0A0B;
```

**Color law:** one accent only. Cyan plays the role Tesla's red plays — used *only* on CTAs/active/key data. CTA buttons = **dark text on cyan fill** (`#042C53` on `#1FE5FF`). Cyan-on-white and white-on-cyan fail contrast — don't. Contrast-check every token at AA.

## Typography

- Display = Space Grotesk; large headings may be light weight (300) for the cinematic feel; eyebrows/wordmark uppercase + tracked.
- Body = Inter.
- Mono = Space Mono for eyebrow labels, "instrument readout" tags, and BI metric numbers.

## Motion rules

- Slow, weighty, long ease curves. Reveal-on-scroll (fade + short rise, staggered).
- **One** pinned set-piece max (tier ladder or a count-up BI dashboard).
- Cyan is the energy signal: line draws, node pulses, number count-ups.
- `prefers-reduced-motion`: ship a calm, fully-functional variant. Mandatory.
- Motion must not cause CLS or delay LCP. Performance/accessibility beat spectacle.

## Visual direction

Minimal dark cinematic. References: SpaceX (black canvas), Apple (whitespace/discipline/muted gray), Tesla (full-viewport sections + single-accent CTAs). **We have no hero photography** — substitute type + motion + live data visuals (dashboards, automation/node diagrams). Dark-dominant with one inverted near-white section for rhythm. Logo = typographic wordmark "AIWEBTECH" + a small cyan node mark (no robot/rocket clichés).

## Content model (Notion)

Three data sources. For **Leads**, reuse the existing CRM "Form submissions" data source if shared, else create "Website Leads". Properties:

- **Blog Posts:** Title, Slug, Locale (es/en), Status (Draft/Published), Excerpt, Cover, Tags, Publish date, Body. Optional Translation group (relation).
- **Case Studies:** + Client, Industry, Services, Result metrics. Launch clients: Bachata Sensual, FitKid Gymnastic, Solara Painting — told as problem → system → how it works. **No invented metrics** — add real numbers only when measured.
- **Leads:** Name, Email, Company, Message, Service interest (tier), Locale, Source, Status (New→Contacted).

**Two non-negotiable Notion handlers (build in the CMS phase):** (1) fetch at build + `revalidate` so visitors hit cache, not Notion's ~3 req/s limit; (2) Notion image URLs expire (~1h) — download/re-serve images via `next/image`, never hotlink.

## Lead flow

Form → `POST /api/contact` → Zod validate → spam checks (honeypot, submit time-trap, per-IP rate limit) → create Notion page → Resend email to `CONTACT_NOTIFY_EMAIL` → success. No external captcha.

## Pricing

**Gated behind contact — no public prices.** Services page shows the tier ladder (PyME Funcional → Nivel 1–3 → Digital Boost) by *deliverables + outcome*, each ending in a `Cotiza tu proyecto` CTA → contact form (form captures tier interest).

## Env vars (`.env.local`, also set in Vercel)

```
NOTION_TOKEN=
NOTION_LEADS_DB=
NOTION_BLOG_DB=
NOTION_CASES_DB=
RESEND_API_KEY=
CONTACT_NOTIFY_EMAIL=hey@aiwebtech.co
NEXT_PUBLIC_SITE_URL=https://aiwebtech.co
```

## Quality bars (block launch if unmet)

- Lighthouse ≥ 90 Perf / ≥ 95 SEO / ≥ 95 A11y on home + a content page.
- WCAG AA contrast on every token (dark themes fail this easily — verify).
- SEO: per-locale metadata, `hreflang`, sitemap, OG images, structured data.
- `aviso-de-privacidad` page exists before collecting leads (Mexico LFPDPPP).

## Do / Don't

- DO build in small, reviewable steps (one phase per prompt). DO read `/docs` for full copy.
- DON'T add a second accent color. DON'T use browser storage in the UI. DON'T hotlink Notion images. DON'T invent client metrics or testimonials. DON'T ship the placeholder "RetailCo / Jane Doe" data from the old Notion Services page.
