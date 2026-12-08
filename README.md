# Tempo — focus timer with ambient sound

A focus timer that plays its own soundscape. Rain, wind and café noise are synthesised live with the Web Audio API — there are no audio files to download and nothing is streamed.

Live demo: https://tempo-focus-1z2.pages.dev

## What it does

- Sessions of 25, 50 or 90 minutes, plus a 5-minute break mode.
- Start, pause, resume and reset, with a progress ring and a live clock in the tab title.
- Three ambient layers (rain, wind, café) with independent volume sliders and on/off toggles, mixed through one master gain.
- A soft three-note chime when a session ends.
- Today's sessions and minutes, a short log of the last entries, and the task you were working on — all kept in `localStorage`.
- Keyboard: `space` starts or pauses, `r` resets.

## How the sound works

Each layer is a looping noise buffer (white for rain, brown for wind, pink for café) shaped by a `BiquadFilter` and a slow LFO on the filter frequency, so it drifts instead of sounding like a flat hiss. Audio only starts after you press a control, which is what browsers require.

## Run it locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Structure

```
index.html   markup, styles and the timer plus audio engine
```

Single file, no dependencies, no build step.

Built by [BOYKA](https://boyka-dev.pages.dev).
