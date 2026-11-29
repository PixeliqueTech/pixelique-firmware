# Pixelique firmware

Firmware images for Pixelique lamps — binaries and a manifest only, no sources.

- **Install / update:** with the Pixelique app (it reads `manifest.json`, downloads the image, checks its sha256 and
  pushes it to the lamp over your WiFi), or flash a first image over USB from the browser: **https://pixeliquetech.github.io/pixelique-firmware/** (ESP32, Chrome / Edge).
- **`manifest.json`** (schema 1): `firmwares[]`, one entry per `product` × `target`, newest only —
  `product`, `target`, `version` (semver), `url` (release asset), `size`, `sha256`, `released`, `notes`;
  `encrypted: true` is reserved for encrypted images.
- Releases are tagged `<product>-v<version>`, e.g. `universal-v0.1.0`.
