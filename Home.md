Kobo Arc 10HD Tablet Wiki 
===
Index
---

* [Description](#description)
* [Features](#features)
* [Bug List](#bug-list)
* [Installation](#limitations)
* [Upgrading](#upgrading)
* [Tweaks](#tweaks)

Tweaks
---

#### FPS Limit

The system has a default FPS limit (30) to save battery power. Higher FPS is good for bench-marking and smoother performance. Sometimes increasing the FPS limit may result in screen tearing. The FPS limit persists across reboots. It can be set to any desired value;

`setprop persist.sys.NV_FPSLIMIT 60`  
`setprop persist.tegra.NV_FPSLIMIT 60`

#### Touch Screen

The touchscreen can be re-calibrated on demand. This re-aligns the sensor coordinates, and may mitigate some touch inaccuracies. The touchscreen is briefly disabled during calibration. To calibrate the touchscreen;

#### Internal Volume

`cat /sys/bus/i2c/drivers/fts_ts/1-0038/ftsclb;`  
`cat /sys/bus/i2c/drivers/fts_ts/1-0038/ftsuniformity;`

The system by default does not have the internal speaker and headset volumes set to their maximum output. The internal volume is not the android system volume but the low level audio output. To set both the headphone and speaker output to the maximum internal volume;

`alsa_amixer sset Speaker 31`  
`alsa_amixer sset HP 31;`