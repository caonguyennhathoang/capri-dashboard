[English](README.md) · [Tiếng Việt](README.vi.md)

# Capri Dashboard

A browser-based control panel by Shadrowsily for Raspberry Pi 5. Monitor the Pi, manage files and user services, and control an optional TFT display from one interface. The frontend uses plain HTML, CSS and JavaScript, with a Python server managed by a systemd user service.

## Features

| Tab | What you can do |
| --- | --- |
| Overview | Check CPU, memory, temperature, uptime, root-disk usage, microSD writes and connection status. Sign in as an administrator and manage Wi-Fi |
| Display | Preview, crop and rotate GIFs for the TFT, or select clock, system, Wi-Fi and Capri Anthem screens |
| Activity | Inspect resource graphs and sort processes by CPU or memory. The server samples approximately every two seconds |
| Files | Browse the filesystem, create folders, upload, download, rename, cut and paste, or move items to Trash |
| Projects | Inspect Capri Anthem status and memory usage, and start, stop or restart its separately installed service |

Open `index.html` directly in a browser, or add `?demo=1` to the dashboard URL, to preview the interface with simulated data.

## Install on Raspberry Pi

The current setup targets Raspberry Pi 5 with 64-bit Raspberry Pi OS based on Debian Trixie and systemd. TFT hardware, NetworkManager and Capri Anthem are optional integrations. File moves require GNU `mv` with `--update=none-fail`; Trash support uses `gio`.

Clone this repository or download and extract its ZIP. From that directory, run the following as the Linux account that will operate the dashboard.

~~~sh
sudo apt update
sudo apt install python3 libglib2.0-bin

install -d "$HOME/.local/share/capri-dashboard" "$HOME/.config/systemd/user"
install -m 0644 server.py index.html "$HOME/.local/share/capri-dashboard/"
install -m 0644 capri-dashboard.service "$HOME/.config/systemd/user/"

systemctl --user daemon-reload
systemctl --user enable --now capri-dashboard.service
~~~

On a device in the same network, open `http://PI_ADDRESS:8765/`. Use the Pi's LAN IPv4 address, or its mDNS name if supported. Run `hostname -I` on the Pi to find its addresses.

~~~sh
systemctl --user status capri-dashboard.service
curl -fsS http://127.0.0.1:8765/api/admin
~~~

To run the user service at boot without an interactive login, enable lingering for that account with `sudo loginctl enable-linger "$(id -un)"`.

## Administrator access

Generate a sign-in code on the Pi, using the same account that runs the dashboard.

~~~sh
python3 "$HOME/.local/share/capri-dashboard/server.py" --admin-code
~~~

Enter it in **Quản trị** on the Overview tab. Codes expire after five minutes and can be used once. The resulting session covers files, display controls, projects and Wi-Fi management. Generate a new code after the dashboard service restarts.

The dashboard uses HTTP and is intended for a trusted local network. Overview metrics are visible on the LAN before sign-in. Requests from the Pi itself through `127.0.0.1:8765` receive local administrative access. Keep the service within your LAN and keep administrator codes private.

## Files and services

- Choose **Toàn bộ Pi** to start at `/`. Home and Pictures provide shortcuts.
- Select an item to rename it, or choose **Cắt**, navigate to another directory and select **Dán vào đây**. An existing destination is preserved.
- Upload several files in one operation, with a maximum of **1 GiB per file**. Moving to Trash requires confirmation and depends on the destination filesystem's support.
- File operations use the dashboard account's Linux permissions. Follow a symbolic link by browsing to its real target path.
- The Projects tab controls the `capri-anthem.service` user unit. Install Capri Anthem separately if you want to use these controls.

## Optional TFT display

The display code targets an ILI9341 **320 × 240** module on SPI0. Enable SPI through `sudo raspi-config` and reboot if requested. The signal mapping below comes from the driver. Follow your module's documentation for power and backlight wiring.

| Signal | BCM GPIO | Physical Pi pin |
| --- | --- | --- |
| MOSI / SDI | 10 | 19 |
| SCLK | 11 | 23 |
| CS / CE0 | 8 | 24 |
| DC | 25 | 22 |
| RESET | 27 | 13 |

Install dependencies and user units from the repository directory.

~~~sh
sudo apt install python3-pil python3-lgpio python3-spidev python3-numpy fonts-dejavu-core

install -m 0644 lcd_clock.py lcd_player.py lcd_test.py "$HOME/.local/share/capri-dashboard/"
install -m 0644 capri-display.service capri-display-clock.service "$HOME/.config/systemd/user/"
systemctl --user daemon-reload
ls -l /dev/spidev0.0
~~~

The service account needs access to SPI and GPIO devices. In Display, choose an information screen or select and crop a GIF. Input GIFs are limited to **8 MiB** and **1920 × 1080**. The player prepares RGB565 frames before looping and targets up to **24 fps** in fullscreen mode. Actual playback speed depends on the file and SPI connection.

## Wi-Fi management

Wi-Fi controls use NetworkManager on `wlan0` and a separate system service. Once the dashboard is running and `nmcli` works, run the installer as the account operating the dashboard.

~~~sh
./install-wifi.sh
systemctl status capri-wifi.socket
~~~

The installer uses `sudo` to install the service and grant the current account access to its socket. Overview can activate saved networks, add WPA/WPA2 networks, update passwords and remove profiles. Switching networks may disconnect your browser while the Pi reconnects. If a fallback hotspot is configured on the Pi, the interface can guide you back to it.

## Source layout

| File | Responsibility |
| --- | --- |
| [index.html](index.html) | Browser UI, graphs, demo mode and controls |
| [server.py](server.py) | HTTP API, metrics, administrator sessions, files and user-service operations |
| [capri-dashboard.service](capri-dashboard.service) | Dashboard user service |
| [lcd_clock.py](lcd_clock.py), [lcd_player.py](lcd_player.py), [lcd_test.py](lcd_test.py) | TFT screens, GIF playback and shared SPI driver |
| `capri-display*.service` | Display modes managed by systemd |
| [wifi-switch.py](wifi-switch.py), [capri-wifi.socket](capri-wifi.socket), [capri-wifi@.service](capri-wifi@.service) | Unix socket and NetworkManager operations |
| [install-wifi.sh](install-wifi.sh) | Wi-Fi integration and dashboard-server installation |

## Troubleshooting

The current UI calculates sample age against the Pi's clock. If data appears stale, check both the service and network connection.

| Symptom | Check |
| --- | --- |
| Page does not open | Run `systemctl --user status capri-dashboard.service` and check the LAN address and port `8765` |
| Administrator code expired | Generate a new code on the Pi. Keep the same dashboard address throughout the browser session |
| File operation fails | Check account permissions, read-only mounts and existing destination names |
| Wi-Fi controls unavailable | Check `systemctl status capri-wifi.socket` and `nmcli device status` |
| TFT stays blank | Check `/dev/spidev0.0` and the display service log |

~~~sh
journalctl --user -u capri-dashboard.service -n 60 --no-pager
journalctl --user -u capri-display.service -u capri-display-clock.service -n 60 --no-pager
~~~
