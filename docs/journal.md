# Journal

Work log. Every work session ends with a commit and an entry here. Newest entry first.

Format:

```markdown
## YYYY-MM-DD: title

**Did:**
**Learned:**
**Next:**
```

---

## 2026-12-08: Repository setup

**Did:**

- Created the issues for Phase 0, the labels, the milestones and the PR template (#4).
- Created the `dev` and `stg` branches and protected `dev`, `stg` and `main` so they only change through PRs (#3).
- Set up the Cargo workspace and the folder layout (`firmware/`, `server/`, `ai/`, `analysis/`, `web/`, `cad/`, `pcb/`, `docs/`), each with a README, plus a `.gitignore` for Rust, Python and KiCad (#2, PR #17).
- Renamed the `quake-alert` crate to `server`.
- Added the CI workflow: `cargo fmt`, `cargo clippy` and `cargo test` on every PR (#10, PR #18).
- Wrote study notes in `docs/notes/`.

**Learned:**

- The ESP32-C3 target is `riscv32imc-unknown-none-elf`: no operating system and no FPU, so floats are slow in the hot path.
- `firmware/` stays out of the Cargo workspace (`exclude`), because it builds for a different target with its own toolchain config.
- `clippy -- -D warnings` turns warnings into errors. Without it CI stays green and nobody reads the warnings.

**Next:**

- Make **Rust (fmt, clippy, test)** a required check in the `push-restrictions` ruleset.
- Buy the ESP32-C3 DevKit and breadboard kit (#7) and install the toolchain (#8), so the LED blink (#11) can start.
