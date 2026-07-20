# DX - Navi Switches (AMD)

This advanced feature allows switching between different DirectX compatibility modes, primarily for **Navi** GPUs.

> **Preview from the tool:**

<img width="648" height="276" alt="image" src="https://github.com/user-attachments/assets/e580ff25-6ca2-41f1-bd35-fcec5a314264" />


### Supported GPUs
- RX 5000 Series
- RX 6000 Series
- RX 7000 Series
- (Newer RDNA3+ cards may also work)

### Important Warning
**Please DO NOT** set DX9 NAVI with Regular DX11 or Full DXNAVI on **Polaris, Vega, or APU** cards to prevent issues!

### How it works
Some AMD drivers contain multiple DX files. This option lets you switch between them for better compatibility or performance in certain games.

The tool restarts the GPU adapter to apply changes **on the fly** (no reboot needed, but you may still reboot if wanted).

### Sources & Credits
- Made possible thanks to this documentation: [NzDXSwitch](https://nimez-dxswitch.pages.dev/NzDXSwitch)
- Inspired by: [Radeon-DX-Configurator](https://github.com/cbk0313/Radeon-DX-Configurator)

***

References for knowing which architecture your AMD card is and to help choose the proper setting for your gpu.

Polaris Cards:
 - RX 500/600 Series
 - RX 500/600 Mobile Series
 - RX Vega M Series (uses Polaris architecture)
 - Radeon 500/600 Series
 - Radeon Pro WX Series
 - and more...

Vega Cards:
 - Radeon Pro Vega Series
 - Radeon RX Vega Series
 - and more...

RDNA v1 Cards:
 - Radeon RX 5000 Series
 - Radeon RX 5000 Mobile Series
 - Radeon Pro V/W Series
 - and more...

RDNA v2+ Cards (up to now):
 - Radeon RX 6000 Series
 - Radeon RX 6000 Mobile Series
 - Radeon Pro V/W Series
 - All recent cards (RDNA v3+)
 - and more...