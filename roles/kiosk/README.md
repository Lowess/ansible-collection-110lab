# kiosk

Run a web page in Chromium on Raspberry Pi OS Desktop with labwc. Chromium
starts after desktop auto login and restarts if it exits. The desktop remains
underneath for troubleshooting, and SSH remains available. The role rotates
`HDMI-A-1` by 270 degrees and configures the ILITEK touchscreen to match.
It leaves Wi-Fi credentials alone.

The optional `app` mode opens a maximized window without Chromium tabs or an
address bar. It lets the Raspberry Pi OS on-screen keyboard appear above the
page when a text field receives focus. True fullscreen mode can hide that
keyboard behind Chromium. The desktop panel or window border may still be
visible in `app` mode.

## Requirements

- Raspberry Pi OS Desktop with labwc and a working network connection
- An existing non-root user for the desktop session
- SSH and sudo access for Ansible

The role explicitly checks that Ansible can become root before touching APT or
system settings. If that check fails under Semaphore, configure its task to
use a credential with sudo privileges and provide a become password when that
account requires one.

## Variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `kiosk_user` | `pi` | Existing desktop user |
| `kiosk_url` | empty, required | HTTP(S) page to display |
| `kiosk_browser_package` | `chromium` | Debian package to install |
| `kiosk_browser_binary` | `/usr/bin/chromium` | Browser executable |
| `kiosk_browser_mode` | `fullscreen` | `app` for on-screen keyboard; `fullscreen` for true kiosk fullscreen |
| `kiosk_restart_delay` | `5` | Seconds before restarting Chromium after exit |
| `kiosk_desktop_autologin` | `true` | Enable desktop auto login with `raspi-config` |
| `kiosk_disable_screen_blanking` | `true` | Keep the kiosk display on |
| `kiosk_touch_calibration_enabled` | `true` | Install the measured ILITEK udev calibration rule; disable for other panel orientations |
| `kiosk_watchdog_enabled` | `false` | Install a systemd timer to check connectivity every minute |
| `kiosk_watchdog_reboot_after_minutes` | `10` | Continuous full outage before one reboot attempt |
| `kiosk_watchdog_reboot_cooldown_minutes` | `360` | Minimum time between reboot attempts across outages |
| `kiosk_watchdog_connectivity_urls` | Google and Cloudflare probes | Independent HTTP(S) endpoints used to distinguish Internet loss from a Home Assistant outage |

## Usage

```yaml
---
- name: Configure kiosk
  hosts: kiosk
  become: true
  roles:
    - role: splash
      vars:
        splash_user: pi
        splash_rotation: 0
    - role: kiosk
      vars:
        kiosk_user: pi
        kiosk_url: "https://example.com/"
```

The [splash role](../splash/README.md) is separate. The example and
`playbooks/kiosk.yml` compose it with `kiosk` so it draws the boot image and
sets the labwc desktop background.

Set `splash_image` and `splash_rotation` on the splash role to customize the
image and its orientation.

`playbooks/kiosk.yml` enables the connectivity watchdog for this Pi. Its
one-minute timer first checks `kiosk_url`. If the dashboard is unavailable but
any public probe succeeds, it does not reboot. When the dashboard becomes
reachable again, it closes the kiosk Chromium process so the existing launcher
reopens the page. Only if the dashboard and *all* public probes fail for the
configured duration does it request one reboot. State in
`/var/lib/kiosk-watchdog` survives reboot and prevents a restart loop. The
cooldown also limits reboot attempts after separate outages. The watchdog
respects `~/.config/kiosk/paused` when deciding whether to refresh Chromium.
While the pause file exists, it also suspends reboot checks so troubleshooting
is not interrupted.

The HTTP checks cannot detect a stale Home Assistant WebSocket while the page
still answers HTTP requests. For that case, inspect Chromium and Home Assistant
logs; a browser-side health check would be a separate feature.

Inspect the watchdog with `systemctl status kiosk-watchdog.timer` and
`journalctl -u kiosk-watchdog.service -t kiosk-watchdog -n 80`. Disable it by
setting `kiosk_watchdog_enabled: false` and rerunning the role.

The touchscreen calibration is installed as
`/etc/udev/rules.d/99-ilitek-touch-calibration.rules`. It matches only ILITEK
touchscreen events and applies `0 1 0 -1 0 1`, measured for this panel in its
270-degree orientation. Remove any older `<calibrationMatrix>` from the kiosk
user's labwc configuration before applying this rule; labwc can override the
udev default. Reboot after the first run or a change to the rule; reloading
udev rules alone does not recreate the existing input device. Set
`kiosk_touch_calibration_enabled: false` if the touchscreen uses another
orientation.

After the first run, log out and back in or reboot once to start the kiosk
session. Later role changes to the launcher also take effect after the next
desktop login or browser restart. The role uses `raspi-config` to select the
Raspberry Pi OS desktop auto-login mode; configure the kiosk user as the Pi's
primary desktop user before running it.

In Raspberry Pi OS Control Centre > Display, set **On-screen keyboard** to
**Enabled if touchscreen found** or **Enabled always**. Squeekboard must be
enabled as well as visible above the browser for text entry to work.

## Debugging over SSH

Use the kiosk user's home directory in place of `/home/pi` if needed.

```sh
# Pause restarts, then close Chromium to reveal the desktop.
touch /home/pi/.config/kiosk/paused
pkill -u pi -x chromium || true

# Read browser logs.
journalctl -b -t kiosk-chromium --no-pager -n 80

# Resume; the launcher checks the pause file every two seconds.
rm /home/pi/.config/kiosk/paused
```

To disable startup permanently, remove the Ansible-marked block from
`~/.config/labwc/autostart` and log out. A later run of this role will restore
that block.

Chromium uses its basic password store to avoid a keyring dialog at automatic
login. Saved browser credentials are protected by the Pi user's file
permissions rather than a separate keyring password.
