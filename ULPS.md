# ULPS

**ULPS** stands for **Ultra-Low Power State**.

It is an AMD power-saving feature that puts the GPU into a very low power state when it is idle or under very light load. While useful for power efficiency (especially on laptops), it is known to cause frame time instability and stuttering on many desktop systems.

### What it does

- Puts the GPU into deep power-saving states
- Can reduce power consumption and heat when idle

### Problems it can cause

- Unstable frame times
- Micro-stuttering in games
- FPS drops / inconsistency, especially on high refresh rate monitors
- More noticeable on desktop systems than laptops

### Supported GPUs

- AMD RX 5000 / 6000 / 7000 series (most commonly reported)
- **Do not disable on RX 9000 series** (known to cause issues)

### When to use

Only toggle ULPS **OFF** if you are experiencing frame time issues or stuttering on an AMD GPU **and** you are not using an RX 9000 series card.

### How to use

1. Open **MPO-GPU-FIX**
2. Toggle **ULPS** OFF (AMD systems only)
3. Reboot
4. Test your games

### Warning

- **Never disable ULPS on AMD RX 9000 series GPUs** — this can cause crashes or instability.
- Results vary by system. Some users see clear improvement, others see little to no difference.