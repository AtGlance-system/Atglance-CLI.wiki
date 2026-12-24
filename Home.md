# AtGlance CLI

`atglance` shows the health of every service on a server and connects the server to the
[AtGlance Management Console](https://github.com/AtGlance-system/atGlance).

- **Health on its own:** which services run, how long they have been up, which ports they listen on, and whether
  they logged errors or warnings in the last 24 hours. No console, no account, no sudo.
- **With a console:** register the server, back up every service's configuration as a version, compare and
  restore versions safely, and run a daily check and sync.
- **Agent (from 3.0):** the server shows live in the console's **Agent Monitoring** (heartbeat, CPU, memory,
  disk, services, alerts) over one outbound encrypted WebSocket (WSS) connection. No inbound port is opened.

One static binary of about 3 MB, written in Go, for **Linux, Windows and macOS**. No Python, no libraries.
Without the agent it runs no daemon, opens no ports and uses no resources when it is not running.

**Current release: 3.1.0** (2026-11-30), for Management Console **3.0.0**. Every package is in the repository
under [packages/](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages), one folder per operating
system: [linux](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages/3.1.0/linux),
[windows](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages/3.1.0/windows),
[mac](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages/3.1.0/mac). Files and SHA-256:
[Releases](Releases). What changed: [Changelog](Changelog).

