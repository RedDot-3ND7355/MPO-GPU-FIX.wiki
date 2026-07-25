# Still getting issues?

If you still have problems after applying the MPO Fix (and optionally ULPS), try the following steps **in order**:

### 1. Basic system maintenance

- Update your **BIOS**
- Perform a **CMOS reset** (or remove the motherboard battery for 15–20 seconds with the power unplugged)
  - You can re-apply DOCP/XMP afterward
- Run **DDU in Safe Mode** to completely remove old graphics, chipset, audio, and LAN drivers
- Install the **latest drivers** from your motherboard manufacturer and GPU vendor

### 2. Re-apply the tool fixes

After the steps above:

1. Open **MPO-GPU-FIX**
2. Make sure **MPO Fix** is toggled ON
3. (AMD only) Toggle **ULPS** OFF if needed  
   - **Do not disable ULPS on RX 9000 series**
4. Reboot

### 3. Additional fixes depending on the symptom

| Symptom | What to try |
|---------|-------------|
| TDR / "Display driver stopped responding" errors | Enable **TDR Fix** and set **TDRLevel** to Def |
| Performance drops with overlays or while recording | Enable **HAGS Fix** |
| Good FPS but still feels choppy / bad frame times (AMD) | Set **Shader Cache** to **ON** |
| Still having severe issues after everything else | Try **Disable Overlays** (last resort) |

### 4. Still getting flickers with MPO disabled on AMD?

You might be affected by the FreeSync bug. Try this:

1. Open your **monitor’s OSD settings** and turn **FreeSync OFF**
2. Open **AMD Software** → Settings (cog) → Display → **AMD FreeSync** → set to **Off** for all displays
3. Optional: Try a better cable such as **DisplayPort 2.1** or **HDMI 2.1** (higher quality cables can improve signal integrity)

### 5. Other Windows settings that can cause issues

These can be disabled safely depending on your system:

- **Variable Refresh Rate**  
  Settings → System → Display → Graphics → Default graphics settings → turn off Variable refresh rate

- **Game Mode**  
  Settings → Gaming → Game Mode → Off

- **Game DVR / “Record what happened”**  
  Settings → Gaming → Captures → turn off background recording features

### 6. Stutters on high refresh rate monitors (especially 240 Hz + multi-monitor)

Temporary workaround:

- Lower the refresh rate  
  Settings → System → Display → Advanced display → set a lower refresh rate (e.g. 120 Hz or 144 Hz) on all monitors and test

### Related pages

- [MPO](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/MPO)
- [ULPS](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/ULPS)
- [TDR](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/TDR)
- [TDRLevel](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/TDRLevel)
- [HAGS](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/HAGS)
- [Shader Cache (AMD)](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/SHADER-CACHE-(AMD))
- [Disable Overlays](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/Disable-Overlays)

---

**Developer note**

Following all the steps above should resolve the issue for most people.

If you’re still having problems after doing everything listed here, the cause is likely something else — for example:

- A specific game being poorly optimized
- Conflicting software or overlays
- Driver conflicts (USB, chipset, audio, etc.)
- Hardware issues (faulty GPU, RAM, motherboard, storage, etc.)
- Bad or loosely connected cables

Double-check your cables and connections, and keep troubleshooting from there.

Good luck!