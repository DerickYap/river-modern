# River Modern

A bespoke, cinematic landing page for a (fictional) riverside property launch. The
page is a **scroll-scrubbed film**: a continuous flythrough video plays forward and
back as you scroll, with oversized typography and editorial copy layered over it.
Day or dusk, the journey runs from the water, through the grounds, up into the
residences — paced entirely by the scroll.

Built with **Next.js (App Router) + Tailwind CSS**. No WebGL/Three.js — just a
`<video>` driven by scroll, so it's light and runs everywhere.

## Run it

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # production build
```

## How it works

- `useScrollProgress` — a tall scroll container drives a normalized progress 0→1,
  damped in a single `requestAnimationFrame` loop so scrubbing is buttery.
- `ScrubVideo` — a full-screen muted video; it's "primed" with a play→pause (so
  browsers actually repaint on seek), then `currentTime` is set from the damped
  progress. Self-paced seeking (never seeks while a seek is in flight) keeps it
  from backing up. Falls back to a poster image if the video can't load.
- `Overlay` — the six story beats; each beat's headline + copy fades/lifts in as
  the scroll nears its `at` position.
- `Chrome` — the wordmark, a scroll hint, and a progress bar.
- `Fallback` — a static article version, shown automatically for `prefers-reduced-motion`.

## Edit it

Everything lives in [`content/river-modern.ts`](content/river-modern.ts):

- `scrollLength` — how many viewport-heights the film is stretched across (longer = slower scrub).
- `beats[]` — copy + each beat's `at` (0–1, where it lines up in the film) and `align`.
- `video` — the clip + poster.

## Swap in your own film

Drop your video at `public/river-modern/flythrough.mp4` (and optionally a still at
`public/river-modern/poster.jpg`). Use **one continuous, steady shot**. For smooth
scrubbing, re-encode with frequent keyframes + fast-start:

```
ffmpeg -i your.mp4 -an -c:v libx264 -g 1 -movflags +faststart \
  -pix_fmt yuv420p public/river-modern/flythrough.mp4
```

`-g 1` makes every frame a keyframe, so any seek is instant. (Sparse-keyframe
videos seek slowly and scrub with lag.)

## Notes

River Modern is fictional, for demonstration. The included clip is a placeholder.
