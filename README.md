# snowmen

Let's build a snowman!

Open `index.html` in a browser. No build step, no external libraries.

Three children build a snowman on the bank of a winter stream. The story is told
by nine watercolor paintings in `img/` (`stage-0.jpg` … `stage-8.jpg`, made with
Gemini): empty bank, the kids arrive, rolling, the big ball in place, lifting, the head, the face,
decorating, done. The code crossfades them with a slow camera drift and adds
everything that moves: the light of the hour (dawn, warm sunrise, white noon,
golden sunset with sun rays, blue dusk), falling snow, sparkles on the brook and
the sound. To change a step, replace its painting with one of the same framing.

## Controls

- **Time** — scrub to any moment of the build; play / pause.
- **Speed** — 0.25×–4× (one full day is 120 s at 1×).
- **Snowfall** — light flurry to snowstorm.
- **Wind direction** — auto (wanders left and right) or manual; gusts and swirls on top.
- **Sound** — master volume plus birds, bells and stream, each with its own level.
- **Language** — HU / EN / RO / DE.

URL parameters for testing: `?t=0.5` (start time 0–1), `?pause`, `?snow=0.8`, `?lang=en`.
