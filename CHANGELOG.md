# Changelog

## 1.119.1 (2026-12-19)

Brings everything since 1.112.5 in a single update.

- **Monitor redesigned**: each card shows the average, peak and limit of the period under its title, with a blue chart and no value axis. Network and Internet show two columns (current speed and the period total). Gaps with no reading are a striped band over the chart, with a single legend for the section.
- **App Store** in Services, in its own window, by category, with 20 apps. Apps that cannot run on the machine are dimmed; installed ones carry an Installed tag.
- **Hardware card** in the Monitor: disks, memory, processor, network, USB, Bluetooth and video, with a notice when something is wrong.
- **Cameras**: all cameras side by side, direction arrows over the image for cameras that pan, a video path after the IP for cameras that use other addresses, and the Live tag over the image with the camera list and buttons aligned below it.
- **Services**: a service that keeps restarting now counts as failed and sends a notice with the last line of its log. Apps in containers with a memory limit can be updated from the page and keep the limit.
- **Going back a version**: `python3 loganos.py --voltar-versao` returns to the version installed before the last update, and running it again moves forward. Manual updates (copying the file and running `--instalar`) now also keep the previous version.
- **Power cuts**: shutting down for a power cut no longer waits behind a backup, nothing updates during a restore, and a restart waits for a backup that is arriving.
- See [docs/decisions/0001-single-file.md](docs/decisions/0001-single-file.md) for why LoganOS ships as a single file.

## 1.112.5 (2026-12-14)

Brings everything since 1.109.1 in a single update.

- **Shortcuts** in a compact list: groups side by side in columns on the computer, up to 5 shortcuts in view with scrolling, icon-only Add and Edit buttons, Add group in the grid.
- **Phones**: the header stays at the top and the tabs move to a floating bar at the bottom, kept in view while scrolling, also in the iPhone home screen app. Pull to refresh is firmer and no longer moves the page.
- **Camera motion on its own topic**: motion notices from registered xiaofang-free cameras go to a separate notification topic.
- Home screen icon and favicon with the LoganOS logo: white with HTTPS, gray without.
- Server summary without lines between the gauges; smaller tab titles.

## 1.109.1 (2026-12-13)

- **New light theme**, in the same design as the dark one: light gray background, white cards, near-black text, solid blue main buttons with white text, white secondary and icon buttons with a soft shadow, and blue only for actions and icons.
- **Server summary**: the icon uses the text color and the ring shows the level in green, orange or red.
- **iPhone home screen app**: no more blur at the top. The pull-to-refresh wheel only exists during the gesture, and the floating notice shows at the bottom in the app.

## 1.108.1 (2026-12-12)

Brings everything since 1.102.2 in a single update.

- **Server summary**: each card shows its usage in a ring around the icon, with colors by level and an (i) for details.
- **Settings**: Appearance in a single card (title, theme and language); the title saves by itself; choice lists and tips in a single style.
- **Change password** for locked notes and locked Links collections, from the page. Old backups still open with the old password.
- **Automatic update notice**: a notification when the automatic system update installs packages (Notifications, Updates type).
- **HTTPS on the home network** listens only on the home network address, so it no longer takes the port of `tailscale serve`, and refuses to start on a port already in use.
- **One update at a time**: LoganOS waits for app updates, and apps wait for LoganOS.
- Camera: edit the connection of a camera. Backup: delete an old backup.
- Stronger red for problems, white number on the notification badge, the (i) tips always fit on the screen, the tab icon shows the logo (yellow without HTTPS).
- Text is truly centered in buttons, period choices and the title; the summary numbers stay white and only the ring shows the level.
- Phones: fixes in the services table and in the home screen app on iPhone (no blur at the top).

## 1.102.2 (2026-12-12)

Brings everything since 1.99.9 in a single update.

- **New dark theme**: near-black background, gray cards and blue only for actions. Solid blue main buttons, gray secondary and icon buttons, blue switches. The light theme is unchanged.
- The LoganOS logo is white in the dark theme and appears next to the title at the top of the page. The footer no longer shows the version number (it stays in Security, Versions).
- **Camera**: cameras that ask for a username and password on the video stream are supported, and the camera settings open the camera's own page. The stream source with the password is kept after the server restarts.
- **Notices**: a "N program crashes today" notice when three or more crashes happen in a day.

## 1.99.9 (2026-12-04)

Brings everything since 1.83.0 in a single update.

