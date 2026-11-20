# Usage

Click a key in the picture – or press it on the device – and choose what it does. Every change is
saved immediately and applied by the daemon; there is no "apply" button.

## Window

| Element | Purpose |
|---|---|
| Device | the device to edit; untested devices are marked *(untested)* |
| Profile, Manage | choose the active profile; new, duplicate, rename, delete, export, import |
| Layer M1–M3 | the layer shown and edited; switches the device as well |
| Device picture | click a key to edit it; bound keys carry a dot, pressed keys light up |
| Tabs | Key, Backlight, Stick (G13), LCD (devices with LCD), Macros |
| Status bar | whether the daemon runs and the device is connected; start or restart the daemon |

Closing the window keeps the tray icon running; the daemon works without the application. GNOME
shows tray icons only with the extension *AppIndicator and KStatusNotifierItem Support*
(preinstalled on Ubuntu); without it the application simply runs without a tray icon.

*Quit* asks before unsaved changes of a macro are lost (since 1.7.1).

## Tray icon

*Since 1.8.0.* *Settings > Tray icon*, also in the menu of the tray icon, chooses how the icon
looks:

| Choice | For |
|---|---|
| *In colour* (default) | panels that show coloured icons |
| *One colour, light* | dark panels, to match one-colour icons of other programs |
| *One colour, dark* | light panels, to match one-colour icons of other programs |

The icon changes at once. The application cannot find out the colour of the panel itself, so the
choice is yours. It is stored with the other settings of the application, not in the profiles.

## Profiles and layers

* A profile holds the bindings of one device, any number of profiles per device.
* Each profile has three **layers**, M1–M3. The M keys on the device switch the layer, the M LEDs
  show it.
* The active profile and layer are remembered across restarts.
* Profiles can be switched in the application, from the tray, by a key on the device, or from a
  script ([[Scripting with D-Bus]]).

### Export and import

*Since 1.9.0.* *Manage > Export...* saves the selected profile into one `.json` file, together
with the device model and every macro the profile plays. Use it to share a profile or to keep a
copy. *Manage > Import...* reads such a file, or a plain profile file from the profile directory.

* The profile is imported for the device it was exported from. If another device is shown, the
  application switches to that device. A plain profile file belongs to the device shown.
* Nothing that exists is overwritten:
  * If a profile of that name exists, the application asks for a new name and suggests
    "Name (2)".
  * A macro from the file that exists with the same name, steps and description is used as it is.
  * A macro whose name is taken by a different macro is saved as "Name (2)" (or the next free
    number), and the imported profile plays that copy. Your own macro stays unchanged.
* A summary lists the new macros, the macros used as they were and the copies.
* Bindings for keys the device does not have are kept but inactive, and the summary counts them.
* Files larger than 4 MiB are refused. The format is described in [[Files and formats]].

## Key bindings

The *Key* tab edits the selected key in the current layer:

| Action | Effect |
|---|---|
| Not bound | the key does nothing in this layer |
| Key | one key; press and release follow the G key |
| Key combination | several keys pressed together, e.g. Ctrl+Shift+T (captured by pressing them) |
| Mouse button | a mouse button |
| Macro | a macro from the library: run once, repeat while held, start/stop with each press, or run several times |
| Switch layer | M1, M2 or M3 |
| Switch profile | a profile by name, next or previous |
| LCD page | next or previous page, or a specific page (devices with LCD) |

Bindings store physical key positions, not characters. Your keyboard layout applies as usual, so a
binding behaves like the same key on your normal keyboard.

Keys with a fixed function cannot be bound: M1–M3, MR, the round LCD button (BD, always the next
LCD page) and keys the device handles itself (backlight button).

## Macros

The *Macros* tab holds the macro library, shared by all profiles and devices.

![Macros tab](https://raw.githubusercontent.com/Lordbooker/gkey-config/main/docs/images/tab-macros.png)

* **Record:** *Start recording*, then type on your keyboard; MR on the device starts and stops
  recording as well and lights the MR LED. Times between the keys are recorded.
* **Edit:** steps are *press*, *release*, *tap* (press and release) and *wait*. Times can be edited
  in place, all waits can be set at once, steps can be inserted, moved and removed.
* **Play on device** runs the macro through the daemon.
* **Rename** *(since 1.9.0)* gives the macro a new name. Keys bound to it keep playing it: their
  bindings in all profiles of all devices are changed to the new name. The status bar shows how
  many were changed. Unsaved changes of the macro are asked about first.
* The repeat mode belongs to the binding, not to the macro, so one macro can be bound in different
  ways. Pressing the key again stops a running macro.
* Switching profile or layer stops running macros and releases all keys.

## Backlight

The *Backlight* tab sets the backlight of the profile; it is applied whenever the profile becomes
active.

![Backlight tab](https://raw.githubusercontent.com/Lordbooker/gkey-config/main/docs/images/tab-backlight.png)

* G13, G510: a colour (live preview on the device while choosing).
* G11, G15, G15 v2: brightness *Off / Dim / Bright*; on G15 and G15 v2 separately for the keys and
  the LCD.

Without the group `gkey` the LEDs cannot be changed; the tab offers to set this up
([[Installation]]).

Device-specific functions are described on the device pages: [[Logitech G13]], [[Logitech G510]],
[[Logitech G15]], [[Logitech G15 v2]], [[Logitech G11]].
