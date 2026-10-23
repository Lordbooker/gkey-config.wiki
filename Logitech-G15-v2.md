# Logitech G15 v2

The second version of the G15 with six G keys. For the first version see [[Logitech G15]].

**Status:** untested – described from the kernel driver `hid-lg-g15`, no test hardware. Supported
by the kernel since Linux 5.5. USB ID `046d:c227`.

Feedback from G15 v2 owners is very welcome, see [[Troubleshooting]].

## Keys

| Keys | Function |
|---|---|
| G1–G6 | bindable |
| L1–L4 (below the LCD) | bindable |
| BD (round button left of the LCD keys) | fixed: next LCD page |
| M1–M3 | fixed: switch layer |
| MR | fixed: start/stop macro recording (while the application is open) |

The device picture in the application is schematic; it does not show the physical arrangement of
the G keys.

## LCD

Monochrome, 160 × 43 pixels, same pages as on the G13 – see [[LCD pages]]. The LCD output has not
been tested on a G15 v2 yet.

## Backlight

Keys and LCD each have three brightness steps, set per profile in the *Backlight* tab:
*Off / Dim / Bright*. M LEDs show the layer, the MR LED lights while recording.
