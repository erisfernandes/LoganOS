<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="marca/loganos-branco.svg"><img src="marca/loganos-preto.svg" width="96" alt="LoganOS"></picture></p>

# LoganOS

**English** · [Português](README.pt-BR.md) · [Español](README.es.md)

A home lab dashboard in a single Python file. Shortcuts to your services, a system monitor, disks with SMART health, security events, notifications, backups and small built-in apps (Notes, Links, Camera). No pip, no Docker, no database: only the Python standard library.

**[Live demo](https://erisfernandes.com/onecloud/)** with sample data.

<p align="center"><img src="imagens/inicio.png" alt="LoganOS"></p>

<p align="center"><img src="imagens/monitor.png" width="72%" alt="Monitor"> <img src="imagens/celular.png" width="24%" alt="LoganOS"></p>

<p align="center"><img src="imagens/entrada.png" width="48%" alt="Sign in"> <img src="imagens/ajustes.png" width="48%" alt="Settings"></p>

## Requirements

- Linux with systemd. Tested on **Debian 13 (x86_64)**. Debian 12, Ubuntu 24.04 and Raspberry Pi OS should work but are not tested yet.
- Python 3.11 or newer (already installed on those systems).
- Root access to install.

## Install

```sh
sudo mkdir -p /opt/loganos
sudo curl -fsSL -o /opt/loganos/loganos.py https://github.com/erisfernandes/LoganOS/releases/latest/download/loganos.py
sudo python3 /opt/loganos/loganos.py --instalar
```

Open `http://<server-ip>:8092` and create your account. The language follows your browser (English, Portuguese or Spanish) and can be changed in Settings.

## Update

From the page (Settings, Security, Versions) or in the terminal:

```sh
sudo python3 /opt/loganos/loganos.py --atualizar
```

The update downloads the latest release and installs it only if its SHA-256 matches the published `loganos.py.sha256`. If the new version does not start, the previous one comes back by itself.

## Verify a download

Every release is signed with [minisign](https://jedisct1.github.io/minisign/). The public key (id 407236916ABFC1EF) is:

```
RWTvwb9qkTZyQBKWsZ2B8t/Fbq7kBgZ9Feuvr66yYaP0Y6aqZhf9XcG6
```

With `loganos.py` and `loganos.py.minisig` from the release in the same folder:

```sh
minisign -Vm loganos.py -P RWTvwb9qkTZyQBKWsZ2B8t/Fbq7kBgZ9Feuvr66yYaP0Y6aqZhf9XcG6
```

The dashboard does the same check by itself before installing an update.

## Uninstall

```sh
sudo python3 /opt/loganos/loganos.py --desinstalar
```

It asks before removing anything, and asks again before deleting your data.

## Security

- Made for your **home network and Tailscale only**. Requests from public IP addresses are refused. Do not expose it to the internet.
- On the home network the page uses plain HTTP. For HTTPS, use Tailscale (`--https`).
- The dashboard itself runs as an unprivileged systemd `DynamicUser`, not as root.
- Three small helpers run as root, each with a fixed list of actions. Nothing typed on the page becomes part of a command:
  - `loganos-servicos`: reads the list of services, open ports and disks.
  - `loganos-ajudante`: reads disk health (SMART), system updates, versions, the Pi-hole summary and the HTTPS state.
  - `loganos-pedidos`: restarts a service that has failed, mounts and unmounts USB disks, runs the backup, updates LoganOS and the optional password vault. The request is only a file name, checked against fixed patterns.
- No telemetry. Outbound connections, all optional or on demand: speed test (Cloudflare), new versions (GitHub), ntfy.sh as a notification fallback, a DNS check (`www.google.com`), the pages you save in Links, the icon of each service you add as a shortcut, and the Internet Archive for new links (off by default). Links and shortcut icons never open the server's own loopback or link-local addresses.

## Support

Only through [GitHub issues](https://github.com/erisfernandes/LoganOS/issues), with no response time. Please include the version, the system and the exported log.

## License

[AGPL-3.0](LICENSE). © 2026 Eris Fernandes.
