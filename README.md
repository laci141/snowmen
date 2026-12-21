# snowmen

Let's build a snowman!

Open `index.html` in a browser. No build step, no external libraries.

Three children build a snowman on the bank of a winter stream. Their movement
comes from `video/snowman.mp4` (80 s, no sound), made from Gemini watercolor
keyframes. The code draws it full screen and adds what changes with the hour:
the light (dawn, warm sunrise, white noon, golden sunset with sun rays, blue
dusk), falling snow, sparkles on the brook and the sound. The time slider seeks
the film, the speed slider sets its playback rate, and it loops.

The video needs a server that answers HTTP range requests (Cloudflare does);
without them the browser cannot seek.

## Controls

- **Time** — scrub to any moment of the build; play / pause.
- **Speed** — 0.25×–4× (one full day is 80 s at 1×).
- **Snowfall** — light flurry to snowstorm.
- **Wind direction** — auto (wanders left and right) or manual; gusts and swirls on top.
- **Sound** — master volume plus birds, bells and stream, each with its own level.
- **Language** — HU / EN / RO / DE.

URL parameters for testing: `?t=0.5` (start time 0–1), `?pause`, `?snow=0.8`, `?lang=en`.

## Deployment

Plain static files, no build step, deployed like wintercabin: a Cloudflare
Worker (Workers & Pages → Import a repository → `snowmen`) rebuilds on every
push to `main`. `wrangler.jsonc` names the Worker and serves the repo root,
`.assetsignore` keeps the docs and git plumbing out, `_headers` sets caching.