- **Security fixes**: the root helpers no longer follow symbolic links inside a disk and refuse system mount points; login attempts are counted before the password check; Links and shortcut icons never open the server's own loopback or link-local addresses; S3 requests cannot be replayed; uploads in progress reserve their disk space; the notification topic no longer answers other sites.
- **Settings, Network**: automatic or fixed address, mask, router, DNS and device name, for NetworkManager, systemd-networkd or ifupdown. After applying, confirm at the new address within 3 minutes, or the server goes back to the previous setting by itself.
- **Settings, Access**: HTTPS on the home network (port 8443, certificate made by the server), with a button to download the certificate and how to trust it on Windows and iPhone; trusted reverse proxies.
- **Backup**: optional encryption with a password (`--decifrar-backup` to open a file by hand); received backups can go to a disk; a network folder (NFS or SMB) can be the destination of the folder copy; a first-steps dialog after the account is created.
- **Updates**: Update button for apps in containers (compose and docker run), with an automatic schedule for apps, Vaultwarden (backup first) and the system (apt); optional notice of a new LoganOS version; a data version check after updating.
- **Power**: power outage by a UPS with USB (NUT) or a watched outlet, with shutdown and Wake-on-LAN.
- **Disks**: HDD standby after 10 minutes without use; create and remove Samba shares from the page.
- New **Onix** system app: Markdown notes compatible with Obsidian, with git.
- **Tasks**: calendar feed (.ics) for the tasks marked to show in the calendar; "every N days" counts from the day it was done.
- Shortcuts show the logo of each installed service; system apps have their own icons; the LoganOS logo is the default icon. A search box in Settings.
- Terminal commands in English and Spanish.
- Fixes: two root jobs writing the same file at the same time; fixed columns in the service and version tables; no sideways scrolling in Tasks on phones; reads work on machines without LEDs or common system programs.

## 1.83.0 (2026-11-25)

Brings everything since 1.69.1 in a single update.

- New **Tasks** system app: lists, groups, steps, due dates, My Day, starred and archived lists, trash, swipe gestures on phones and pull to refresh. It can be added to the iPhone home screen as its own app. Optional terminal access with `--tarefas`, or over SSH with a key restricted to that command (`--tarefas-ssh`).
- **Backup**: prepare a USB stick as the backup destination from the page (password required); **folder copy**, which copies chosen folders (photos, documents) to another disk after each backup with rsync, into `loganos-copias` on that disk. Nothing is ever deleted from the copy, and only folders under `/mnt` or `/media` on a disk other than the system disk and the destination are accepted.
- **Settings, Terminal commands**: Debian shortcuts and commands by topic, each with what it does, a search box and a copy button. Only in Portuguese for now; the translation will come in a later version.
- Read-only display key and `/api/visor` endpoint for small status screens.
- Optional switch to delete unused Docker images (in Security, Versions; off by default).
- System apps show an icon per app, with icon buttons for export, import and uninstall.
- The Vault backup option appears when the Vaultwarden folder is readable only by root.
- Layout fixes on phones and in Settings.

## 1.69.1 (2026-11-18)

- Fix: on machines with the LoganOS backup configured, the 1.69.0 migration started the dashboard with an empty data folder (the data stayed untouched in the old folder). Running `--instalar` of 1.69.1 moves the data and fixes it. The backup state now lives in `/var/lib/loganos-backup`.

## 1.69.0 (2026-11-18)

- Everything LoganOS creates on the system is now named `loganos`: `loganos.service`, the `loganos-*` helpers and the data folder `/var/lib/private/loganos`. Installations from earlier versions are migrated by `--instalar`, keeping the account, the data and the port.
- Recommended location is now `/opt/loganos/loganos.py`. Any folder outside `/root`, `/home` and `/tmp` works.
- Fix: `--desinstalar` stopped early on machines without Tailscale.
- Downloaded files are named `loganos-*`.

## 1.68.2 (2026-11-18)

- Fix: the Links app could not read the title and icon of a pasted page since 1.66.0.

## 1.68.1 (2026-11-18)

- Releases are signed with minisign (key 407236916ABFC1EF). From this version on, updates are installed only when the signature matches. Verify by hand with `minisign -Vm loganos.py -P RWTvwb9qkTZyQBKWsZ2B8t/Fbq7kBgZ9Feuvr66yYaP0Y6aqZhf9XcG6`.
- Decimal values from the server (like backup sizes) follow the page language.
- Missing translation of "Method not allowed".

## 1.67.0 (2026-11-18)

First public release.

- Requests from public IP addresses are refused; the dashboard is for the home network and Tailscale.
- Updates from the latest GitHub release, installed only when the published SHA-256 matches.
- `--desinstalar` removes LoganOS and, after a second confirmation, its data.
- `--instalar` asks for the port on a new machine.
- Notifications are sent in the language chosen on the page.
- Podman is used when Docker is not installed.
- Missing English and Spanish translations of the page completed.
- Logo on the sign-in page and an About section with the author and license.

Versions before 1.67.0 were developed privately.
