# LCD pages

Devices with LCD: [[Logitech G13]] (tested), [[Logitech G510]], [[Logitech G15]],
[[Logitech G15 v2]] (untested). The LCD is monochrome, 160 × 43 pixels.

![LCD tab with preview](https://raw.githubusercontent.com/Lordbooker/gkey-config/main/docs/images/tab-lcd.png)

## Pages

| Page | Content |
|---|---|
| Start animation | a flame wall burns the start image and reveals Tux and the device name (about 9 s); see below |
| Status | device, profile, layer M1–M3, "REC" while recording |
| System | load of CPU, RAM, GPU and VRAM as bars with percentages; CPU and GPU temperature, used RAM and VRAM |
| Clock | time with seconds, day and date in your language |
| Text | text from scripts, up to five lines ([[Scripting with D-Bus]]) |

The *LCD* tab chooses the enabled pages and their order (global for all devices), shows a preview
and can show a page on the device. The round button BD shows the next page; other keys can be bound
to *LCD page* actions (next, previous or a specific page).

## Start animation

The flame intro known from linux-g13-driver. On the G13 it starts with the firmware's "G13"
logo, on G15, G15 v2 and G510 with a dark display; at the end Tux and the device name appear.

* It is the first entry in the LCD tab and cannot be moved; untick it to switch it off.
* When enabled it plays every time the device connects – when the daemon starts at login, after
  replugging and after waking up – and its final image stays until you switch to the next page.
* It is not part of the pages the round button goes through; "next" goes to the first page.
* A text from a script interrupts it; after a temporary text it continues.
* `LcdPage s intro` (D-Bus) or *Show this page on the device* plays it again.

New installations have it enabled; after an update from an older version it is listed unticked.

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
