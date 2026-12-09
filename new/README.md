# Bramble Page — Website

The official Bramble Page brand site: Home, Guides, About, plus the
product sales page (`guide.html`).

## Files

| File | What it is |
|---|---|
| `index.html` | Home — brand hero, featured guide, categories |
| `guides.html` | The catalog — every title, live and upcoming |
| `about.html` | Who we are, how we work, contact |
| `guide.html` | The product sales page (the big one, self-contained) |
| `styles.css` | The whole design system (colors, type, layout) |
| `fonts/` | Libre Baskerville, subset (woff2 + ttf fallback) |
| `cover.jpg` | Featured guide cover |

## Deploy (2 minutes, no code)

1. Go to **https://app.netlify.com/drop**
2. Drag **this entire folder** onto the page.
3. Create the free account it asks for (so the site stays yours).
4. You get a live URL — e.g. `https://something.netlify.app`.
5. Paste that URL into the Nestuge form's website field. ✅

After you buy `bramblepage.com`: Netlify → Domain management → Add domain →
set the two Netlify nameservers in Namecheap (full steps in the original
deploy README, Option B). Free HTTPS is automatic.

## How to add a new guide later (no coding, ever)

**Option 1 — hand it to the AI (recommended):**
Send it: title, subtitle, 1–2 sentence description, price, cover image (or
ask for one to be designed), and the Gumroad/Nestuge product link. It gets
added to the site, rebuilt, and you re-drag this folder to Netlify. Total
time on your side: ~2 minutes.

**Option 2 — admin panel (when the catalog grows):**
A login form at `bramblepage.com/admin` — fill in the fields, click
Publish. This can be added later; it needs the site connected to a GitHub
account (free).

## Wiring buy links (one-time, when stores go live)

The sales page (`guide.html`) currently scrolls to its offer section with
buttons that don't link out yet. Once the Gumroad and Nestuge listings
exist, update the two buy links in `guide/guide.html` (or ask to have it
done) — that's the only edit needed.

## Rebuild after any change (optional — only if editing by hand)

The site is generated from `/home/user/guide/build_site.py`. New guides =
add an entry to `GUIDES` at the top of that file, run
`python3 build_site.py`, re-drag the folder.
