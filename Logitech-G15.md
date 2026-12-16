# Logitech G15

The **first version** of the G15 with 18 G keys. For the later model with six G keys see
[[Logitech G15 v2]].

**Status:** supported, tested by a user. Supported by the kernel since Linux 5.5. USB ID
`046d:c222`.

Tested with gkey-config 1.10.1 on CachyOS (Linux 7.3.8, KDE Plasma 6.8.4, Wayland) on a G15 of the
first generation with blue backlight
([issue #49](https://github.com/Lordbooker/gkey-config/issues/49)): device detection, all 18 G
keys, M1–M3, key backlight, LCD with start animation and all pages, text from scripts, macro
recording with MR including timing, macro playback, and start after login and after a reboot.

## Keys

| Keys | Function |
|---|---|
| G1–G18 | bindable |
| L1–L4 (below the LCD) | bindable |
| BD (round button left of the LCD keys) | fixed: next LCD page |
| M1–M3 | fixed: switch layer |
| MR | fixed: start/stop macro recording (while the application is open) |

gkey-config only uses the keyboard's gaming-key interface; the normal keys are not affected.

## LCD

Monochrome, 160 × 43 pixels, same pages as on the G13 – see [[LCD pages]]. Tested on a G15
(issue #49).

## Backlight

The keys and the LCD each have three brightness steps. The *Backlight* tab sets both per profile:
*Off / Dim / Bright*. The backlight button on the keyboard still works; the profile sets its
brightness again when it becomes active. M LEDs show the layer, the MR LED lights while recording.
