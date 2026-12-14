# VOXORA — Your AI Music Producer

VOXORA is a browser-based creative audio workspace for importing stems, auditioning vocal processing and exploring mix directions.

## First build

This is the first functional foundation — not yet the full AI producer.

- Import multiple audio files (WAV and browser-supported audio formats).
- Build a multitrack session in the browser.
- Play and audition tracks together.
- Apply live EQ, compression, reverb, delay, saturation and a simple doubler to the selected vocal.
- Choose starting-point mix directions.
- Export a stereo WAV mix.

Audio is decoded and processed locally in the browser. Files are not uploaded to a server.

## Run locally

Open `index.html` in a modern browser, or serve this folder with any static web server. No build step is required.

## Current limitations

- No AI stem analysis, automatic mix decisions or generative backing vocals yet.
- The Auto Tune control is a planned feature; this build does not perform pitch correction.
- Mix direction presets are manual starting points, not AI-generated masters.
- The WAV export currently renders the session with its EQ and compression settings. Some live audition effects are not yet included in the export path.
- Large sessions depend on available browser memory and CPU.

## Roadmap

1. Improve the audio engine and make live processing and export use the same signal chain.
2. Add per-track channel controls, metering, solo/mute and a proper session timeline.
3. Add AI-assisted stem analysis and mix recommendations.
4. Build the Vocal Lab: pitch correction, vocal doubles, harmonies, ad-libs and optional generated backing voices.
5. Add mastering chains and exportable alternate mix versions.

## Product direction

VOXORA should grow into an actual AI music producer and creative director — with the artist in control of the sound. The interface is only the beginning; audio functionality and transparent feature status come first.
