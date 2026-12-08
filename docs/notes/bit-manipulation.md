# Bit manipulation

Working directly on the bits of a number (*bit manipulation*, or *bitwise operations*). Rust supports all of it natively, and in the firmware some uses are unavoidable.

## Operators

| Operator | Name | Example (`a = 0b1100`, `b = 0b1010`) | Typical use |
|---|---|---|---|
| `&` | AND | `a & b = 0b1000` | Test or isolate bits ("is this bit set?") |
| `\|` | OR | `a \| b = 0b1110` | Set bits |
| `^` | XOR | `a ^ b = 0b0110` | Flip specific bits |
| `!` | NOT | `!a` flips every bit | Build masks to clear bits |
| `<<` | left shift | `1 << 3 = 0b1000` | Multiply by 2ⁿ, position a bit |
| `>>` | right shift | `0b1100 >> 2 = 0b0011` | Divide by 2ⁿ, extract a field |

## Where it shows up in Seismic-Alert

### 1. Reading the accelerometer (unavoidable)

The sensor sends each axis as 2 separate bytes, which have to be combined into one number:

```rust
let lo: u8 = buf[0];
let hi: u8 = buf[1];

let x = ((hi as i16) << 8) | (lo as i16); // by hand: shift the high byte and OR in the low byte
let x = i16::from_le_bytes([lo, hi]);     // same thing, more readable (prefer this)
```

Many sensors return 12 bits "left-justified" inside 16 bits. In that case, `x >> 4` fixes the position (and, since `x` is `i16`, keeps the sign).

### 2. Fixed-point instead of float (the most valuable use)

The ESP32-C3 **has no floating-point unit**. Every `f32` operation is emulated in software and is many times slower than an integer operation. STA/LTA updates moving averages on every sample: that is exactly the *hot path* from the PR checklist.

```rust
// With float: slow on the ESP32-C3
sta = sta * 0.9375 + sample * 0.0625;

// With integers and a shift: same math, because 0.0625 = 1/16 = >> 4
sta += (sample - sta) >> 4;
```

This is called **fixed-point**: working with "scaled" integers, for example milli-g (`mg`) instead of `g` with decimals.

### 3. Compact flags in the message

Several yes/no states fit in a single byte:

```rust
const CLOCK_SYNCED: u8     = 1 << 0;
const WIFI_OK: u8          = 1 << 1;
const STA_LTA_TRIGGERED: u8 = 1 << 2;

let mut flags = 0u8;
flags |= CLOCK_SYNCED | STA_LTA_TRIGGERED; // set two bits
flags &= !WIFI_OK;                          // clear one bit
let triggered = flags & STA_LTA_TRIGGERED != 0; // test one bit
```

The `bitflags` crate makes this more readable.

### 4. Chip registers

Turning on the LED is literally changing 1 bit at a memory address. `esp-hal` does it for you (`led.set_high()`), but under the hood it is an `|=` on a register.

### 5. Quantized AI (Phase 3)

The model runs with `i8` weights. Inference becomes integer multiply-accumulates, with a shift at the end to rescale.

## Is it worth it?

**Worth it:**

- where there is no alternative: combining sensor bytes, flags, registers;
- in the firmware *hot path*, especially to replace `float` with fixed-point. On the ESP32-C3 this makes a real difference.

**Not worth it:**

- to "optimize" simple arithmetic. The compiler (LLVM) already does it: `x * 8` becomes `x << 3`, and `x / 4` on a `u32` becomes `x >> 2`. Writing it by hand only hurts readability;
- on the server. The PC is far too fast; the bottleneck will be the network and the database.

The "insane" speed shown in videos usually comes from **processing many bits at once**: a `u64` holds 64 flags, and a single `&` tests all of them together. It is powerful, but it is a specific case.

## Pitfalls

- **Shifting negative numbers.** On `i32`, `>>` keeps the sign but rounds down (toward −∞), not toward zero: `-1 >> 4 == -1`, while `-1 / 16 == 0`. In the STA/LTA filter this causes a small negative bias. Test with negative values, because ground motion swings both ways.
- **Overflow.** In debug builds Rust panics on overflow; in release builds the value wraps around. Use `saturating_add` / `wrapping_add` to make the intent explicit, or a wider type (`i64`) for accumulators.
- **Byte order (*endianness*).** Check the sensor datasheet for whether the low byte comes first (`from_le_bytes`) or the high byte (`from_be_bytes`). Getting it wrong produces numbers that look random.

## Rule of thumb

1. Write the clear code first.
2. **Measure** on the board how long each part takes (Embassy has `Instant::now()`).
3. Only then optimize, with bit tricks, the part that actually costs time.
