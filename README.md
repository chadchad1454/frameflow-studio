# FrameFlow Studio

A web-based AI Video Generator Studio you can open from any device.

## Features

- **Storyboard & Generate:** Text/image-to-video prompt form, video model selector (`Veo 3.1`, `Runway Gen-4.5`, `LTX-2.5`, `Kling 4.0`, `Luma Ray3.2`), camera & style presets, **Auto-Split Idea**, and reorderable scene cards.
- **Timeline & Preview:** Animated canvas preview monitor with `16:9`, `9:16`, and `1:1` aspect ratio presets, play/pause, scrubber, sequence track, and duration controls.
- **Audio & Captions:** Per-scene voiceover script editor (updates live captions), narrator voice selector, background music mixer, SFX toggle, and auto-ducking.
- **Library & Providers:** Local browser project saving (`localStorage`), multi-project switcher, provider toggles, and JSON blueprint export.

> **Note:** In this initial web release, video rendering and export are simulated client-side until live video generation API keys and backend rendering are connected.

## Run Locally

```bash
npm start
```

Open `http://localhost:8080`.
