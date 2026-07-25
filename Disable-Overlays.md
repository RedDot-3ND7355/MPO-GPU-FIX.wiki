This is a **last resort** option that completely disables Windows Desktop Window Manager overlays.

### What it does
- Sets `DisableOverlays = 1` in the GraphicsDrivers registry key
- Disables MPO, OverlayMinFPS, and other overlay-related features

### When to use
Only use this if you still have severe stuttering, flickering, or crashes **after** trying the standard MPO Fix.

### Warning
- Can cause issues in some DX12 games
- May affect fullscreen optimizations
- Recommended to disable MPO Fix and OverlayMinFPS Fix when using this

### How to use
1. Open MPO-GPU-FIX
2. Enable **Disable Overlays**
3. Reboot
4. Test thoroughly

### How to verify it worked

1. Press `Win + R`, type `dxdiag`, and press Enter
2. Go to the **Display** tab
3. Click **Save All Information**
4. Open the text file and search for `MPO`
5. It should now say **"Not Supported"** or show **MaxPlanes: 1**

**Note:** This is a heavy-handed tweak. Use only if necessary and revert when possible. There is no official Microsoft documentation for this specific key, but it is widely used in the community.