# TDRLevel

**TDRLevel** controls how Windows reacts when a GPU timeout is detected by the TDR system.

### TDRLevel values

| Value | Name                  | Description                          |
|-------|-----------------------|--------------------------------------|
| None  | (Default)             | Same as value 3                      |
| 0     | TdrLevelOff           | Detection disabled (never use this)  |
| 1     | TdrLevelBugcheck      | Forces a BSOD on timeout             |
| 2     | TdrLevelRecoverVGA    | Not implemented                      |
| 3     | TdrLevelRecover       | Recover on timeout (recommended)     |

### When to use

- Set **TDRLevel** to **Def** (or 3) if it is currently set to something else.
- Leave it on **None** if that is already showing — this is normal and equivalent to the default recovery behavior.

### How to use

1. Open **MPO-GPU-FIX**
2. Set **TDRLevel** to **Def**
3. Reboot
4. Test your games

### Note

Setting TDRLevel to “None” is completely normal. There is usually no need to change it unless you are specifically troubleshooting timeout behavior.

Microsoft documentation: [TDR Registry Keys](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/tdr-registry-keys)