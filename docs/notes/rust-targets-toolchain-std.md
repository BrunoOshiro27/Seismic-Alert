# Rust: target, toolchain, `std` / `no_std` and espflash

Study notes on how the ESP32-C3 firmware is compiled and why it is kept apart from the rest of the Rust code.

## Target

The **target** is *which machine* the compiler generates code for. Each processor understands different instructions, so the same Rust code becomes different binaries depending on the target.

The name follows the pattern `architecture-vendor-os-format`:

| Target | Meaning |
|---|---|
| `x86_64-unknown-linux-gnu` | The PC: 64-bit x86 processor running Linux |
| `riscv32imc-unknown-none-elf` | The ESP32-C3: 32-bit RISC-V processor, **no operating system** |

Breaking down `riscv32imc-unknown-none-elf`:

- `riscv32imc`: 32-bit RISC-V processor with the extensions
  - `i`: integer instructions
  - `m`: multiplication and division
  - `c`: compressed instructions (16-bit, smaller code)
  - **no `f`**: the chip has no floating-point unit (FPU). That is why the PR template says *"No floating point in the hot path"* (see [bit-manipulation.md](bit-manipulation.md)).
- `unknown`: vendor (irrelevant here)
- `none`: **no operating system**
- `elf`: format of the output file (the same executable format Linux uses)

### Cross-compilation

Compiling with `--target riscv32imc-unknown-none-elf` produces a binary that **only runs on the chip**, not on the PC. This is called **cross-compilation**: compile on one computer to run on another.

```
      PC (x86_64)                                  ESP32-C3 (RISC-V)
┌──────────────────────────────┐                  ┌─────────────────┐
│ cargo build                  │                  │                 │
│ --target riscv32imc-...      │ ─── espflash ──► │ runs the program│
│ produces firmware.elf        │      (USB)       │                 │
│ (RISC-V instructions)        │                  │                 │
└──────────────────────────────┘                  └─────────────────┘
   the PC CANNOT run this file
```



**Key point:**

## espflash and esp-generate

- **`espflash`**: writes the compiled program to the ESP32's **flash memory** over USB and opens the serial monitor, where `esp-println` output shows up.
- **`esp-generate`**: creates the skeleton of a firmware project, already configured (target, Embassy, `espflash` as the *runner*). After that, `cargo run` inside `firmware/` builds, flashes the board and shows the output.

Installation (issue #8):

```bash
rustup target add riscv32imc-unknown-none-elf
cargo install esp-generate --locked
cargo install espflash --locked
```
