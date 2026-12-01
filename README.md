# TypoMotion Studio V1

Premium, local-first kinetic typography maker by Mohd Sohail Baig.

Plain HTML, CSS and hand-written JavaScript. No build step, packages, remote services, analytics, CDN scripts or external runtime dependencies. Deploy the root on GitHub Pages or any HTTPS static server.

## Fonts
Eleven OFL 1.1 families: Inter, Montserrat, Bebas Neue, Archivo Black, Playfair Display, Cinzel, Oswald, Space Grotesk, Syne, Noto Nastaliq Urdu, Amiri. WOFF2 font payloads are bundled directly inside local per-family CSS as data URLs (not external font requests). Original notices and full licenses are in FONT-LICENSES.txt. The specific text and weight of every project line are loaded before drawing/export.

## Video
Native WebCodecs H.264 at fixed 30 fps timestamps, with an original hand-written ISO BMFF MP4 writer in index.html. No third-party muxer. Silent video only. Browser H.264 availability varies; native MediaRecorder WebM fallback is explicit and records in real time. MP4 memory scales with export length. 720p and 1080p landscape and portrait supported.

## Editor
30 scenes, 20 lines per scene, 100 undo edits, local autosave, JSON import/export, 12 original templates, eight palettes, per-line fonts/weights/colors/timing/entrance/exit/easing, particles, glass panels and overlays. Long lines auto-fit to canvas width; no multi-line paragraph wrapping in V1. Fonts use browser shaping and per-line RTL detection. No audio, voiceover, captions import, PWA installation or server storage.

The page works offline while open after all fonts are loaded; offline cold reload is not guaranteed without a service worker (PWA is out of V1 scope).
