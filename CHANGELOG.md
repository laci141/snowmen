# Changelog

## 2026-12-21

### Added
- `video/snowman.mp4` + `poster.jpg`: the kids really move now; the film drives the time of day.
- Brook sparkles found from the film's own pixels.
- Day cycle from dawn to dusk: warm sunrise and sunset glow, sun rays, blue dusk.
- Snowfall from Winter Cabin with intensity slider, wind direction (auto or manual), gusts and swirls.
- Synthesized sound: birdsong, a few small bells and the brook, each with its own volume.
- Cloudflare Workers deploy files: `wrangler.jsonc`, `_headers`, `.assetsignore`.
- Controls: time scrubber, play/pause, speed 0.5×–2×, HU/EN/RO/DE.
- Flowing-water streaks that travel down the brook.
- Cabin windows glow with a soft, warm amber light, faint by day and stronger at dusk.
- Grey chimney smoke drifts up all day, wandering with the wind.

### Changed
- Step caption: box 30% smaller, text 20% smaller.
- More snow: +50% at the lightest flurry, +30% at the storm.
- Stream sound at most 10% of its former loudness.
- Snowfall about 60% heavier all day (×1.3, then ×1.25).
- Late afternoon stays close to the film's colours; the end of the day is gently darker (about 24%).

### Fixed
- Video cut to 60 s: removed the floating giant snowball, the two-ball jump, the camera jump and two ghosting crossfades; step captions retimed.
- Branch preview builds: `wrangler.jsonc` gets the empty `previews` block that `wrangler preview` needs.

### Removed
- Canvas-drawn characters and the crossfaded stage paintings, replaced by the video.
