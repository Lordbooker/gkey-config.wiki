# Logitech G11

**Status:** untested – described from the kernel driver `hid-lg-g15`, no test hardware. Supported
by the kernel since Linux 5.5. USB ID `046d:c225`.

The kernel treats the G11 as "a G15 without the LCD". gkey-config shows only the keys the G11
actually has.

Feedback from G11 owners is very welcome, see [[Troubleshooting]].

## Keys

| Keys | Function |
|---|---|
| G1–G18 | bindable |
| M1–M3 | fixed: switch layer |
| MR | fixed: start/stop macro recording (while the application is open) |

gkey-config only uses the keyboard's gaming-key interface; the normal keys are not affected.

## Backlight

Three brightness steps, set per profile in the *Backlight* tab: *Off / Dim / Bright*. M LEDs show
the layer, the MR LED lights while recording.
