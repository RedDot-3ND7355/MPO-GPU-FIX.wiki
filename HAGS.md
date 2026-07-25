# HAGS

**HAGS** stands for **Hardware-Accelerated GPU Scheduling**.

Introduced in Windows 10 version 2004, this feature moves some GPU scheduling work from the CPU to the GPU itself. In theory this reduces latency and CPU overhead. In practice it can cause problems with overlays, game capture, and overall stability on many systems.

### What it does

- Lets the GPU manage its own scheduling instead of relying on the CPU
- Can slightly reduce input lag and improve multitasking in some cases
- Required for certain features (e.g. NVIDIA DLSS Frame Generation)

### Problems it can cause

- Performance drops or stuttering when overlays are active (Discord, NVIDIA/AMD overlay, etc.)
- Issues with game capture / OBS / streaming
- Higher VRAM usage on some cards
- Random instability or driver-related problems

### When to use the HAGS Fix

Enable the HAGS Fix (disable HAGS) if you notice:
- Performance drops while using overlays
- Problems while recording or streaming
- General stuttering that improves after disabling HAGS

### How to use

1. Open **MPO-GPU-FIX**
2. Toggle **HAGS Fix** ON
3. Reboot
4. Test with overlays and capture software running

### Warning

- Disabling HAGS will prevent NVIDIA DLSS Frame Generation from working.
- Results are system-dependent. Some users benefit greatly, others see little change.