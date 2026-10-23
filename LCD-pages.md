# LCD pages

Devices with LCD: [[Logitech G13]] (tested), [[Logitech G510]], [[Logitech G15]],
[[Logitech G15 v2]] (untested). The LCD is monochrome, 160 × 43 pixels.

![LCD tab with preview](https://raw.githubusercontent.com/Lordbooker/gkey-config/main/docs/images/tab-lcd.png)

## Pages

| Page | Content |
|---|---|
| Status | device, profile, layer M1–M3, "REC" while recording |
| System | load of CPU, RAM, GPU and VRAM as bars with percentages; CPU and GPU temperature, used RAM and VRAM |
| Clock | time with seconds, day and date in your language |
| Text | text from scripts, up to five lines ([[Scripting with D-Bus]]) |

The *LCD* tab chooses the enabled pages and their order (global for all devices), shows a preview
and can show a page on the device. The round button BD shows the next page; other keys can be bound
to *LCD page* actions (next, previous or a specific page).

## System page

* CPU load from `/proc/stat`, RAM from `/proc/meminfo` (used = total − available).
* CPU temperature: AMD (`k10temp`, `zenpower`) or Intel (`coretemp`).
* GPU: AMD graphics cards with the `amdgpu` driver – load, VRAM and temperature of the card with
  the most VRAM. Intel graphics have no load value in sysfs; NVIDIA is not supported yet.
* Without a supported GPU the page shows CPU, RAM and swap (if configured).
* The values are refreshed once per second, only while the page is shown.

## Text page

```bash
busctl --user call io.github.lordbooker.GKeyConfig /io/github/lordbooker/GKeyConfig \
    io.github.lordbooker.GKeyConfig1 LcdText si "Build done" 5
```

Lines are separated by a newline character; in bash write `$'Line 1\nLine 2'`. With a duration in seconds the text is shown temporarily and the previous
page returns; 0 keeps it until the page is changed.
