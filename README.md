# Aconite user manual

The documentation site for **Aconite**, a filters-forward analog-modeling
polysynth by **Alkaloid Audio**. Built with [Astro](https://astro.build) +
[Starlight](https://starlight.astro.build).

This repository holds only user-facing material: the authored manual prose and
interface screenshots. It contains no synth source, no DSP, and no internal
tooling.

## Develop

Requires Node.js. Install dependencies and start the dev server:

```sh
npm install
npm run dev
```

The site runs at `http://localhost:4321/` (served at the root — no `base` path).

## Build

```sh
npm run build      # outputs static site to ./dist
npm run preview    # preview the production build locally
```

## Project structure

```
src/
  content/docs/       the manual, one Markdown/MDX file per page
  styles/custom.css   the Aconite theme (dark, warm-amber accent)
  assets/screenshots/ interface PNGs (see SCREENSHOTS.md)
astro.config.mjs      site config + sidebar (mirrors the manual outline)
.github/workflows/    GitHub Pages deploy
```

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds the site
and publishes it to **GitHub Pages**. The site is served from the root of the
custom subdomain **`aconite.alkaloidaudio.com`** (pinned by `public/CNAME`), so
`astro.config.mjs` sets `site` to that domain and has **no `base` sub-path** —
paths resolve at the domain root (e.g. `/audio/x.mp3`).

## Sharing audio

`public/audio/` is the host directory. Astro copies `public/` verbatim to the
site root, so a file at `public/audio/foo.mp3` is served at `/audio/foo.mp3`.
There are two shareable link forms for any track:

1. **Raw file (zero-friction):** drop `public/audio/foo.mp3` and it is
   immediately playable at
   `https://aconite.alkaloidaudio.com/audio/foo.mp3` — every browser renders
   its native audio player for a bare mp3 URL. Nothing else required.
2. **Branded player page:** a clean standalone page at
   `https://aconite.alkaloidaudio.com/listen/foo/` with the track title, an
   Aconite / Alkaloid Audio wordmark, and a native `<audio controls
   preload="none">` player. These pages are **not** in the manual sidebar/nav;
   they exist only to be linked directly.

**To add a new track:**

1. Drop the mp3 into `public/audio/<slug>.mp3` (mp3 only — universal, small).
2. Add an entry to [`src/data/tracks.json`](./src/data/tracks.json):
   `{ "slug": "<slug>", "title": "<Track Title>" }`. The `slug` must match the
   mp3 filename (without `.mp3`).
3. `npm run build`. The player page is generated at `/listen/<slug>/` by the
   dynamic route [`src/pages/listen/[slug].astro`](./src/pages/listen/[slug].astro)
   (via `getStaticPaths` over the manifest — Astro can't enumerate `public/` at
   build time, hence the small JSON manifest).

The raw-file link (form 1) works the moment the mp3 is deployed, even without a
manifest entry; the manifest is only needed for the branded `/listen/` page.

A note on paths: the player page builds the mp3 URL from Astro's `BASE_URL`, so
if a `base` sub-path is ever reintroduced the link form becomes
`https://<host>/<base>/audio/<slug>.mp3` and `.../<base>/listen/<slug>/`
automatically.

## Screenshots

Interface images are PNGs exported from the running synth. See
[`SCREENSHOTS.md`](./SCREENSHOTS.md).
