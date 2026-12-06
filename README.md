# Living ASCII Portrait Studio — Ultra v2.0

A zero-dependency, single-file interactive ASCII & kinetic typography studio built with pure HTML5 Canvas, CSS3, and Vanilla JavaScript.

## Core Capabilities

| Module | Features |
| :--- | :--- |
| **Multi-Source Engine** | Drag-and-drop Images (`JPG`, `PNG`, `WEBP`), Looping Videos (`MP4`, `WEBM`), Live Mirrored Webcam with Frame Freeze, Live Screen Capture (`getDisplayMedia`), and 3D-Lit Custom Typography |
| **Optical & Edge Pipeline** | Weighted Perceptual Luminance, 3×3 Sobel Directional Contours (`/`, `\`, `|`, `-`), Floyd–Steinberg Error-Diffusion Dithering, Radial Background Isolation, Brightness/Gamma/Invert |
| **12 Character Ramps** | Classic Dense, High-Detail Micro, Matrix/Cyber, Minimal Dots, Block Shading, Braille Fine, Geometric Rings, Circuit/Box, Crosshatch, Katakana Cyber, Binary Code, Stars & Sparkle |
| **Color & Post-FX** | True-Color RGB Mode, 9 Dual-Tone Presets, Custom MID/HIGH/BG Color Pickers, GPU Phosphor Bloom, CRT Scanlines, Matrix Background Rain, Chromatic RGB Split |
| **Physics & Audio** | Damped Hookean Spring Physics (`Repel`, `Vortex`, `Attract`, `Glitch`), `Shift+Click` Persistent Gravity Pins, Click Shockwaves, and Live Web Audio Microphone Beat Pulse |
| **Export & Persistence** | `2×` Hi-Res PNG, Standalone `portrait-data.js` ES Module, Copyable HTML `<pre>` Embed, 60 FPS `.webm` Video Loop Recorder, and JSON Preset Save/Load |

## Keyboard Shortcuts

- `Space` — Replay top-down staggered reveal wave
- `Shift + Click` — Drop a persistent magnetic/vortex force node
- `S` — Toggle 3×3 Sobel Edge Contours
- `D` — Toggle Floyd–Steinberg Dithering
- `I` — Toggle Luminance Invert
- `H` — Hide / Show HUD for full-screen capture
- `P` — Export `2×` High-Resolution PNG

## Quick Start

Open `index.html` directly in any modern browser—no build step, server, or external dependencies required.
