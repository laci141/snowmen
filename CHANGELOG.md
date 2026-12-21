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

### Changed
- Step caption: box 30% smaller, text 20% smaller.
- More snow: +50% at the lightest flurry, +30% at the storm.
- Stream sound at most 10% of its former loudness.

### Fixed
- Branch preview builds: `wrangler.jsonc` gets the empty `previews` block that `wrangler preview` needs.

### Removed
- Canvas-drawn characters and the crossfaded stage paintings, replaced by the video.
