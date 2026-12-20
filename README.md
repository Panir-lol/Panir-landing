# Panir.lol — Landing Page

Official landing page for [Panir.lol](https://panir.lol): a warm chat space for friends, communities and teams, with text channels, voice & video, bots and a Discord-compatible official API.

## What's in this repo

The repository root **is** the website (static, self-contained HTML/CSS/JS + Vazirmatn web fonts). No build step, no dependencies:

- `index.html` — the landing page (Persian, RTL)
- `404.html` — custom not-found page
- `assets/` — CSS, JS, fonts, images (all self-hosted)
- `manifest.webmanifest`, `robots.txt`, `sitemap.xml`, `favicon.ico`

## Deploy

- **GitHub Pages (live):** enabled on branch `main` (source: repository root), published at
  <https://panir-lol.github.io/Panir-landing/> — every push to `main` redeploys automatically.
- **Cloudflare Pages (optional mirror):** a Pages project `panir`
  (<https://panir-6zi.pages.dev>) exists in the Cloudflare account; it is not deployed yet,
  so use the GitHub Pages URL above for now.
- A `panir.lol` apex/custom-domain rollout is pending; the apex currently 308-redirects to
  `app.panir.lol`, so the landing lives on the URLs above until that changes.

## Structure

```
header (sticky, mobile menu)
hero  -> live app-window mockup + floating 3D chips + stats strip
features -> bento cards with 3D SVG icons and mini app previews
tour  -> tabbed previews (chat / community / voice)
devices -> realistic laptop / tablet / phone frames showing the UI
developers -> API + Gateway intro with a code sample
CTA + footer
```

All visuals are hand-built HTML/CSS/SVG (inline icon sprite, CSS device frames) so the page stays fast and dependency-free. Motion is disabled under `prefers-reduced-motion`.
