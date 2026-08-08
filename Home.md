# Home

Welcome to the **MPO-GPU-FIX** wiki.

This tool helps fix common GPU-related stuttering, crashes, black screens, and frame time issues on Windows by toggling several registry settings.

### Core Fixes

* [MPO](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/MPO) — Multi-Plane Overlay (most common fix)
* [OverlayMinFPS](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/OverlayMinFPS) — Removes overlay FPS cap
* [Disable Overlays](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/Disable-Overlays) — Last resort full overlay disable

### Optional Fixes

* [ULPS](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/ULPS) — Ultra-Low Power State (AMD only)
* [HAGS](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/HAGS) — Hardware-Accelerated GPU Scheduling
* [TDR](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/TDR) — Timeout Detection and Recovery delay
* [TDRLevel](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/TDRLevel) — How Windows reacts to GPU timeouts
* [Shader Cache (AMD)](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/SHADER-CACHE-(AMD)) — Shader caching behavior

### Windows Gaming Tweaks

* [Force Direct Flip](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/Force-Direct-Flip) — Encourages more efficient Direct Flip / Independent Flip presentation paths

### Advanced

* [HDAUDBUS.SYS MSI Support](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/HDAUDBUS.SYS-MSI-Support) — MSI mode for AMD audio driver
* [DX Navi Switches (AMD)](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/DX---Navi-Switches-(AMD)) — DirectX file switching

### Still having issues?

See: [Still getting issues?](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/Still-getting-issues%3F)

### Recommended order for new users

1. Start with **MPO Fix** only → Reboot → Test
2. If needed, enable **OverlayMinFPS**
3. Then try **ULPS** (AMD) or **HAGS**
4. Use **TDR** / **TDRLevel** for timeout errors
5. Use **Shader Cache → ON** for choppy frame times (AMD)
6. Try **Force Direct Flip** if you want lower DWM overhead
7. Only as a last resort: **Disable Overlays**