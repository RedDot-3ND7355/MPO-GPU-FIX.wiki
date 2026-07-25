# TDR

**TDR** stands for **Timeout Detection and Recovery**.

It is a Windows safety feature that monitors the graphics driver. If the GPU stops responding for too long (default is about 2 seconds), Windows resets the driver to try to recover. When this happens too aggressively, it can cause game crashes, black screens, or the classic “Display driver stopped responding and has recovered” message even when there is no real hardware problem.

### What the TDR Fix does

Increases the timeout delay so Windows is less aggressive about resetting the GPU driver.

### When to use

Enable the TDR Fix if you experience:
- “Display driver stopped responding and has recovered” messages
- Random game crashes or black screens related to GPU timeouts
- Instability that improves after increasing the TDR delay

### How to use

1. Open **MPO-GPU-FIX**
2. Toggle **TDR Fix** ON
3. Reboot
4. Test your games

### Note

This change only affects the timeout delay. For how Windows reacts after a timeout is detected, see the **TDRLevel** page.