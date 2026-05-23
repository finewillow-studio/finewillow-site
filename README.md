# finewillow-site

Source of the studio site at https://finewillow.com.

Stack: static HTML/CSS served via Cloudflare Workers Static Assets.

---

## Repo layout

```
.
├── public/             ← everything that becomes the live site
│   ├── index.html      ← homepage with product cards
│   ├── styles.css
│   ├── privacy.html
│   ├── terms.html
│   ├── 404.html
│   ├── robots.txt
│   └── sitemap.xml
├── wrangler.jsonc      ← Cloudflare Worker config (do not touch unless needed)
└── README.md
```

Anything outside `public/` is **not** served. That is why `.git/` and `wrangler.jsonc` don't leak.

---

## Deploy pipeline

```
local edit  →  git push  →  Cloudflare auto-build  →  ~30 sec  →  live
```

Two remotes are wired up. Push to either pushes the same content; Cloudflare watches GitHub.

```bash
cd ~/Documents/Coding/Finewillow/site
git push origin main       # gitea (mirror)
git push github main       # github (Cloudflare watches this one — triggers deploy)
```

Convenience: `git push origin main && git push github main` to ship to both.

---

## How to add a new product card

### 1. Open `public/index.html`

Find the `<section class="projects">` block. Each product is one `<a class="card">`.

### 2. Add a new card by copying the template

```html
<a class="card" href="https://YOURDOMAIN.com" rel="noopener">
  <div class="card-name">Productname</div>
  <div class="card-desc">One sentence — what it does, who it's for.</div>
  <div class="card-link">YOURDOMAIN.com →</div>
</a>
```

### 3. Style rules (so cards stay consistent)

- **Product name (`card-name`)**: as the brand spells it (e.g. `Channelfolio`, not `channelfolio`).
- **Description (`card-desc`)**:
  - One sentence, ends with a period.
  - Maximum ~80 characters.
  - Says what it *does*, not what it *is* ("Forward SMS to..." beats "An SMS platform").
- **Link (`card-link`)**: bare domain + arrow, no `https://`. Lowercase.

### 4. Order matters

Cards are listed in priority order: active products with traffic first, then quieter ones, then `(coming soon)` at the bottom.

For "coming soon" entries, append a muted note to the description:

```html
<div class="card-desc">Short description. <em style="opacity:.6;">(coming soon)</em></div>
```

### 5. Commit and push

```bash
cd ~/Documents/Coding/Finewillow/site
git add public/index.html
git commit -m "feat(site): add Productname card"
git push origin main && git push github main
```

### 6. Verify

Wait ~30 seconds, then check:

```bash
curl -s "https://finewillow.com/?v=$(date +%s)" | grep -oE 'card-name">[^<]+'
```

You should see your new product in the list.

If you don't see it immediately in the browser, hit `Cmd + Shift + R` to bust the browser cache. Cloudflare edge cache busts itself on each new deploy.

---

## How to remove a card

Just delete the corresponding `<a class="card">…</a>` block in `public/index.html`. Commit, push.

---

## How to update an existing card

Edit the text in place. Same flow:

```bash
git add public/index.html
git commit -m "tweak(site): refresh Productname description"
git push origin main && git push github main
```

---

## Reciprocal footer on the new product

When you add a card pointing to a product site, that product site should carry a footer link back:

> A product by [Finewillow](https://finewillow.com)

Style is whatever fits that product's footer aesthetics — subtle, not a banner. Examples already in production:

- `x2chat.com` — `.footer` block right after the existing footer in `index.html`
- `resolvepack.com` — `.studio-attribution` div in `site-footer`
- `smssender24.com` — `.studio-attribution` div in `footer-bottom`, with `footer.studio` i18n key

This footer is the whole point of the umbrella. Without it on the product, there is no studio.

---

## Local preview (optional)

If you want to preview before pushing:

```bash
cd ~/Documents/Coding/Finewillow/site/public
python3 -m http.server 8080
# open http://localhost:8080
```

That's enough for static HTML. The Worker doesn't add behavior on top.

---

## Editing styles

`public/styles.css` controls everything visually. Key tokens at the top:

```css
:root {
  --bg: #0f1115;       /* page background */
  --fg: #e7e3d9;       /* main text */
  --muted: #8a8a85;    /* secondary text */
  --line: #1c1f26;     /* borders */
  --accent: #c9d6a7;   /* willow green — links, brand mark */
}
```

Touch these to reskin without rewriting components.

---

## What NOT to do

- ❌ Don't move files out of `public/` — Cloudflare won't serve them.
- ❌ Don't put any analytics / tracking script on this site without thinking. The studio site doesn't collect anything; that is the point.
- ❌ Don't add a real privacy policy or terms text to `privacy.html` / `terms.html` without a lawyer review. The current text is intentionally a placeholder.
- ❌ Don't push more than 4–5 cards. Curated > exhaustive.

---

## Rollback if something goes wrong

```bash
# show recent commits
git log --oneline -10

# revert the last commit (keeps history clean — creates an inverse commit)
git revert HEAD
git push origin main && git push github main
```

Or roll back through Cloudflare dashboard:
- Workers & Pages → finewillow-site → Deployments → pick a previous deployment → **Rollback**.

---

## Server fallback (for emergency only)

If Cloudflare Workers is somehow down for an extended period, the original site files are still on the `fw` server. To re-enable:

```bash
ssh fw 'ln -sf /etc/nginx/sites-available/finewillow /etc/nginx/sites-enabled/finewillow && nginx -t && systemctl reload nginx'
```

Then in Cloudflare DNS, re-add A records:
- `finewillow.com` → `178.105.204.235` (Proxied)
- `www.finewillow.com` → `178.105.204.235` (Proxied)

(But you would also need to remove the Workers Custom Domains first, or the Worker routes will keep winning.)
