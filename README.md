# Prospact website

Marketing site for prospact.io with three AI features. Next.js (App Router), TypeScript, Tailwind CSS.
Pages are static HTML. Only the AI routes in `src/app/api/` run on a server.

## Run locally

Needs Node 20.9 or later.

```
npm install
npm run dev        # edit with live reload at http://localhost:3000
npm run build      # production build
npm start          # serve the production build
```

Copy `.env.example` to `.env.local` and fill it in. Restart or rebuild after changing it.

## Pages

| Page | Text lives in |
|---|---|
| `/` | `home.ts`, `faq.ts`, `contact.ts` |
| `/services/` (industries, request filter, example matcher) | `services.ts` |
| `/ai-outreach/` | `outreach.ts` |
| `/pricing/` | `pricing.ts` |
| `/case-study/` | `case-study.ts` (made-up example; replace with a real story when you can) |
| `/privacy/`, `/terms/` | `legal.ts` |

All of these files are in `src/content/`. Company details, links, menu and footer are in `site.ts`.

- **Prices:** edit the plans in `pricing.ts`. The cards, calculator, contact form and chat assistant all use them. `SHOW_PRICING = false` hides them everywhere. A plan's `badge` is the small label on its card.
- **Lead freshness:** the site promises leads are still open when delivered, not a number of days.
- **Industries:** edit the list in `services.ts`. It also fills the contact form.
- **Testimonials:** `testimonials` in `home.ts`. Real clients only, with permission.
- **Social icons:** `social` in `site.ts`. Each icon becomes a link once its address is filled in.
- **3D field in the hero:** `src/components/marketScene.ts` (three.js).
- **Placeholders:** `npm run check:placeholders` lists every `[[PLACEHOLDER]]` still unfilled. Unfilled ones are hidden from visitors: the booking link, footer company details, social icons and FAQ extras appear once filled, and the legal pages show a short summary until every section has final text.
- **Sample sheet:** edit `public/sample-leads.xlsx` in Excel and keep the file name.

## AI features

| Feature | Where | Limit per visitor |
|---|---|---|
| Outreach assistant | `/ai-outreach/` | 8 an hour |
| Example matcher | `/services/` | 8 an hour |
| Chat assistant | every page | 30 messages an hour |

They use Claude Opus 5.5 through the Anthropic API. The model, safety fallback and limits are in `src/lib/ai.ts` and `src/app/api/`.

To turn them on:
1. Create an API key at https://platform.claude.com and **set a monthly spend limit** there.
2. Put it in `.env.local` as `ANTHROPIC_API_KEY`, and in your host's environment variables. Never commit it.
3. Rebuild or redeploy. The chat button appears only when the key was present at build time.

Without a key, the chat button is hidden and the two tools say they aren't connected.

The per-visitor limits are held in memory, so each server instance counts separately and a restart resets them. The spend limit is the real cap. For stronger protection, add a rate limit rule for `/api/` in the Vercel firewall.

The chat assistant answers from the files in `src/content/`, so update the text there and it follows.

## Deploy to Vercel

1. Push this folder to a GitHub repository and import it at vercel.com/new. The defaults are correct.
2. Project settings, Environment Variables: add `NEXT_PUBLIC_FORMSPREE_ID`, `ANTHROPIC_API_KEY` and, if used, `NEXT_PUBLIC_GA_ID`. With a GA4 ID set, visitors see a cookie banner and analytics loads only after they accept.
3. Redeploy after any change to these.

Static-only hosting no longer works, because the AI features need a server. Any host that runs Node can use `npm run build` and `npm start`. It must sit behind a proxy that sets `X-Forwarded-For` itself, because the visitor limits rely on that header.

## Domains

Leave the MX and TXT records alone, or email will stop working.

In Vercel project settings, Domains, add `prospact.io`, `www.prospact.io`, `prospact.in` and `getprospact.com`. Create the DNS records Vercel shows for each one at your registrar. Then edit every domain except `prospact.io` and set it to redirect to `prospact.io` (permanent).
