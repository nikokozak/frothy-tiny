# Frothy — the 16-bit experiment

This is a frozen snapshot of [Frothy](https://github.com/nikokozak/FrothyRewrite)
from when the language still ran on 16-bit microcontrollers — where it learned
to fit a live-coding runtime, on-device compiler, and NVS persistence into a
couple of kilobytes of RAM on an ATmega328.

It is a **research artifact, not a maintained project.** Mainline Frothy is now
32-bit only: new language features stopped fitting the 16-bit image, and the
full-compatibility promise the tier implied could not be kept. Rather than let
it hold back the language, the 16-bit tier was lifted out and preserved here.

What lives here that mainline dropped:

- The 16-bit tagged-word value model (`FR_WORD_SIZE == 16`): ±16,383 integers,
  packed slot / code / native / object / handle bands in a `uint16_t`.
- The `tiny_328` profile family, including the **tethered-compiler** variants
  where the compiler runs on the host and only bytecode ships to the device.
- The `arduino_uno` board and the `avr-libc` target.

It builds and passes its own tests at this snapshot. It does not track mainline
and takes no changes. If you want to use Frothy, use
[the mainline repo](https://github.com/nikokozak/FrothyRewrite).

Snapshot: mainline tag `pre-32bit-only`.
