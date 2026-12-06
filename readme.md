<picture>
  <source media="(prefers-color-scheme: dark)" srcset="/docs/images/TOTEM_logo_dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="/docs/images/TOTEM_logo_bright.svg">
  <img alt="TOTEM logo font" src="/docs/images/TOTEM_logo_bright.svg">
</picture>

# ZMK CONFIG FOR THE TOTEM SPLIT KEYBOARD

[Here](https://github.com/GEIGEIGEIST/totem) you can find the hardware files and build guide.\
[Here](https://github.com/GEIGEIGEIST/qmk-config-totem) you can find the QMK config for the TOTEM.

TOTEM is a 38 key column-staggered split keyboard running [ZMK](https://zmk.dev/) or [QMK](https://docs.qmk.fm/). It's meant to be used with a SEEED XIAO BLE or RP2040.


![TOTEM layout](/docs/images/TOTEM_layout.svg)



## KEYBEACON (LAYER + MODIFIER STATUS OVER BLE)

This config enables [zmk-keybeacon](https://github.com/ykiewang/zmk-keybeacon) (`v1.4.4`): the
central (left) half reports keyboard status over its host BLE connection, so the
[KeyBeacon](https://github.com/ykiewang/keybeacon) desktop app can show:

- the active layer (name + index) and modifier state (KBP 1.0),
- connection status, active BLE profile, per-half battery (KBP 1.1),
- per-connection host-link slot so each bonded host can tell "in use on this
  computer" from "active on another computer" (KBP 1.2 `HOST_LINK` characteristic), and
- the full physical keymap — every key on every layer — which the app's keymap viewer
  renders as a live cheat sheet with readable key labels (KBP 1.4).

![KeyBeacon on macOS: active layer, connectivity, per-half battery and output](/docs/images/keybeacon-macos.png)

**Download the desktop app**: [KeyBeacon 0.6.9](https://github.com/ykiewang/keybeacon/releases/tag/v0.6.9)
(.dmg / .zip for macOS; self-contained .zip for Windows x64 / arm64 — first launch: right-click → Open on macOS, "More info → Run anyway" on Windows).

**Config details**:

- Enabled on the central half only via `CONFIG_ZMK_KEYBEACON=y` in
  `config/boards/shields/totem/totem_left.conf`; the right half and `settings_reset`
  compile it out automatically.
- All KBP 1.1/1.2 sub-characteristics are on (`CONFIG_ZMK_KEYBEACON_CONNECTIVITY=y` /
  `CONFIG_ZMK_KEYBEACON_BATTERY=y` / `CONFIG_ZMK_KEYBEACON_HOST_LINK=y`), plus
  `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_FETCHING=y` so the central can report
  the right half's battery.
- Module pinned at `revision: v1.4.4` in `config/west.yml` — on top of the ZMK API
  compatibility contract (fail-fast at CMake configure time if ZMK upstream renames
  symbols) and the KBP 1.2 per-connection Host-Link characteristic, this adds the KBP 1.4
  keymap characteristics (physical layout + per-layer bindings) and makes `&kp` report its
  HID usage page so the viewer labels media keys and modified keys by name. See
  [zmk-keybeacon CHANGELOG](https://github.com/ykiewang/zmk-keybeacon/blob/main/CHANGELOG.md).



## HOW TO USE

- fork this repo
- `git clone` your repo, to create a local copy on your PC (you can use the [command line](https://www.atlassian.com/git/tutorials) or [github desktop](https://desktop.github.com/))
- adjust the totem.keymap file (find all the keycodes on [the zmk docs pages](https://zmk.dev/docs/codes/))
- `git push` your repo to your fork
- on the GitHub page of your fork navigate to "Actions"
- scroll down and unzip the `firmware.zip` archive that contains the latest firmware
- connect the left half of the TOTEM to your PC, press reset twice
- the keyboard should now appear as a mass storage device
- drag'n'drop the `totem_left-seeeduino_xiao_ble-zmk.uf2` file from the archive onto the storage device
- repeat this process with the right half and the `totem_right-seeeduino_xiao_ble-zmk.uf2` file.