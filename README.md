# Chalkie firmware

Firmware builds for Chalkie, published by CI from the source repository. The Chalkie
companion app reads the newest release here and installs `firmware-<target>.bin` over
Bluetooth.

Each release has:

- `firmware-d32pro.bin`: LOLIN D32 Pro + Waveshare 1.69" LCD
- `firmware-amoled.bin`: Waveshare ESP32-S3-Touch-AMOLED-1.91
- `SHA256SUMS` and `manifest.json` (version, source commit, size and sha256 per target)

Don't commit here by hand; releases are created by the source repo's workflow.
