# cirro-cloud.com — hosting & video asset notes (v2)

Single static page: `index.html` + video/poster assets. Hosted free, ad-free, on **GitHub Pages**
(repo `RobWalkersGit/cirro-cloud`, branch `main`, root). DNS is on Cloudflare (DNS-only records pointing at GitHub);
HTTPS is Let's Encrypt via Pages, auto-renewing. Do not change DNS to update the site — just push files.

## The video (v2: pure cirrus, no aircraft parts)
Generated with Grok Imagine (text-to-video, 1080p, 15 s, 24 fps), one take per orientation (16:9 and 9:16),
open sky only. Both takes were checked frame by frame: no cockpit, windshield, pillars, wings, text or artifacts.
The loop is made with an ffmpeg 1.5 s crossfade of the end into the start (final length 13.46 s).

**Resolution, honestly:** the generator's native output is 1920x1056 (landscape) and 1056x1920 (portrait).
`hero-2560.*` (2560x1440) is a lanczos **upscale** of the landscape take (after a slight 1878x1056 crop to 16:9);
`hero.*` (1920x1080) is a ~2% lanczos upscale of the same crop; `hero-mobile.*` is downscaled. The portrait files are native.

| File | Size px | Use | MP4 (H.264) | WebM (VP9) |
|---|---|---|---|---|
| hero-2560 | 2560x1440 (upscaled) | desktop screens wider than 1920 device px | 2.9 MB | 0.9 MB |
| hero | 1920x1080 | normal desktop / laptop | 1.4 MB | 0.57 MB |
| hero-mobile | 960x540 | landscape phones, windows <= 900 px wide | 0.35 MB | 0.20 MB |
| hero-portrait | 1056x1920 (native) | portrait phones / tablets | 1.7 MB | 0.61 MB |
| hero-portrait-small | 576x1024 | portrait with Save-Data / 2G-3G / tiny screens | 0.36 MB | 0.24 MB |
| poster.jpg / poster-portrait.jpg | 1920x1080 / 1056x1920 | first paint, reduced motion, autoplay blocked | 47 KB / 62 KB | |

MP4: H.264 High, CRF 24-29 with a max-rate cap, `+faststart`, AAC 64 kbps. WebM: VP9 constrained-quality, Opus 48 kbps.
Every file includes the audio track.

## How the source is chosen
`index.html` has a small script (no <source media>, which is inconsistent on <video>). It picks a file from the window size:
portrait (height > width) -> `hero-portrait` (or `-small` if Save-Data/slow network or < 620 device px wide);
landscape <= 900 px wide -> `hero-mobile`; > 1920 device px (dpr capped at 2) -> `hero-2560`; otherwise `hero`.
Format: MP4 if the browser says it can play H.264, else WebM; if the first choice errors, it tries the other.
It re-picks (debounced) on resize/rotation and keeps the playback position. With JS disabled, a `<noscript>` plain video of `hero.mp4` is used.

## Layout
Video is `position: fixed; inset: 0; width: 100%`, height `100vh` -> `100svh` -> `100dvh` (best supported wins), `object-fit: cover;
object-position: center`; html/body are `overflow: hidden` with background #0a427e plus the poster, so there are no bars, scrollbars or distortion.
Viewport meta: `width=device-width, initial-scale=1, viewport-fit=cover`. The wordmark "cirro cloud" is centered with
safe-area-inset padding, weight 200, 58% white, sized with clamp().

## Audio behavior (and why)
Browsers only autoplay **muted** video, and the page has no buttons, so: it autoplays muted; on the first
`pointerdown`, `keydown` or `touchstart` anywhere it sets `video.volume = 0.5` and `muted = false`.
The take's own audio was near-silent (about -39 dB mean), so the files carry a synthesized, seamlessly looped soft wind bed
(filtered brown/pink noise, slow swell, its own 1.5 s crossfade) baked in at about **-6 dB** (about -28 dB mean), so it is
never loud, and the 0.5 volume halves it again. If you do not want sound at all, remove the `unmute` block in the script.
Reduced motion: the video is never loaded; the poster shows. Autoplay blocked or iOS Low Power Mode: the poster stays and playback starts on first touch.

## Swap the video
1. Make a seamless loop (crossfade end into start), then encode each size above (keep names, MP4 with `-movflags +faststart`).
2. Replace the files in this folder and regenerate `poster.jpg` and `poster-portrait.jpg` from a frame.
3. **Bump `V` in the script in `index.html` and the `?v=` on the poster URLs** (currently 2). `git add -A && git commit && git push`.

## Cache notes
GitHub Pages serves assets with `Cache-Control: max-age=600` and supports range requests (needed for video seeking).
Because file names are reused, the `?v=2` query string is what forces browsers/CDNs to refetch after an update; without bumping it,
visitors may see the old video for up to 10 minutes or longer in aggressive caches. Pages builds take about 1 minute after a push.
Files must stay under GitHub's 100 MB limit (the whole site is about 9 MB).

## Files in this folder
`index.html`, `hero*.mp4`, `hero*.webm`, `poster.jpg`, `poster-portrait.jpg`, `CNAME` (cirro-cloud.com), `.nojekyll`, `HOSTING.md`.
