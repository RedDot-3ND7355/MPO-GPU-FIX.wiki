# MPO

**MPO** stands for **Multi-Plane Overlay**.

It is a Windows feature (introduced in Windows 8.1 and improved in Windows 10/11) that allows the Desktop Window Manager (DWM) to composite multiple independent layers (planes) on the GPU. This can improve efficiency for overlays, video playback, and windowed apps, but it is also a very common source of instability on modern GPUs.

### What it does (when enabled by Windows)

- Allows hardware-accelerated composition of multiple display planes
- Can reduce CPU/GPU load in some scenarios (video, overlays, etc.)

### Problems it commonly causes

- Stuttering when alt-tabbing or multitasking
- Fullscreen game / video crashes
- Random black screens or flickering
- Driver timeouts / TDR events
- Issues with hardware-accelerated browsers, Discord, OBS, etc.

### Supported / Affected GPUs

**AMD**
- RX 5000 Series
- RX 6000 Series
- RX 7000 Series
- RX 9000 Series

**NVIDIA**
- GTX 1600 Series
- RTX 20 Series
- RTX 30 Series
- RTX 40 Series
- RTX 50 Series

### When to use the MPO Fix

Enable the MPO Fix in the tool if you experience any of the symptoms listed above.

### How to use

1. Open **MPO-GPU-FIX**
2. Toggle **MPO Fix** ON
3. Reboot
4. Test your games / applications

### Note

Disabling MPO is one of the most effective and widely used fixes for modern GPU stuttering and instability issues. It is fully reversible.

Microsoft documentation: [Multiplane Overlay Support](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/multiplane-overlay-support)