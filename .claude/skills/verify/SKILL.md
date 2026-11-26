---
name: verify
description: How to launch and drive Night Rider for runtime verification. One static HTML file with a Three.js scene and a live Web Audio synth; drive it in Chrome or Chromium via playwright-core, through the window.nr hatch.
---

# Verifying Night Rider

Static site, no build step. The game is `index.html`, a module script; it vendors Three.js next to itself (`three.module.min.js` + `three.core.min.js` — the min build imports the core file; both must be present). A healthy load is exactly three requests, all 200.

## Launch

Serve the repo root over http (a module script does not load from `file://`), then drive it with playwright-core. The audio needs `--autoplay-policy=no-user-gesture-required`.

In a cloud container (pre-installed Chromium, software rendering):

```bash
python3 -m http.server 8907 --bind 127.0.0.1 &          # serve repo root
npm i playwright-core                                    # in scratchpad, no browser download
```

```js
chromium.launch({
  executablePath: '/opt/pw-browsers/chromium',
  headless: true,
  args: ['--use-gl=angle', '--use-angle=swiftshader', '--enable-unsafe-swiftshader',
         '--autoplay-policy=no-user-gesture-required']
})
```

On a Windows laptop with Chrome installed (real GPU; there is no Python in Git Bash, so serve with a few lines of `node:http` or `npx http-server`):

```js
chromium.launch({
  channel: 'chrome', headless: true,
  args: ['--use-angle=d3d11', '--enable-gpu', '--ignore-gpu-blocklist', '--force_high_performance_gpu',
         '--autoplay-policy=no-user-gesture-required']
})
```

## Drive

- Collect `pageerror`, console errors and failed requests — the game logs nothing in normal operation, so any output is a finding.
- The hatch is `window.nr` (`S` state: `lane`, `px`, `I` intensity 0..1, `streak`, `passes`, `crashes`, `taps`, `layers`, `prog`; `cars` (scheduled traffic, each with `z`, `midi`, `arrT`, `dare`, `passed`, `crashed`); getters `T` song-time, `frames`, `fpsEMA`, `resScale`, `ctx`, `eng`, `nextStep`; `start()`, `steer(±1)`, `tapAt(cssX, cssY)`, `setProg(i)`, and the pure factories `makeEngine(ctx)` / `makeSequencer(eng, api)`). Wait for `window.nr && nr.frames > 3`; a `keyboard.press` (or `touchscreen.tap` on a `hasTouch` context) dismisses the title card and starts audio — assert `nr.S.started` and `nr.ctx.state === 'running'`.
- Cars only ever occupy lane 1 (`LANE_X[0]`, the right lane of a divided highway: our two lanes, a median, then two oncoming lanes whose outer lane `ONC_X` carries headlight-only traffic in `nr.oncoming`, each pass a doppler whoosh, never a collision); wait for `nr.cars.some(c => c.z > -16 && !c.passed)`, press `ArrowLeft`, and expect `passes` to increment with a `dare` recorded on that car; press `ArrowRight` and wait for `crashes` to increment (`streak` resets, `I` drops to ≤ 0.15, `S.glitch` spikes).
- Swipes are pointer events with `pointerType:'touch'` and |dx| > 28 on `#c`; a short pointerup without movement is a tap note (`taps++`). Toggle layers with `button[data-layer=…]`, cycle progressions with `#prog` (pending cars re-pitch). `?seed=N` pins the traffic, oncoming, palm placement and arp patterns.
- Pause with `p`/Space/Escape or `#pause` (`nr.setPaused(bool)`): `nr.S.paused` flips, `nr.ctx.state` becomes `suspended`, `nr.T` stops advancing, and a canvas click/tap resumes without playing a note.
- The audio can be measured without ears: build an `OfflineAudioContext`, `nr.makeEngine(off)` + `nr.makeSequencer(eng, {chordAt: nr.chordAt, intensity: () => I, layers, rng: Math.random, drumMutedUntil: () => 0, tOff: () => 0})`, call `scheduleStep(s, s * STEP)` for a few bars, `startRendering()`, and check peak < 1, RMS around −14 dBFS, and that the first-difference/RMS ratio rises with `I` (the master lowpass opening). Each voice (`kick`, `snare`, `bass`, `leadNote`, `tapNote`, `crash`, `whoosh`) can be rendered alone the same way.

## Gotchas

- Software-rendered headless (SwiftShader) runs ~10× below a real desktop; don't judge performance by absolute fps there. `resScale` sinks to 0.5 within a few seconds; that is the adaptive budget working, not a bug. With a real GPU, `resScale` stays at 1.
- Traffic positions come off the audio clock, so a slow renderer never desyncs the cars from the beat.
- `nightrider.best` and `nightrider.vol` in localStorage carry between runs in a persistent profile; a fresh context starts with neither.
- The title card's font is Impact where it exists (Windows, macOS) and falls back elsewhere, so the title looks different in a Linux container than on a desktop. Check title-card changes on both.
