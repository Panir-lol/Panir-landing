# Panir.lol — Landing Page

Official landing page for [Panir.lol](https://panir.lol): a warm chat space for friends, communities and teams, with text channels, voice & video, bots and a Discord-compatible official API.

## What's in this repo

The repository root **is** the website (static, self-contained HTML/CSS/JS + Vazirmatn web fonts). No build step, no dependencies:

- `index.html` — the landing page (Persian, RTL)
- `404.html` — custom not-found page
- `assets/` — CSS, JS, fonts, images (all self-hosted)
- `manifest.webmanifest`, `robots.txt`, `sitemap.xml`, `favicon.ico`

## Deploy

- **Cloudflare (primary):** static files are uploaded via the Workers Static Assets direct-upload API. Custom domain: `panir.lol`.
- **GitHub Pages (fallback):** enable Pages with source `main / (root)` to publish at `https://panir-lol.github.io`.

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
