The usual case when users still get issues after attempting the MPO Fix & ULPS Tweak is usually fixed by doing the following:

***

- BIOS needs to be updated
- BIOS CMOS Reset (Usually located on the the panel depending on models) or remove battery from motherboard for 15-20 seconds (make sure power is off and unplugged)

NOTE: You can reapply your DOCP/XMP Profile after doing any of the above.

- DDU in Safe Mode do prevent any older drivers from causing conflicts (Such as chipset, audio, lan & graphics)
- Update to latest Drivers (Usually provided by your motherboard model & manufacturer's support page)

After attempting all of the above (in order), feel free to open "MPOGPUFIX.exe"
and make sure you toggle on the "MPO Fix". 

NOTE: Toggle off ULPS (Optional, AMD ONLY)

More info here: https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/ULPS


***

Getting TDR Errors/GPU Timeout errors?
- You can toggle on TDR Fix on v3+ version of this tool.

More info here: https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/TDR

***

Getting performance drops while having overlays for your game activated or when recording your games?
- You can toggle on HAGS Fix on v4+ version of this tool.

More info here: https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/HAGS

***

Getting good fps but still feels choppy and unresponsive at times? You might be victim of bad frame time.
- You can use the shader cache dropdown and set it to "ON" on v5+ version of this tool.

More info here: https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/SHADER-CACHE-(AMD)

***

Getting black screens and TDR not recovering your gpu drivers? You might be victim of bad TDRLevel setting.
- You can use the tdrlevel dropdown and set it to "Def" for default on v6+ version of this tool.

More info here: https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/TDRLevel

***

Getting stutters with high framerate monitors (and multiple monitors) such as 240HZ? Here's a workaround:
- Lower the HZ **(Settings -> System -> Display -> Advanced Display -> Choose Refresh Rate lower than 240 for all monitors)**

***

Wanting to solve overlays giving bad performance for your games and such without using mpo fix or disable overlays?
This reg edit has been proven useful in many cases for those who wants to use the advantages of MPO.
- You can toggle on OverlayMinFPS Fix on v7+ version of this tool.

More info here: https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/OverlayMinFPS

***

Getting constant overlay issues like game stutters and bad performance?
This reg edit will completely disable MPO and Overlays Windows features.
- You can toggle on Disable Overlays on v7+ version of this tool.

More info here: https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki/Disable-Overlays

***

Still getting flickers with MPO Disabled on your AMD GPU? You might be affected by the FreeSync bug.
There's only 2 things you need to do to solve this issue:
- Open your monitors settings then turn off FreeSync
- Open your AMD Software and disable FreeSync on there as well for all Displays **(Settings Cog -> Display -> AMD FreeSync -> Off)**
- OPTIONAL: Try better cable such as DP 2.1 (not below)

***

Additional stuff on windows that causes issues depending on user specs that can be disabled safely:
- Variable Refresh Rate **(Settings -> System -> Display -> Graphics -> Default Graphic Settings)**
- Game Mode **(Settings -> Gaming -> Game Mode)**
- Game DVR Aka "Record what happened" **(Settings -> Gaming -> Captures)**

***

**All in all**, doing these steps should solve your issues.
If you still experience any issues after doing all of these steps
There might be something else causing it. From that point on, good luck!
Could be a software, misoptimized games, other driver conflicts related to USB, hardware issues (faulty: board/ram/gpu/cpu/hdd/nvme/...)
Check your cables, make sure they're plugged properly. The list of possibilities goes on and on...