# Carlisle's Auto Service — Demo Site

Single-page demo built for **Carlisle's Auto Service**, an independent Mercedes-Benz
specialist and full-service auto repair shop in Lakeland, FL. Demo-first pitch under the
Wilson's Websites workflow.

## Business

- **Name:** Carlisle's Auto Service
- **Address:** 324 S Lake Parker Ave, Lakeland, FL 33801
- **Phone / text:** (863) 683-0895 → `tel:+18636830895` / `sms:+18636830895`
- **Rating:** 4.6 ★ across 141 Google reviews
- **Current web presence:** none (no website)

## Angle

Lakeland's classic-Benz whisperer — warmer and more personal than the region's other
Mercedes/European demos. Deep Mercedes-Benz expertise (modern, classic, AMG), "knows more
about Mercedes than Mercedes does," a lot cheaper than the dealer, same-day A/C compressor
turnarounds (ice-cold), and saving customers from unnecessary thousand-dollar repairs — plus
honest general repair for all makes. Specialist named (John) is referenced once in narrative
copy; no owner-shrine section.

**Reviews used (real names, from Google):** Hugh Paulk (5★, SL55 AMG — "knows more about
Mercedes than Mercedes does and a lot cheaper than the dealer"), Ali Block (5★, 20+ years
owning Benzes — "without question the best specialist we have encountered," classic Benz
care), Matt Wright (5★, A/C compressor same-day, ice cold, reasonable price).

## Design

- **Display font:** Ramaraja (Google Fonts) — elegant classic display for headings/brand.
- **Body font:** Biryani (Google Fonts, weights 300/400/600/700/800).
- **Palette:** warm espresso-walnut base (`#211610` / `#3a2818`), warm cream/ivory
  (`#f6efe2` / `#fbf6ec`), cognac-leather accent (`#b56a2f` / `#8c4d1e` / `#d18a4c`), star
  gold (`#c69233`). Deliberately warm and leather-toned to differentiate from the two other
  Mercedes/European demos: Werner's European Imports (cool anthracite / oxblood, Bodoni Moda +
  Commissioner) and German Elite Auto (cool carbon / titanium / ice-blue, Michroma + Cantarell).

## Images

Unsplash only, each verified HTTP 200, viewed for topical fit, and globally unique across all
`websites/*/index.html` (0 collisions):

- Hero / og:image — `photo-1662582038104-f3d660ebad6a` (row of classic W123 Mercedes in a warm, string-lit hall)
- Specialist band — `photo-1676222618736-65c42193b409` (dark-teal classic Mercedes coupe front, chrome grille)
- Gallery 1 — `photo-1661297663391-8e01b41c8b7f` (blue classic 190SL convertible — classic Benz care)
- Gallery 2 — `photo-1698612769032-498c185cb333` (black classic Mercedes roadster, headlights on — service & repair)
- Gallery 3 — `photo-1624343747608-85a728776125` (black Mercedes coupe grille & star — all makes)

Gallery is labeled as stock placeholders to be swapped for real shop photos after the sale.

## Compliance / guardrails

- `noindex` + DEMO comment present; removed when the site goes live.
- E.164 `tel:`/`sms:` links; no fixed mobile call bar; sticky-header call button.
- Absolute `og:image`; `og:url` → `https://wilsonramstead.github.io/carlisles-auto/`.
- LocalBusiness (`AutoRepair`) JSON-LD with `aggregateRating` 4.6 / 141.
- "Website by Wilson Innovations" footer credit → https://wilsoninnovations.net.
- No owner-shrine section; no invented hours, emails, license/insured claims, founding year,
  certifications, or 24/7 claims. No contact form (phone/text is the CTA).
- Mobile guardrails: `overflow-x:clip`, brand name wraps ≤560px, longhand padding, `min-width:0`
  on grid/flex children, `overflow-wrap:break-word`.

## Domain

- `carlislesauto.com` — **available** (~$11/yr, Porkbun/Cloudflare). README note only; not
  registered. Register and point at the live site after the sale.

## Deploy (when approved — not done yet)

```
cd websites/carlisles-auto
git init && git add -A && git commit -m "Carlisle's Auto Service demo"
gh repo create wilsonramstead/carlisles-auto --public --source . --push
gh api -X POST repos/wilsonramstead/carlisles-auto/pages -f "source[branch]=master" -f "source[path]=/"
```

Live URL: `https://wilsonramstead.github.io/carlisles-auto/`
