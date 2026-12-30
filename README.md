# Songtronome

A metronome built for practising tunes, by Paul McEvoy ([paulmcevoyguitars.com](https://paulmcevoyguitars.com/software.html)).

**Open it in your browser:** https://app.paulmcevoyguitars.com/web/Songtronome.html

- **Simple:** tempo, meter, subdivisions, accents, selected beats, tempo ramps.
- **Songtronome:** a whole song bar by bar, with changing meters and tempos.
- **Rubato, Groove, World** (Carnatic, Hindustani, Brazil, flamenco, Cuba, Balkan, Middle East), **Drone, Tuner, Machine.**
- **Trainer:** climbs from a start tempo to a target tempo over time or by repetitions.

Everything runs on your device. Nothing is collected or sent anywhere.

## How it's made

The whole app is one HTML file, [`web/Songtronome.html`](web/Songtronome.html), with its sounds built in. Open it in a
browser and it works, offline too. The same file is wrapped with [Tauri 2](https://tauri.app) (`tauri/`) for Android and
desktop; on Android it keeps playing in the background with a native audio player (`tauri/android/MainActivity.kt`).

- `samples/`: the recorded sounds and where they come from (`SOURCES.md`; CC0, except the tabla and tanpura, which are MIT).
  `samples/calibrate.py` embeds them in the HTML as MP3.
- `tools/tests/`: Playwright checks (`pip install playwright`, `python -m playwright install chromium`, then e.g.
  `python tools/tests/sweep.py`).
- `tauri/`: `npm ci`, then `npx tauri build` (desktop) or `npx tauri android init` and copy `tauri/android/MainActivity.kt`
  over the generated one. Signing keys are not included; use your own.
- `i18n/`: translations, shelved for now (the app is English-only).

## Support

Songtronome is free. If it helps your practice, you can [leave a tip](https://paypal.me/paulmcevoyguitars).

## Licence

GNU General Public License v3.0 (see [LICENSE](LICENSE)). You may use, change and share it, as long as
versions you share stay under the same licence with their source.

The recorded sounds keep their own licences: see [NOTICES.md](NOTICES.md) and `samples/SOURCES.md`.
