# Seismic-Alert

Low-cost earthquake early-warning network: ESP32-C3 sensors with on-chip AI that tell earthquakes apart from household noise, compared against JMA.

## Layout

| Folder | What lives there |
|---|---|
| `firmware/` | Rust firmware for the ESP32-C3 (`no_std`, Embassy). Built separately, not part of the root workspace. |
| `server/` | Rust backend: receives events, stores them, sends alerts. |
| `ai/` | Python model training, quantization and export. |
| `analysis/` | Python seismic data analysis (ObsPy, FDSN, JMA comparison). |
| `web/` | Live dashboard. |
| `cad/` | 3D-printed case. |
| `pcb/` | KiCad board. |
| `docs/` | Project doc and journal. |

The root `Cargo.toml` is a workspace for the host-side Rust crates.

## License

MIT, see [LICENSE](LICENSE).