**Next: 4.0.0** (pre-release): a Windows installer (`atglance-setup`), `install.sh` for Linux and macOS, the
console URL at install time, a sandboxed agent service and Go 1.26.12. See [Install](Install#40-installers-pre-release)
and [Changelog](Changelog#400-pre-release-2026-12-24).

![atglance status: application and system services with state, uptime, ports and health](https://atglance.live/screenshots/cli/cli-status.png)

## Start here

1. [Install](Install): pick the package for your system, check its SHA-256, install.
2. Try it: `atglance status`, `atglance service nginx`, `atglance watch`.
3. [Connect the server to your console](Workflows#connect-a-new-server-to-the-console): `sudo atglance login`,
   `sudo atglance system register`, `sudo atglance sync`.
4. Optional: [a daily check and sync](Workflows#schedule-a-daily-check-and-sync) with a service account key.
5. Optional, with Management Console 3.0.0: [the agent](Agent) for live Agent Monitoring.

Already installed? The same commands update 1.x, 2.x and 3.0: [Upgrade and downgrade](Upgrade-and-Downgrade).

## Quick install

The same commands install a new host and update an existing one. The host keeps its login and system, so it
does not register again.

### Linux

```bash
# Debian, Ubuntu, Raspberry Pi OS (replace amd64 with arm64 or armhf if needed)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_amd64.deb
sudo apt install -y ./atglance_3.1.0_amd64.deb

# RHEL, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux 2023, openSUSE (replace x86_64 with aarch64 or armv7hl)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance-3.1.0-1.x86_64.rpm
sudo rpm -Uvh atglance-3.1.0-1.x86_64.rpm

# Any other Linux with systemd (replace amd64 with arm64 or arm if needed)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_linux_amd64.tar.gz
tar -xzf atglance_3.1.0_linux_amd64.tar.gz
sudo install -m 0755 atglance_3.1.0_linux_amd64/atglance /usr/local/bin/atglance

atglance version
```

The 32-bit ARM builds (`armhf`, `armv7hl`, `linux_arm`) run on ARMv6 and ARMv7: Raspberry Pi 1, Zero and Zero W
(`armv6l`) as well as Pi 2, 3, 4, 5 and Zero 2 W on a 32-bit OS.

Check the download before you install it:

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing      # each downloaded file: OK
```

### Windows

In an elevated PowerShell (Run as administrator). Use `windows_arm64` on Windows on ARM.

```powershell
Invoke-WebRequest -UseBasicParsing -OutFile atglance_3.1.0_windows_amd64.zip `
  https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/windows/atglance_3.1.0_windows_amd64.zip
(Get-FileHash .\atglance_3.1.0_windows_amd64.zip -Algorithm SHA256).Hash.ToLower()   # compare with windows/SHA256SUMS
Expand-Archive .\atglance_3.1.0_windows_amd64.zip -DestinationPath .\atglance-3.1.0
cd .\atglance-3.1.0
.\install.ps1          # to C:\Program Files\AtGlance, on the system PATH; -Agent also installs the agent service
```

Open a new terminal, then `atglance version`. Remove it with `.\uninstall.ps1`. `-Purge` also deletes the
atglance settings, state and logs (`config.json`, `state\`, `logs\`) in `C:\ProgramData\AtGlance`; every other
file there is kept, such as a Management Console installed in the same folder.

### macOS

Use `darwin_arm64` on Apple silicon and `darwin_amd64` on Intel. The binary is not signed or notarized, so
remove the quarantine flag before you run it.

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/mac/atglance_3.1.0_darwin_arm64.tar.gz
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/mac/SHA256SUMS
grep darwin_arm64 SHA256SUMS | shasum -a 256 -c
tar -xzf atglance_3.1.0_darwin_arm64.tar.gz
xattr -d com.apple.quarantine atglance_3.1.0_darwin_arm64/atglance 2>/dev/null
sudo install -m 0755 atglance_3.1.0_darwin_arm64/atglance /usr/local/bin/atglance
atglance version
```

On macOS the CLI is for the agent and the console commands; the health and backup commands need systemd
(Linux) or the Windows Service Control Manager.

Which package fits which system, and every checksum: [Install](Install).

## Live monitoring with the agent

With **Management Console 3.0.0** and Agent Monitoring turned on, install the agent on the registered server
(on Windows the same commands without `sudo`, in an elevated PowerShell):

```bash
sudo atglance agent install       # systemd, Windows service or launchd, starts at boot
sudo atglance agent start
sudo atglance agent status        # Service: running, Connection: connected
```

| Command | What it does |
|---|---|
| `atglance agent install` / `uninstall [--purge]` | Add or remove the agent service |
| `atglance agent start` / `stop` / `restart` | Control the agent service |
| `atglance agent status [-o json]` | Service, connection, collectors, and whether the console turned monitoring off |
| `atglance agent logs [-n 50] [-f]` | Print or follow the agent log |
| `atglance agent monitoring restart [--collector NAME \| --services system\|application\|all]` | Restart the collectors without restarting the agent |
| `atglance agent run` | Run the agent in the foreground (testing) |

Console setup and every OS: [Agent](Agent).

## Service accounts and the daily schedule

Scheduled runs use a **service account** key (`atgsa-...`), never your personal key:

```bash
sudo atglance system service-account set     # or, for a new server: sudo atglance system register --service-account
sudo atglance schedule enable                # daily check and sync: cron on Linux, Task Scheduler on Windows
sudo atglance schedule status
```

A service account works in a workspace, so the server must be in one (`sudo atglance system status` shows it).
Management Console 3.0.0 moves a server without a workspace to the service account's workspace when the account
has only one. Details: [Workflows](Workflows#schedule-a-daily-check-and-sync).

## Features

| Feature | What it does | Commands |
|---|---|---|
| Health | Every running or failed service: state, uptime, ports, health. Application services first, then system services. Exit code 3 when a service is Failed or Restarting. Linux (systemd) and Windows (Service Control Manager). | `status`, `watch` |
| Service detail | Type, unit file or program, main PID, restarts, ports, errors and warnings in the last 24 hours | `service <name>` |
| JSON | Every loaded service as JSON, with an optional log summary | `export`, `status -o json` |
| Registration | Log in with a personal key, then register; the server keeps its own key, root only | `login`, `whoami`, `logout`, `system ...` |
| Config backups | Every change to every unit file (on Windows: each service's configuration), versioned in the console; unchanged files skipped; offline queue | `sync`, `config backup`, `list`, `pull`, `diff` |
| Safe restore | Diff, confirm, copy of the live file, restart, rollback on failure, SSH lock-out guard | `config restore` |
| Health check | Settings, console, key, clock, system, systemd, journal, queue, key expiry, schedule | `check` (alias `doctor`) |
| Daily schedule | Check around 06:00 and sync at night, with a service account key: cron on Linux, Task Scheduler on Windows | `schedule enable` |
| Security log | Failed, successful and locked force actions, for organisation admins | `security events`, `lockouts` |
| Agent (3.0+) | Live heartbeat, metrics, services and app checks in the console's Agent Monitoring; outbound WSS, no open ports; Linux, Windows, macOS | `agent ...` |
| Monitoring controls (3.1+) | The console turns monitoring off per server or ignores single services; collectors restart on their own or on request | `agent monitoring restart`, `agent status` |
| Moves from 1.x | Settings imported, system id and key kept, old flags still work | automatic |

## What the console gives the CLI

The CLI talks to the console's REST API v1 through the API gateway on port **8002** (or the console's HTTPS
address). The agent connects out to the console over WSS.

| In the console | Used by the CLI for |
|---|---|
| **Settings > API keys**: personal API keys (`atgla-...`) | `atglance login` |
| **Service accounts** and their keys (`atgsa-...`) | Scheduled runs: `system register --service-account` or `system service-account set` |
| **Systems** | Every registered server, with id, name, tags, workspace and status |
| **Config backups** | Every version of every unit file, with SHA-256, author and type |
| **Workspaces** | `system register --workspace ID`; a service account works in its workspaces |
| **Activity log and security events** | `security events`, `security lockouts` |
| **Notifications** | Expiry notices for API and service account keys, from the daily `check --scheduled` |
| **Agent Monitoring** (console 3.0.0, premium) | The [agent](Agent): live metrics, monitoring off per server, ignored services, **Restart monitoring** |
| **Remote Tunnel** (console 3.0.0, premium) | Servers without a route to the console reach it on `127.0.0.1:8002` |

## Guides

| Page | Contents |
|---|---|
| [Install](Install) | Packages for Linux, Windows and macOS, checksums, install, register, remove |
| [Upgrade and downgrade](Upgrade-and-Downgrade) | From 1.x, 2.x or 3.0 to 3.1.0; back to 2.2.0, 2.1.0, 2.0.0 or 1.2; breaking changes |
| [Workflows](Workflows) | Connect a server, scripts and monitoring, backup and restore, schedule, switch console, agent |
| [Commands](Commands) | Every command and option, health states, exit codes, environment variables, 1.x flags |
| [Agent](Agent) | The agent and the console's Agent Monitoring on Linux, Windows and macOS |
| [Troubleshooting](Troubleshooting) | What `atglance check` says and how to fix it, common errors |
| [Releases](Releases) | Every published package with its size and SHA-256 |
| [Changelog](Changelog) | What changed in each release |

## Requirements

- **Linux** with systemd 230 or newer (kernel 3.2+), on x86_64, aarch64 or 32-bit ARM (ARMv6 and ARMv7). No
  Python or other packages.
- **Windows** Server 2019 or later, or Windows 10/11, on amd64 or arm64.
- **macOS** 13 or later, Intel or Apple silicon: the agent and the console commands.
- Root or sudo (on Windows an elevated prompt) for the console and agent commands. `status`, `service`, `export`
  and `watch` run without root.
- The host reaches your Management Console, usually on the CLI gateway port **8002**. Console 2.0+ has API v1.
  Service accounts, key checks and scheduled runs need console 2.1.2.
- For the agent: **Management Console 3.0.0** (images `atglance/ce-atglance-*:3.0.0`) with Agent Monitoring and
  a licence that includes it.
- FreeBSD is not supported.

Also online: [atglance.live/cli](https://atglance.live/cli), the [CLI reference](https://atglance.live/docs/cli)
and the [install guide](https://atglance.live/dashboard/install/cli/linux) (sign-in). Known problems:
[atglance.live/known-problems](https://atglance.live/known-problems).
