# Nishal · Miss Sunshine ☀

A mobile-first, single-page site made for Nishal.

## What's in here
- `index.html` – the whole site (styles and script inline)
- `assets/p1.webp … p6.webp` – the six photos (cropped to remove Instagram UI)
- `assets/bg/*.webp` – background photography (Unsplash, free licence)
- `assets/og.jpg` – the preview image shown when the link is shared
- `.github/workflows/pages.yml` – auto-deploys to GitHub Pages on push to `main`

## Publish
Upload everything in this folder to the repo root (replace the old `index.html`
and delete the broken `assets/nishal-sprite.webp` and `assets/nishal-gallery.webp`),
commit to `main`, and Pages redeploys in about a minute.

Music uses the Spotify embed; phones usually need one tap on Play.

## Music
Tapping "Open your little world" starts *Cinnamon Girl* straight away.
- If `assets/song.mp3` exists, the site plays that file (most reliable on iPhone).
- Otherwise it plays the official audio from YouTube (Lana Del Rey - Topic channel).
- If a browser still blocks sound, the player slides up with a "Tap ▶" prompt;
  if YouTube refuses the embed, a Spotify player is shown instead.
