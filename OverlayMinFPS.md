# OverlayMinFPS Fix

This tweak removes the performance cap that Windows sometimes applies to overlays (Discord, Steam, etc.).

### What it does
- Sets `OverlayMinFPS = 0` in `SYSTEM\CurrentControlSet\Control\GraphicsDrivers`
- Allows overlays to run at unlimited FPS instead of being capped (often at 60 FPS)

### When to use
Use this if you notice stuttering or low performance in games while overlays (Discord, NVIDIA/AMD overlay, etc.) are active.

### Warning
- Only effective when overlays are enabled
- May increase power consumption slightly

### How to use
1. Open MPO-GPU-FIX
2. Enable **OverlayMinFPS Fix**
3. Reboot
4. Test in-game with overlays running

**Note:** This is particularly useful for users who keep Discord/Steam overlays on while gaming.