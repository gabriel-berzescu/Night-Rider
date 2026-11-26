# Night Rider

A two-lane freeway at night that plays synthwave.

You drive at a fixed speed under a striped sun, and the road is the metronome: one lane dash passes per beat, one
reflector post every two. Every car in the slow lane reaches you exactly on a sixteenth note and carries a note of the
bar's chord; its colour shows which note. Pass it and the note plays, and the later you swerve, the brighter and louder it
sounds. Hit it and the mix collapses for a bar. Tap the road to play a lead over the top.

**Play: https://gabriel-berzescu.github.io/Night-Rider/** (with the sound on; it works on a phone too)

![The freeway at dusk: the striped sun, palms, a billboard, two cars ahead in the slow lane](docs/drive.jpg)

![Just past a car: its note rings, and headlights come the other way across the median](docs/pass.jpg)

## Controls

| | Keyboard and mouse | Touch |
|---|---|---|
| Change lanes | Left / Right arrows, or A / D | swipe left or right |
| Play a lead note | click the road, or keys 1 to 8 | tap the road |
| Pause | Space, P or Escape, or the button at the top right | the button at the top right; tap to resume |
| Mute | M | |

The dashboard is a mixer. DRUMS, BASS, ARP and PAD switch the layers on and off, the button under the voice box cycles
the four chord progressions (ANTHEM, DRIVE, NOIR, RISE), and VOL is the master volume.

**Streak** counts the cars passed since the last crash. **Best** and the volume are remembered by the browser.

Adding `?seed=7` (any number) to the address pins the traffic, the oncoming headlights, the palms and the arpeggio
patterns, so the same drive can be had twice.

## How it is made

One file, `index.html`, with no build step. Three.js is vendored next to it (`three.module.min.js` imports
`three.core.min.js`, so both are needed).

- **One clock.** Everything runs on the audio clock, so a slow renderer never puts the cars out of time with the beat.
  The song is 112 BPM in A minor, in 32-bar cycles of build and drop, and the traffic follows it: a surge of cars lands
  on each drop, the lane thins in the middle of a cycle and clears under the build. Each cycle also draws its own
  temperature, so whole cycles run calm or hot.
- **Sound.** Web Audio only, synthesised live, no samples: kick, gated snare, hats, octave bass, arpeggio, pad, a pluck
  for the cars and a supersaw for your taps, with a ping-pong delay, reverb, sidechain ducking and a master lowpass that
  opens as you drive well.
- **Picture.** A Three.js scene drawn into a render target, then a two-level bloom and a composite pass (chromatic
  aberration, scanlines, a glitch on impact). The resolution steps down by itself if the frame rate falls.

## Running it locally

The page is a module script, so it needs a web server; opening the file directly will not work. Any static server will
do, from this folder:

```
npx http-server -p 8907
```

then http://127.0.0.1:8907/. Pushing to `main` publishes to GitHub Pages (`.github/workflows/pages.yml`).

Notes for checking the game by script, with no eyes or ears on it, are in `.claude/skills/verify/SKILL.md`.

## Where it came from

Night Rider was built in September and October 2026 as one of the [toys](https://github.com/gabriel-berzescu/toys), and
moved here with its history in November 2026. The brief was Gabriel's; Claude built it.
