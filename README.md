# Quezon City Budget Transparency Portal

Every FY 2027 budget project for **Quezon City, Metro Manila** in the National Expenditure Program (NEP) and the House bill (House Bill 10858): what each version gives, what was added or dropped, and the page of the source document for each figure. Beside it, the enacted budgets of 2020–2026 for the same area.

All figures come from the public [BetterGov.ph Budget API](https://budget.bettergov.ph/docs), the same data behind [budget.bettergov.ph](https://budget.bettergov.ph). There is no backend and no database; amounts are as published, not spending.

## How this portal decides what is its own

Set in [`portal.config.ts`](portal.config.ts), the one file a fork edits:

- **Offices** — every DPWH line listed under `Quezon City 1st District Engineering Office` and `Quezon City 2nd District Engineering Office`. The 1st serves districts 1, 2, 5 and 6; the 2nd serves 3 and 4. A shared office's money is shown once, whole, never split between districts.
- **Place name** — every line in the four programs (DPWH, farm-to-market roads, health facilities, irrigation) whose title names "Quezon City" in region NCR, or gives no region. This catches Central Office lines.
- **Districts** — cards for `leg:quezon-city:1st` through `6th`, with their representatives.
- **Exclusions** — none at launch. Any line removed by hand is listed with its reason on the About page; nothing is hidden silently.

## Rules these figures keep

- The NEP and the House bill are two versions of one budget: they are **compared, never added**.
- A dash means "this document has no such line", never zero.
- "In the House bill only" and "In the NEP only" are **candidates to check**, not confirmed insertions or deletions.
- Disclaimers are printed from the API response itself, so their wording cannot drift from budget.bettergov.ph.
- Enacted amounts (2020–2026) are appropriations — the authority to spend, not spending.

## Run it locally

```bash
npm install
npm run check     # counts every query against the live API (exit 1 on a broken config)
npm run dev       # http://localhost:5132
npm run build     # static files in dist/
```

`npm run setup` regenerates `portal.config.ts` from the live API for a different LGU or DPWH office. Upstream docs: [Start Your Budget Portal](https://lgu.bettergov.ph/budget-guide).

## Deploy

This copy is published through **Lovable** (imported from this GitHub repository).

- Keep [`vite.config.ts`](vite.config.ts) as it is: its `portalHtml` plugin fills the page title, description and link-preview tags from `portal.config.ts`. If the Lovable preview fails on port 5132, change `server.port` / `strictPort` there.
- Build command: `npm run build` (`tsc -b && vite build`).
- After the portal is live, set `siteUrl` in `portal.config.ts` to its URL and republish, so link previews point at the right address.

The template also ships configs for Vercel (`vercel.json`), Netlify (`netlify.toml`) and Cloudflare Workers (`wrangler.jsonc`). Any static host works, as long as unknown paths serve `/index.html` (client-side routes).

## Listing in the BetterGov.ph directory

Once live, this portal is added to `BUDGET.md` in [jmacj/better-lgu-directory](https://github.com/jmacj/better-lgu-directory) as a standalone portal (PR title: `Add Quezon City budget portal to directory`). The Quezon City row in that directory's `README.md` (🔵 Planned, previously ⚠️ Stale / 🤝 Open for Adoption) is adopted by [@torralbaronnel-source](https://github.com/torralbaronnel-source).

## Credit and licence

Fork of [bettergovph/transparency-portal](https://github.com/bettergovph/transparency-portal) (MIT). Maintained by [@torralbaronnel-source](https://github.com/torralbaronnel-source). Budget documents are works of the Philippine government; comparison data carries the notices printed on every page.
