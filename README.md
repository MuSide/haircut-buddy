# haircut-buddy ✂️

A browser toy for cutting your own hair with scissors: the webcam marks where to cut, counts your snips, and a voice coach (with selectable personalities) talks you through it. Made for fun and for filming a short "self-haircut challenge" video.

> 一个给自己剪头发的网页小玩具：摄像头标出要剪的位置，看你的手指数剪了几刀，语音（可选不同风格）全程陪聊。

**Disclaimer:** it's a toy, not a barber. Go slowly near your ears.

## How it works

1. **Mark** — a yellow circle shows where to cut (temples, above the ears, top front).
2. **Start** — put the scissors there and say **「好了 / OK」** (or press Enter).
3. **Count** — it watches your fingers: **scissors open → close = one snip**, and calls out each number. It picks whichever finger pair (thumb vs. index / middle / ring) is moving most, so any grip works. Moving your whole hand doesn't count.
4. **Feedback** — after the target count it asks a short question; answer by voice:

   | Say | Result |
   |---|---|
   | 可以啦 / 还行 / OK | next area |
   | 再短一点 | another pass, fewer snips |
   | 稍微修一下 | 2 light snips |
   | 不太齐 | 3 snips to even it out |
   | 多剪几下 / 太长了 | more snips |
   | 回上一步 · 等一下 · 继续 · 不剪了 | back · pause · resume · stop |

5. **Back of the head** — no circle. Turn around; when your face disappears it starts counting by itself. Afterwards it takes a photo, you turn back and look at it, then decide.

Each area has its own snip count (temples 6, above ears 4, top 8, back 10). Edit `STEPS` in `index.html` to change them.

## Fun bits

- **Voice styles:** 标准, Tony老师, 东北老铁, 温柔, 导航播报, 体育解说, 武侠, 毒舌评委. Lines are randomized so it doesn't repeat itself. It comments at halfway, the last snip, combos, and when you hesitate.
- **On screen:** pop-up captions, flying hair bits, a COMBO counter, a 3-2-1 title card, a camera flash for the back photo, confetti, a crown, and a final "理发报告" card with a rating and a random title.
- **🎬 Clean view** (press **R**): hides the settings and shows big subtitles plus a timer, for screen recording. Use macOS screen recording (Cmd+Shift+5) and turn on system audio to capture the voice.

## Run it

The camera only works over `localhost` or `https`, so you can't just double-click the file.

```bash
cd haircut-buddy
python3 -m http.server 8765
```

Then open <http://localhost:8765/> in **Chrome**. It also works as-is on GitHub Pages.

- **Voice recognition:** uses Chrome's Web Speech API, which needs access to Google's servers. If it's unavailable, use the on-screen buttons, Enter (start / done / next) and Space (cut again).
- **Echo:** headphones stop the recognizer from hearing the app's own voice.

## Project page

The lightweight μSide project page lives in `docs/`. It contains the demo video, a short usage guide, and a link back to this repository. GitHub Pages can publish it from the `main` branch's `/docs` folder at:

<https://muside.github.io/haircut-buddy/>

## Tuning

At the top of `index.html`, in `CFG`:

| Setting | Meaning |
|---|---|
| `snipAmp` (0.12) | How much the scissors must open and close to count. Raise it if it over-counts, lower it if it misses snips. |
| `comboMs` (450) | How fast 3 snips in a row must be to trigger a combo. |
| `bladeSize` | Size of the yellow circle. |

## Tech

Plain HTML + JS, no build step.

- [MediaPipe Tasks Vision](https://developers.google.com/mediapipe) 0.10.14 for face and hand landmarks. The library, WASM and models are bundled in `vendor/` so it works without a CDN.
- Web Speech API for text-to-speech and speech recognition.
- WebAudio for the synthesized sound effects.
- Snip counting: per-frame finger apertures normalized by palm length; it auto-selects the most active finger pair and uses hysteresis on the open→close transition.

## Third-party licenses

The files in `vendor/` are from `@mediapipe/tasks-vision` and Google's MediaPipe models, licensed under Apache 2.0.
