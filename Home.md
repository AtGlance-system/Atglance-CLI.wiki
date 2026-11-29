# AtGlance CLI

`atglance` runs on each Linux server. It shows the health of every systemd service and connects the server to
the [AtGlance Management Console](https://github.com/AtGlance-system/atGlance).

- **Health on its own:** which services run, how long they have been up, which ports they listen on, and whether
  they logged errors or warnings in the last 24 hours. No console, no account, no sudo.
- **With a console:** register the server, back up every service's unit file as a version, compare and restore
  versions safely, and run a daily check and sync.
- **From 3.0:** an agent for the console's live Agent Monitoring, on Linux, Windows Server and macOS.

One static binary of about 3 MB, written in Go. No Python, no libraries, no daemon, no open ports.

**Current release: 2.2.0** (2026-11-10). Every package is in the repository under
[packages/](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages): see [Releases](Releases).

![atglance status: application and system services with state, uptime, ports and health](https://atglance.live/screenshots/cli/cli-status.png)

## Start here

1. [Install](Install): pick the package for your system, check its SHA-256, install.
2. Try it: `atglance status`, `atglance service nginx`, `atglance watch`.
3. [Connect the server to your console](Workflows#connect-a-new-server-to-the-console): `sudo atglance login`,
   `sudo atglance system register`, `sudo atglance sync`.
4. Optional: [a daily check and sync](Workflows#schedule-a-daily-check-and-sync) with a service account key.

## Quick install

```bash
# Debian, Ubuntu, Raspberry Pi OS (replace amd64 with arm64 or armhf if needed)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_amd64.deb
sudo apt install -y ./atglance_2.2.0_amd64.deb

# RHEL, Rocky, AlmaLinux, CentOS Stream, Fedora, Amazon Linux 2023, openSUSE (replace x86_64 with aarch64 if needed)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance-2.2.0-1.x86_64.rpm
sudo dnf install -y ./atglance-2.2.0-1.x86_64.rpm

# Any other Linux with systemd (replace amd64 with arm64 or armhf if needed)
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_linux_amd64.tar.gz
tar -xzf atglance_2.2.0_linux_amd64.tar.gz
sudo install -m 0755 atglance_2.2.0_linux_amd64/atglance /usr/local/bin/atglance

atglance version
```

## Features

| Feature | What it does | Commands |
|---|---|---|
| Health | Every running or failed service: state, uptime, ports, health. Application services first, then system services. Exit code 3 when a service is Failed or Restarting. | `status`, `watch` |
| Service detail | Type, unit file, main PID, restarts, ports, errors and warnings in the last 24 hours | `service <name>` |
| JSON | Every loaded service as JSON, with an optional log summary | `export`, `status -o json` |
| Registration | Log in with a personal key, then register; the server keeps its own key, root only | `login`, `whoami`, `logout`, `system ...` |
| Config backups | Every change to every unit file, versioned in the console; unchanged files skipped; offline queue | `sync`, `config backup`, `list`, `pull`, `diff` |
| Safe restore | Diff, confirm, copy of the live file, restart, rollback on failure, SSH lock-out guard | `config restore` |
| Health check | Settings, console, key, clock, system, systemd, journal, queue, key expiry, schedule | `check` (alias `doctor`) |
| Daily schedule | Check around 06:00 and sync at night from cron, with a service account key | `schedule enable` |
| Security log | Failed, successful and locked force actions, for organisation admins | `security events`, `lockouts` |
| Agent (3.0) | Live monitoring through one outbound connection to the console | `agent install`, `start`, `status` |
| Moves from 1.x | Settings imported, system id and key kept, old flags still work | automatic |

## What the console gives the CLI

The CLI talks to the console's REST API v1 through the API gateway on port **8002** (or the console's HTTPS address).

| In the console | Used by the CLI for |
|---|---|
| **Settings > API keys**: personal API keys (`atgla-...`) | `atglance login` |
| **Service accounts** and their keys (`atgsa-...`) | Scheduled runs: `system register --service-account` or `system service-account set` |
| **Systems** | Every registered server, with id, name, tags, workspace and status |
| **Config backups** | Every version of every unit file, with SHA-256, author and type |
| **Workspaces** | `system register --workspace ID` |
| **Activity log and security events** | `security events`, `security lockouts` |
| **Notifications** | Expiry notices for API and service account keys, from the daily `check --scheduled` |
| **Agent Monitoring** (console 3.0, premium) | The [agent](Agent) |
| **Remote Tunnel** (console 3.0, premium) | Servers without a route to the console reach it on `127.0.0.1:8002` |

## Guides

| Page | Contents |
|---|---|
| [Install](Install) | Which package, install per system, checksums, register, remove |
| [Upgrade and downgrade](Upgrade-and-Downgrade) | To 2.2.0 from 1.x, 2.0 or 2.1; back to 2.1.0, 2.0.0 or 1.2; breaking changes; 1.2 vs 2.x |
| [Workflows](Workflows) | Connect a server, scripts and monitoring, backup and restore, schedule, switch console |
| [Commands](Commands) | Every command and option, health states, exit codes, environment variables, 1.x flags |
| [Agent](Agent) | The 3.0 agent and the console's Agent Monitoring |
| [Troubleshooting](Troubleshooting) | What `atglance check` says and how to fix it, common errors |
| [Releases](Releases) | Every published package with its SHA-256 |
| [Changelog](Changelog) | What changed in each release |

## Requirements

- Linux with systemd 230 or newer (kernel 3.2+). No Python or other packages.
- Root or sudo for the console commands. `status`, `service`, `export` and `watch` run without root.
- The host reaches your Management Console, usually on the CLI gateway port **8002**. Console 2.0+ has API v1.
  Service accounts, key checks and scheduled runs need console 2.1.2.
- macOS, Windows and FreeBSD are not supported by 2.2.0.

Also online: [atglance.live/cli](https://atglance.live/cli), the [CLI reference](https://atglance.live/docs/cli)
and the [install guide](https://atglance.live/dashboard/install/cli/linux) (sign-in). Known problems:
[atglance.live/known-problems](https://atglance.live/known-problems).
