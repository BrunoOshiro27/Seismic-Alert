# firmware

Rust firmware for the ESP32-C3 sensor node (`riscv32imc-unknown-none-elf`, `no_std`, Embassy).

Reads the accelerometer, runs the STA/LTA detector and the on-chip model, and sends events to the server over Wi-Fi.

This crate is **not** a member of the root Cargo workspace: it builds for a different target and has its own toolchain config. It will be generated with `esp-generate --chip esp32c3` (see #11).

```bash
cd firmware
cargo run --release   # builds and flashes with espflash
```
