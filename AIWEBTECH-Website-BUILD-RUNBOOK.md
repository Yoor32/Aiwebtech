# AIWEBTECH Website — Local Build Runbook (Claude Code)

Build the site locally with Claude Code, using your connectors (Notion, GitHub, Vercel). Five build phases, each a prompt you paste. Total hands-on setup ≈ 20–30 min; the rest is Claude Code working while you review.

---

## 1. Prerequisites (install once)

- **Node 20+** — check: `node -v` (if missing, install from nodejs.org or `nvm install 20`)
- **Git** — `git --version`
- **Claude Code** — installed and signed in, with your connectors enabled.

---

## 2. Credentials to grab first (do this before building)

You need these as environment variables. Get them now so the build doesn't stall.

| What | Where | Notes |
|---|---|---|
| **Notion integration token** | notion.so/my-integrations → "New integration" (internal) → copy the secret | This is a **separate** server token from Claude's Notion connector. Then **share** your Blog, Case Studies, and Leads databases with this integration (•••→ Connections → add it), or it can't read/write them. |
| **Resend** | resend.com → API Keys + add/verify domain `aiwebtech.co` | Copy the API key. Domain verification (DNS records) can run in parallel. |
| **GitHub** | connector in Claude Code | For pushing the repo. |
| **Vercel** | connector in Claude Code | For deploy + env vars. |

---

## 3. Scaffold the project

```bash
cd ~/code          # wherever you keep projects
npx create-next-app@latest aiwebtech-site
```

When prompted, choose: **TypeScript** yes · **ESLint** yes · **Tailwind** yes · **src/** yes · **App Router** yes · **Turbopack** yes · import alias **`@/*`**.

Then:

```bash
cd aiwebtech-site
mkdir docs
```

Now **copy three files into the repo** (from your AIWEBTECH drive folder):
- `AIWEBTECH-Website-CLAUDE.md` → repo root, renamed to **`CLAUDE.md`**
- `AIWEBTECH-Website-Architecture-Plan.md` → `docs/`
- `AIWEBTECH-Website-Phase0-Brand-and-Copy.md` → `docs/`

Then open Claude Code in the project:

```bash
claude
```

---

## 4. Build phases — paste these prompts in order

Run one at a time. Review the diff and `npm run dev` after each before moving on. Each prompt assumes Claude Code has read `CLAUDE.md` and `/docs`.

**Phase 1 — foundation**
```
Read CLAUDE.md and both files in /docs. Set up the foundation: install gsap @gsap/react lenis framer-motion next-intl @notionhq/client resend react-hook-form zod. Configure next-intl with locales es (default, no prefix) and en (/en) using localePrefix 'as-needed'. Add the design tokens from CLAUDE.md to a global stylesheet, wire Space Grotesk + Inter + Space Mono via next/font/google, and build the base layout: sticky minimal nav (logo wordmark + cyan node, links, ES|EN switch, "Hablemos" CTA) and footer. Stub all pages from the architecture plan. Don't build section content yet.
```

**Phase 2 — homepage + motion**
```
Build the homepage for both locales using the exact copy in /docs/AIWEBTECH-Website-Phase0-Brand-and-Copy.md (lead with the confrontational headline). Sections: hero with the BI dashboard readout, pillar strip, the problem, the 3-step system, the BI differentiator, the automation-catalog teaser, the 3 case-study previews, final CTA. Implement the motion system: Lenis smooth scroll, GSAP/ScrollTrigger reveals, one pinned set-piece, cyan count-ups, and a full prefers-reduced-motion fallback. Make one section the inverted near-white block. Keep it fast — no CLS, no LCP regressions.
```

**Phase 3 — Notion CMS**
```
Build the Notion-backed Blog and Case Studies (index + detail, both locales) per CLAUDE.md. Fetch at build with ISR revalidate. Implement the two required handlers: cache so we never hit Notion per-request, and download/re-serve Notion images through next/image (their URLs expire ~1h — do not hotlink). Use the env var DB IDs.
```

**Phase 4 — contact + leads**
```
Build the contact page and POST /api/contact: React Hook Form + Zod, then create a page in the Notion Leads DB and send a Resend notification to CONTACT_NOTIFY_EMAIL. Spam protection without any third party: a honeypot field, a submit time-trap (reject submissions faster than ~3s), and per-IP server-side rate limiting. Do NOT use Cloudflare or any external captcha. Wire every "Cotiza tu proyecto" CTA to this form with the tier prefilled. No public pricing anywhere.
```

**Phase 5 — launch hardening**
```
Final pass: per-locale metadata, hreflang, sitemap.xml, robots, OG images, and structured data. Build the aviso-de-privacidad / privacy pages. Run an accessibility + contrast audit against WCAG AA and fix issues. Target Lighthouse 90+ Perf / 95+ SEO / 95+ A11y on the homepage and a content page; report the scores.
```

**Phase 6 — ship**
```
Create a GitHub repo and push. Then deploy to Vercel, set all env vars from .env.local in the Vercel project, and give me the preview URL. Connect the aiwebtech.co domain.
```

---

## 5. Notion databases

Easiest path: in Phase 3, tell Claude Code to **create the Blog and Case Studies databases via the Notion connector** with the properties in `CLAUDE.md`, then share them with your integration. For **Leads**, reuse your existing CRM "Form submissions" data source if you prefer one unified CRM — just point `NOTION_LEADS_DB` at it. Either way, every DB the *website* touches must be shared with the integration token from step 2.

---

## 6. `.env.local`

Create this in the repo root (and mirror it in Vercel). Never commit it — confirm it's in `.gitignore`.

```
NOTION_TOKEN=
NOTION_LEADS_DB=
NOTION_BLOG_DB=
NOTION_CASES_DB=
RESEND_API_KEY=
CONTACT_NOTIFY_EMAIL=hey@aiwebtech.co
NEXT_PUBLIC_SITE_URL=https://aiwebtech.co
```

---

## 7. Verify before launch

- `npm run dev` → http://localhost:3000 (ES) and /en (EN) both render.
- Submit the contact form → a row appears in Notion + you get the Resend email.
- A blog/case-study post written in Notion shows on the site after a rebuild; its images load from your domain.
- Lighthouse hits the bars in `CLAUDE.md`.
- Privacy notice is live. No placeholder/fake testimonials anywhere.

---

## Gotchas (the ones that actually bite)

- **Notion token ≠ Claude's Notion connector.** The site needs its own integration secret, and each DB must be explicitly shared with it.
- **Notion image URLs expire (~1h).** If images break in production, Phase 3's image-caching wasn't applied.
- **Rate limit (~3 req/s).** If you see Notion 429s, you're querying per-request instead of at build — fix the ISR caching.
- **Don't one-shot it.** Run the phases separately and review each. "Build the whole site" in one prompt produces something you can't trust.
- **Aviso de privacidad** must exist before you collect a single lead (Mexico LFPDPPP). Not legal advice — have someone check the wording.
