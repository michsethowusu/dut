# Changelog

## v1.0.2 — 2026-12-08

- Track USB connections too: miFi/hotspot sticks and USB modems (e.g. `enx…`, `usb0`,
  `wwan0`, `ppp0`) are now detected by their hardware-backed `/sys/class/net` device,
  not a name prefix, and new USB links are auto-added to vnStat (`AlwaysAddNewInterfaces`)
- The window footer warns when a physical interface is connected but vnStat isn't counting it

## v1.0.1 — 2026-10-31

- Apps tab: when per-app tracking is off, the hint now gives the `systemctl` command to turn it on (it used to point at a script that no longer exists)
- Repo: the `.deb` is now the only install method; removed `install.sh`, `install-app-tracking.sh` and `uninstall.sh`

## v1.0.0 — 2026-10-31

First release.

- Top-bar indicator showing today's usage against your daily cap, with a warning icon near the limit
- Daily cap and monthly plan (any reset day) with progress bars, data left, daily average,
  projection and safe daily budget
- Desktop notifications at a configurable warning level and at 100%
- Per-app usage (today / this cycle) from a NetHogs-based background service
- Last 7 days of history and live download/upload speed
- Counts only real connections (Wi-Fi, Ethernet, mobile, USB tethering); ignores Docker and other virtual interfaces
- Starts at login, hidden in the top bar; single instance
- `.deb` package for Ubuntu/Debian
