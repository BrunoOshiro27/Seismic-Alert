<!--
Title: short, imperative, in English. Example: "Add MPU6050 FIFO driver".
Target branch: `stg` (only release PRs target `main`).
Delete any section that does not apply, but never the checklists.
-->

## Summary

<!-- What this PR does and why, in two or three sentences. -->

Closes #

## Type of change

- [ ] Feature
- [ ] Bug fix
- [ ] Refactor (no behaviour change)
- [ ] Tests only
- [ ] Infrastructure / CI
- [ ] Documentation
- [ ] Research / experiment

## Area

- [ ] Firmware
- [ ] Server
- [ ] AI
- [ ] Analysis
- [ ] Web
- [ ] Hardware

## Changes

-

## How to test

<!-- Exact steps, including board, sensor and commands (cargo, espflash, python). -->

1.

## Results

<!-- Plots, serial logs, measurements (samples lost, noise in mg, inference time). -->

## Checklist

### General

- [ ] Branch is `feature/<task-name>` and targets `stg`.
- [ ] `cargo fmt`, `cargo clippy` and `cargo test` pass locally and in GitHub Actions.
- [ ] No Wi-Fi passwords, tokens or `.env` files in the diff.
- [ ] Entry added to `docs/journal.md`.
- [ ] README updated if setup or usage changed.

### Firmware

- [ ] Tested on the real board, not only in `cargo test`.
- [ ] No floating point in the hot path (ESP32-C3 has no FPU).
- [ ] No samples lost (sequence numbers checked).

### Server

- [ ] Times stored in UTC and shown in Asia/Tokyo.
- [ ] Checked on stg after the automatic deploy.

### AI

- [ ] Rust output matches the quantized PyTorch output on the same inputs.
- [ ] Metrics measured on data the model never saw.

## Notes for the reviewer
