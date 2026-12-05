# Usage Limit Tracker

A local usage display built with an ESP32-C3 SuperMini, 16x2 LCD, KY-040
rotary encoder, Rust/Axum server, and Firefox extension.

<img width="1448" height="1086" alt="display" src="https://github.com/user-attachments/assets/409e79c1-3e8a-43be-9836-fd23d87d1d6c" />

It displays:

- Current New Zealand date and time
- PC Performance - CPU and RAM
- Codex five-hour usage window
- Codex weekly usage window
- An observed ChatGPT image-generation restriction and its reset countdown


## Project layout

```text
usage-limit-tracker/
├── platformio.ini
├── firmware/          # ESP32 source, headers, and environment loader
├── webserver/         # Rust read/write APIs and persisted state
└── firefox-extension/ # Local Firefox response observer
```


## Firmware controls

- Rotate clockwise: next screen
- Rotate anticlockwise: previous screen
- Short press: refresh both server endpoints
- Long press: return to date/time
- 30 seconds without input: return to date/time


## Build and test

From the repository root:

```bash
# Firmware
platformio run

# Rust formatting, tests, and linting
cd webserver
cargo fmt --check
cargo test
cargo clippy --all-targets -- -D warnings

```

Upload the firmware with PlatformIO after the server address and Wi-Fi settings
are correct.
