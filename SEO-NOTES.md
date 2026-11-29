# SEO notes: Firdous Ahmad portfolio (v4)

## What changed in v4 (inspired by a reference portfolio, using only YOUR facts)
- **Stack is now a grouped board** (Core, Frontend, Backend and data, AI and search, Cloud and DevOps), all visible to Google and visitors, with counts.
- **New Leadership section**: four cards, each taken from your CV (team of eight, code review and mentoring, Docker + GitHub Actions same-day releases, Team Lead title).
  Please confirm card 04 ("designed the system and shipped code with the team") matches how you actually worked; it is inferred from your title.
- **Contact**: tiles for Email, WhatsApp, Call, LinkedIn, GitHub and CV, plus clearer service choices in the form.
- **Languages** row (English professional, Urdu native, from your CV).
- **privacy.html** describing exactly what the contact form and site store. Linked in the footer; set to noindex.
- Light/dark choice is remembered; subtle 3D hover on cards (mouse devices only, off for reduced-motion); nav highlight clears in Contact.
- **Recommendations**: a commented-out template is in index.html. Only add REAL ones (ask colleagues for LinkedIn recommendations, with permission).

## Deliberately NOT copied from the reference
- His text, quotes, recommendations, photos, "top-ranked on Upwork" claim and project descriptions. They are his, and they would be false on your site.
- Its `meta keywords` tag (Google ignores it) and a very long `knowsAbout` list of "X developer" phrases (reads as keyword stuffing).
- Its FAQ structured data: Google no longer shows FAQ rich results for sites like yours, and its markup was written in third person while the page text was first person. Markup should match visible text.

# Earlier notes (v3, GitHub Pages: firdousahmadkhosa.github.io/portfolio/)

## Deploy
Upload the CONTENTS of this folder into your `portfolio` repo (index.html at the repo root, plus fonts/, og-image.png, etc.).
Put `logo.jpeg` next to index.html. It was not in the files I received; until then the avatar shows "FA".

## What changed in v3
- **Fixed broken assets on your subpath.** Fonts, favicon, apple icon and the CV download used root-relative links (`/fonts/...`) that point at
  `firdousahmadkhosa.github.io/fonts/...`, which doesn't exist. They are now relative, so they work at `/portfolio/` and at any future domain.
- **WhatsApp button**: fixed bottom-left on every screen and scroll position, opens a chat with a pre-filled message, hover label on desktop,
  gentle pulse (off for reduced-motion), clears the footer so no link is covered.
- **Remote / on-site / relocation** added to: hero badge and meta strip, intro paragraph, profile card ("Based in", "Work mode"),
  a "Work location" block, FAQs ("Do you work remotely or on site?", new "Are you willing to relocate?"), contact row, meta description, share image.
- **CSS bug fixed**: styles I added in the previous version were placed before your main stylesheet and were silently overridden
  (e.g. the rule that stops background animation on phones). They now load last.
- Removed `_headers` and `set-domain.sh`: GitHub Pages ignores headers, and your domain is already set.

## Google Search Console (do this first after deploying)
1. Add a **URL-prefix** property: `https://firdousahmadkhosa.github.io/portfolio/` (a Domain property isn't available on github.io).
2. Verify with the HTML-tag method: paste the tag at the marked comment in index.html's `<head>` and redeploy.
3. Submit `https://firdousahmadkhosa.github.io/portfolio/sitemap.xml`, then URL Inspection → Request indexing.
4. Run the Rich Results Test and PageSpeed Insights (mobile). Targets: LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1.

## Crawlers read robots.txt only from the host root
`portfolio/robots.txt` is not read on a project site (GitHub Pages allows crawling by default, so nothing is blocked).
If you want a real one, create a repo named `firdousahmadkhosa.github.io` and put `optional-user-site-root/robots.txt` at its root.

## Best free upgrade: host at the root
Rename the repo `portfolio` to `firdousahmadkhosa.github.io`. The site then lives at `https://firdousahmadkhosa.github.io/` (shorter URL, root robots.txt
and sitemap work, simpler Search Console). If you do, change `/portfolio/` to `/` in the canonical, og:url, og:image, twitter:image and JSON-LD URLs in index.html,
and in sitemap.xml and robots.txt. Asset paths are already relative, so nothing else changes.
A custom domain later is stronger still. GitHub redirects the old github.io address to it once configured.

## Verify these before publishing
- **Email**: site uses firdouskhosa@gmail.com; the CV PDF lists firdous.ahmad.dev@gmail.com. Use one everywhere.
- **Dates**: site shows Techreneur 2020 to 2021 and MS 2021 to 2023; the CV PDF shows 2021 for both.
- CV PDF typos: "Verel" should be "Vercel"; "OAuth 2.0Databases & ORM" is missing a line break.
- "Replies within 24 hours" and the FAQ pricing answer are commitments. Edit them to match reality.
- "4 enterprise analytics products owned" matches your CV. Change `data-to="4"` only if you can substantiate a higher number.
- Send one test message through the contact form after deploying (FormSubmit may ask you to confirm your email first).

## Keyword targets (HYPOTHESES: no volume data available; validate in Search Console)
firdous ahmad · full stack developer lahore / pakistan · remote full stack developer · full stack developer willing to relocate ·
MERN / PERN developer · next.js / node.js developer for hire · multi-tenant saas developer · elasticsearch developer · RAG / LLM developer ·
aws solutions architect pakistan.

## Biggest remaining lever: real case-study pages
Give each project its own URL with 600+ words of original detail: the problem, your decisions and rejected alternatives, measured results
(how was the ~10x dashboard speedup measured?), and a real screenshot or diagram. Don't publish thin pages built from three bullets.
