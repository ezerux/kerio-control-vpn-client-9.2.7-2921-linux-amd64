# Kerio Control VPN Client (v9.2.7-2921) + GUI for Modern Ubuntu / Debian

An all-in-one `.deb` package combining the legacy **Kerio Control VPN Client (`9.2.7-2921`)** daemon with a modern **Python GTK / System Tray GUI wrapper**, patched to run reliably on contemporary Ubuntu and Debian distributions.

<img width="635" height="475" alt="image" src="https://github.com/user-attachments/assets/b394952d-50fe-4c13-bb03-c708301f04c5" />


---

## Key Fixes & Improvements

* **Modern Kernel `kvnet` Interface Initialization:** Automatically assigns a valid locally administered MAC address (`02:50:41:00:00:01`) and brings the `kvnet` virtual interface `UP` upon connection, resolving modern kernel initialization issues where tunnels connect without passing traffic.
* **Systemd & SysVinit Conflict Resolution:** Disables the legacy `/etc/init.d/kerio-kvc` init script and clears stale PID/lock files on startup so `systemd` manages `kerio-kvc.service` cleanly without duplicate instance errors.
* **All-in-One Unified Package:** Combines the patched `kvpncsvc` background service and the GTK/AppIndicator tray frontend into a single `.deb` (`kerio-control-vpnclient-allinone`), automatically pulling in required runtime dependencies (`net-tools`, Python GTK bindings, Polkit).
* **Clean-Slate Configuration:** Ships with an empty `/etc/kerio-kvc.conf` template so fresh installations start with zero pre-filled credentials.

---

## Installation

1. Download the latest `.deb` file from the **Releases** page (or clone this repository).
2. Install it using `apt` so all dependencies are resolved automatically:

```bash
sudo apt update
sudo apt install ./kerio-control-vpnclient-allinone_9.2.7.2921-gui1.5_amd64.deb
```

---

## Usage

1. Open **Kerio Control VPN Client** from your desktop application menu (or run `kerio-vpn` from the terminal).
2. Enter your **Server Address**, **Username**, and **Password**.
3. Click **Connect** (approve the Polkit authentication prompt if requested).
4. Once connected, the system tray icon turns green and your VPN tunnel (`kvnet`) is active.

### Useful Verification Commands

Check service status:

```bash
systemctl status kerio-kvc
```

Check virtual tunnel interface and assigned IP:

```bash
ip addr show kvnet
```

---

## Uninstallation

To completely remove the application and purge all configuration files:

```bash
sudo apt purge -y kerio-control-vpnclient-allinone
sudo apt autoremove -y
```

---

## Compatibility & Notes

* **Supported OS:** Ubuntu (22.04 LTS, 24.04 LTS, and newer) and Debian-based `amd64` systems.
* **Server Compatibility:** Works with Kerio Control servers supporting **9.2.x / 9.3.x** VPN clients using standard username/password authentication (2FA is not supported by the 9.2.7 client core).
* **Subnet Note:** Ensure your local LAN/Wi-Fi subnet does not overlap with the remote Kerio Control internal subnet; otherwise, tunnel traffic will not route properly.
