# Scripting with D-Bus

The daemon can be controlled from scripts with the command line tool `gkeyctl` or directly over
its D-Bus API.

## gkeyctl

*Available in the first release after 1.10.1; not part of 1.10.1 and older.*

```bash
gkeyctl status                       # daemon, devices, active profile and layer, macros
gkeyctl status --json                # the same as JSON (D-Bus Status)
gkeyctl profiles                     # profiles of the device
gkeyctl profile Gaming               # switch profile (case is ignored when unambiguous)
gkeyctl profile next                 # next / previous profile
gkeyctl mode 2                       # switch to layer M2
gkeyctl backlight "#3399ff"          # temporary colour (also: R G B), until the next profile change
gkeyctl backlight reset              # back to the profile's backlight
gkeyctl macro run hello              # run a macro once; "macro stop" stops it
gkeyctl lcd text -s 5 "Build" "done" # text on the LCD for 5 seconds, one argument per line
sensors | head -n 5 | gkeyctl lcd text -   # lines from standard input
gkeyctl lcd page clock               # show an LCD page
```

Without `--model` (`-m`) gkeyctl uses the device that is connected; with several different
devices connected, name one: `gkeyctl -m g510 profile Default`. Model IDs: `g13`, `g510`,
`g15`, `g15v2`, `g11`. `gkeyctl --help` lists all commands.

`gkeyctl status` does not start the daemon; every other command starts it if it is not running.
Exit status: 0 done, 1 refused by the daemon or not found (e.g. an unknown profile), 2 wrong
command line, 3 daemon not running or not answering.

### A profile per game (Steam)

Put this into the launch options of a game (*Properties > General > Launch options*):

```
gkeyctl profile "My game"; %command%; gkeyctl profile Default
```

The profile is active while the game runs and switches back when it ends. This works on every
desktop and in the gaming mode of the Steam Deck. On the Steam Deck gkeyctl is installed in
`~/.local/bin`; if Steam does not find it, use the full path `/home/deck/.local/bin/gkeyctl`.

## D-Bus API

A call starts the daemon on demand.

* Service `io.github.lordbooker.GKeyConfig`
* Object `/io/github/lordbooker/GKeyConfig`
* Interface `io.github.lordbooker.GKeyConfig1`

```bash
DEST="io.github.lordbooker.GKeyConfig /io/github/lordbooker/GKeyConfig io.github.lordbooker.GKeyConfig1"
busctl --user call $DEST Status                    # state as JSON
busctl --user call $DEST SetProfile ss g13 Gaming  # switch profile
busctl --user call $DEST SetMode si g13 2          # switch to layer M2
busctl --user call $DEST LcdText si "Build done" 5 # text on the LCD for 5 seconds
busctl --user call $DEST RunMacro s hello          # run a macro
```

Model IDs: `g13`, `g510`, `g15`, `g15v2`, `g11`.

### Methods

| Method | Effect |
|---|---|
| `Status() → s` | state as JSON: version, devices, profiles, active profile and layer, macros |
| `SetProfile(s model, s name) → b` | activate a profile |
| `SetMode(s model, i mode) → b` | switch layer 1–3 |
| `SetBacklight(s model, i r, i g, i b) → b` | temporary colour (RGB devices) until the next profile change |
| `ResetBacklight(s model) → b` | back to the profile's backlight |
| `Reload()` | re-read profiles and macros (normally automatic) |
| `RunMacro(s name) → b`, `StopMacros()` | run a macro, stop all running macros |
| `SetRecording(b)` | MR LED and recording state |
| `LcdText(s text, i seconds)` | text page, lines separated by newline characters; seconds 0 = until the page is changed; at most 86400 (24 hours) |
| `LcdPage(s page)` | `next`, `previous`, `status`, `system`, `cpu`, `amdgpu`, `nvidia`, `clock`, `text`, `profile`, `intro` (plays the start animation) |
| `CalibrateStick(s model) → b` | G13: the current stick position becomes the rest position |

### Signals

`DeviceAdded(s model, s syspath)`, `DeviceRemoved(s model, s syspath)`,
`ProfileChanged(s model, s name)`, `ModeChanged(s model, i mode)`,
`KeyEvent(s model, s key, b pressed)`, `RecordingChanged(b)`.

```bash
busctl --user monitor io.github.lordbooker.GKeyConfig
```
