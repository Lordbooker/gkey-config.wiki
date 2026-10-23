# Troubleshooting

* **Daemon log:** `journalctl --user -u gkeyd -f`
* **Daemon state:** *Settings* menu and status bar of the application, or
  `busctl --user call io.github.lordbooker.GKeyConfig /io/github/lordbooker/GKeyConfig io.github.lordbooker.GKeyConfig1 Status`

## Device not connected

The status bar of the application names the reason when the device is plugged in but not usable:

* the kernel is too old (G13: Linux 6.19; G11: Linux 5.7; G15, G15 v2, G510: Linux 5.5),
* the kernel driver `hid-lg-g15` does not drive the device,
* another program (e.g. linux-g13-driver) uses the device directly – stop it and replug the device.

## Keys do nothing

Check that no other tool grabs the device (e.g. input-remapper) and replug the device. Check that
the daemon runs (status bar).

## LEDs do not change

See the *Backlight* tab. Changing LEDs needs membership in the group `gkey`; after joining it a
complete logout is needed ([[Installation]]).

## Report a problem

Open an [issue](https://github.com/Lordbooker/gkey-config/issues) and attach

* the daemon log: `journalctl --user -u gkeyd -b`,
* for a G13 the output of
  [`scripts/probe-g13.sh`](https://github.com/Lordbooker/gkey-config/blob/main/scripts/probe-g13.sh),
* for other devices the output of `grep -H . /sys/class/input/event*/device/name` and
  `ls /sys/class/leds`.

Owners of a G510, G15, G15 v2 or G11: a short report whether the keys, the LEDs and the LCD work
helps to mark the device as tested.
