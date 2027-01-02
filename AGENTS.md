# AGENTS.md: gfropress-site (gfropress.com)

The G-Fro Press hub: brand home linking to the Books and Games sites, plus a compact "Our imprints" section with each imprint's medallion, books, covers, and Amazon links. It's static, hosted on GitHub Pages from `main` / root at https://gfropress.com.

## Layout
- `index.html`: hero (large G-Fro logo, tagline), Books and Games cards (to gfrobooks.com and gfrogames.com), Our imprints (book cards from one data list), About.
- `404.html`, `assets/` (CSS, `gfro-logo-192.png`, imprint medallions `*-240.png`, `covers/*.jpg`).
- Book cards: cover (about 100px wide, links to Amazon), title, price, and a "View on Amazon" button to `https://www.amazon.com/dp/<ASIN>`. Keep the book list identical to gfrobooks-site.

## Book list (update both sites together)
- Back Deck Books: Old Man on the Recliner Puzzles: Sudoku (B0HXD4XDCY, $10.99); Sudoku 2 (B0HXZ1SBT2, $10.99)
- Firelight Press: Sunday Mass & Scripture Companion (B0HXZDMH4X, $10.99)
- Firefly Creek Books: Hen-Fish and Friends: Book 1: Camping at Pinecone Cove (B0HX6DFCJM, $9.99); Lake Life Logic Puzzles: for Smart Kids Ages 8-12 (B0HWZ19NFJ, $9.99)
Covers are the live Amazon covers resized to 320px JPG. Never invent books, prices, or ASINs; take them from the brief.

## Known gotchas
- Old Man Sudoku 2 and Sunday Mass covers get new medallion versions after KDP review (around Jan 2, 2027). Swap only when the brief supplies the files.
## House rules (all G-Fro sites)
- Family-friendly, wholesome, kid-safe. No politics, influencer culture, or edgy content.
- Never put personal family names on the site (games' own Credits screens excepted). Never write "G-Fro Analytics, LLC" or "Froelich" in site copy. Brand is "G-Fro Press" (with a space).
- Imprints: Back Deck Books (adult puzzles), Firelight Press (journals and logbooks), Firefly Creek Books (kids' puzzle and picture books).
- PRs only: work on a new branch from the latest `main`, open one PR, never push to `main` or merge. The owner approves merges.
- Do NOT add, edit, or delete the `CNAME` file. GitHub manages it from the Pages custom-domain setting. DNS (Cloudflare, gray cloud) is handled outside the repo.
- Plain static HTML/CSS/JS. No bundler, no frameworks, and no new dependencies unless the brief names them.
- Keep diffs small. Batch related fixes into one run. Stop-if-stuck: if the same step fails 2–3 times, stop and report what is blocked instead of retrying.

## Look (Cabin bookshelf cards on a starry-night page)
- Page background: vertical gradient #1B2D5C to #0D1838, with a CSS-only cream/white star speckle. Header/footer #0A1430, border rgba(247,241,227,0.15).
- Text on the dark page: cream #F7F1E3, muted #C9BFA8, links #E9C98B (hover #F7F1E3, underlined). Focus ring on dark areas: 2px #E9C98B.
- Cards and panels stay cream: card/panel #FFFBF2, card border #8A7560, body text #3B2A1E, muted #6B5442, headings and links #2F5233 (link hover #1F3A23), maroon accent #7A2E2E used sparingly.
- Primary button: background #7A4E2D, text #FFF8EC, hover background #5E3A20. Secondary button: 1px #7A4E2D border, text #7A4E2D, transparent background.
- Focus ring inside cards: 2px #2F5233. Keep WCAG AA contrast (body text 4.5:1 or better; large text and UI 3:1 or better).
- Header: G-Fro logo (`assets/gfro-logo-192.png`, about 40px) plus the "G-Fro Press" wordmark. Nav: Home (gfropress.com), Books (gfrobooks.com), Games (gfrogames.com).
- Footer: "© 2026 G-Fro Press" plus "Follow us on X: @GFroPress" (https://x.com/GFroPress).
- Images: optimized, under ~60 KB each, with width/height set, `loading="lazy"` below the fold, and real alt text.

## Checks before opening a PR
- Serve locally: `python3 -m http.server 8000`, then open each changed page.
- At 360px wide: no horizontal scroll and no overlapping text. Desktop at 1280px looks balanced.
- No 404s in the browser console for assets. All external links use `target="_blank" rel="noopener"`.
- Screenshots only when the layout is the point: at most 2 (desktop plus 360px).
