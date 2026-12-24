# Releases

Every published package of the atglance CLI, in the repository under
[packages/](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages). Each release folder has a `SHA256SUMS` file. From 3.1.0 the files are in one
subfolder per operating system (`linux/`, `windows/`, `mac/`), each with its own `SHA256SUMS`; the release folder
also has a `SHA256SUMS` for all files (paths such as `linux/atglance_3.1.0_amd64.deb`).

Download one file:

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/<version>/<file>                 # 2.2.0 and older
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/<linux|windows|mac>/<file> # 3.1.0
```

Check the downloaded files of a release (details: [Install](Install#check-the-download)):

```bash
# Linux
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing

# macOS
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/mac/SHA256SUMS
grep darwin_arm64 SHA256SUMS | shasum -a 256 -c
```

```powershell
# Windows: compare with the line for the file in windows/SHA256SUMS
(Get-FileHash .\atglance_3.1.0_windows_amd64.zip -Algorithm SHA256).Hash.ToLower()
```

Install: [Install](Install). Going back: [Upgrade and downgrade](Upgrade-and-Downgrade#downgrade). What changed: [Changelog](Changelog).

## 4.0.0 (pre-release)

Built 2026-12-24, rebuilt 2026-12-25 from commit `bfa41c384a1f` with Go 1.26.12. Not released yet: the 25 files
are on the branch [`Version4.0.0-cli-packages`](https://github.com/AtGlance-system/Atglance-CLI/tree/Version4.0.0-cli-packages/packages/4.0.0), not on `main`, and the console's agent update still
offers 3.1.0. Linux `.deb`/`.rpm`/`.tar.gz` (with `install.sh`), macOS `.tar.gz` (with `install.sh`, not
signed), Windows `.zip`, plain `.exe` and the new `atglance-setup` installer (`amd64`, `arm64`, `386`). No MSI.
Files, purposes and SHA-256: [packages/4.0.0/README.md](https://github.com/AtGlance-system/Atglance-CLI/blob/Version4.0.0-cli-packages/packages/4.0.0/README.md).

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/Version4.0.0-cli-packages/packages/4.0.0/linux/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

## 3.1.0

Current release (2026-11-30). Linux, Windows and macOS; the agent for the console's Agent Monitoring (Management
Console 3.0.0), monitoring controls from the console, `.rpm` for 32-bit ARM. The 32-bit ARM builds run on ARMv6
and ARMv7 (Raspberry Pi 1 and Zero included). The macOS binaries are not signed: see [Install](Install#macos).
Security rebuild on 2026-12-01 (same version, built with Go 1.26.11): the files and SHA-256 values below are
those of the rebuilt packages; see [Changelog](Changelog#310-2026-11-30).

[Folder](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages/3.1.0) · [SHA256SUMS (all files)](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/SHA256SUMS) · [What each file is](https://github.com/AtGlance-system/Atglance-CLI/blob/main/packages/3.1.0/README.md)

### 3.1.0 Linux

[Folder](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages/3.1.0/linux) · [SHA256SUMS](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/SHA256SUMS)

| File | Size | SHA-256 |
|---|---|---|
| [`atglance-3.1.0-1.aarch64.rpm`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance-3.1.0-1.aarch64.rpm) | 2.8 MB | `e73313c29a6a3d960a641bc4b8159e2b7e485c7ca4e2a7c9e9a3410cc895af02` |
| [`atglance-3.1.0-1.armv7hl.rpm`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance-3.1.0-1.armv7hl.rpm) | 3.0 MB | `0182d0bf7531676af1a6ee56388e8d24bb74b613515b664e3b64bde8f8c96e0d` |
| [`atglance-3.1.0-1.x86_64.rpm`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance-3.1.0-1.x86_64.rpm) | 3.2 MB | `0d4d8cd5b70546d8450c1d759de1ef8e6ad1b2287fd433c4645979823ad53a7a` |
| [`atglance_3.1.0_amd64.deb`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_amd64.deb) | 3.2 MB | `6612537a46601a9969b1c4e2c75de714c8869792ff9bfb1051c327b4f06703fc` |
| [`atglance_3.1.0_arm64.deb`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_arm64.deb) | 2.8 MB | `a1ab21d2f9c7318bfffce8b21229e2385c81f40fe90d34791cf4197a92fbac2d` |
| [`atglance_3.1.0_armhf.deb`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_armhf.deb) | 3.0 MB | `cf061a263d1a0bc264f30ebcf3cf61284cae0a993570b59da67fcb21fe5f41e1` |
| [`atglance_3.1.0_linux_amd64.tar.gz`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_linux_amd64.tar.gz) | 3.5 MB | `d8584fab5d44fbf1b7d68833d08d250e67817f88b9fdf4eee6bdbd984ffac8bb` |
| [`atglance_3.1.0_linux_arm.tar.gz`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_linux_arm.tar.gz) | 3.3 MB | `a2d3d773500f6bf33532dc04a7f6b58922681804c2b0a6d2999721a2581f0ccc` |
| [`atglance_3.1.0_linux_arm64.tar.gz`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/linux/atglance_3.1.0_linux_arm64.tar.gz) | 3.1 MB | `c3cfad25c020d5beca7bd20a404751ac99e2941c27ed0d0af3f64c74adf0c63c` |

### 3.1.0 Windows

[Folder](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages/3.1.0/windows) · [SHA256SUMS](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/windows/SHA256SUMS)

| File | Size | SHA-256 |
|---|---|---|
| [`atglance_3.1.0_windows_amd64.zip`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/windows/atglance_3.1.0_windows_amd64.zip) | 3.6 MB | `9811efa27376c7950faa766e6fedaa968dda5dff695f581ef14805f4d593b861` |
| [`atglance_3.1.0_windows_arm64.zip`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/windows/atglance_3.1.0_windows_arm64.zip) | 3.2 MB | `ea8f9b247b6887f5e4d46c5ef8e1a7a99b92bd307bddf70c5d1e80ab69efef34` |

### 3.1.0 macOS

[Folder](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages/3.1.0/mac) · [SHA256SUMS](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/mac/SHA256SUMS)

| File | Size | SHA-256 |
|---|---|---|
| [`atglance_3.1.0_darwin_amd64.tar.gz`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/mac/atglance_3.1.0_darwin_amd64.tar.gz) | 3.5 MB | `0b5c5cc201aac5f42c3c1e9e1cf05a73d1a4df3104a01bf1ce5eba4cf81ccd08` |
| [`atglance_3.1.0_darwin_arm64.tar.gz`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/3.1.0/mac/atglance_3.1.0_darwin_arm64.tar.gz) | 3.2 MB | `5f49d73f5aba7bb7442e6fad0c5490acd28a965d05d8dd922a83fb2905cfa303` |

## 2.2.0

Application and system services in separate sections, `--type` (2026-11-10).

[Folder](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages/2.2.0) · [SHA256SUMS](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/SHA256SUMS)

| File | Size | SHA-256 |
|---|---|---|
| [`atglance-2.2.0-1.aarch64.rpm`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance-2.2.0-1.aarch64.rpm) | 2.3 MB | `9086d7d52263780ffa892c93e28c3ddcde5f30e1a774697d05796bb0af365e3e` |
| [`atglance-2.2.0-1.x86_64.rpm`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance-2.2.0-1.x86_64.rpm) | 2.6 MB | `5897f84d2045a7619f00f6e9bf341e26b3b9283f50fd0ddbf6b1674bf87de6e2` |
| [`atglance_2.2.0_amd64.deb`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_amd64.deb) | 2.6 MB | `aa859c7ae424e771f03f11d63420dcfc38f82453cbfea0a448c6557b010fdee8` |
| [`atglance_2.2.0_arm64.deb`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_arm64.deb) | 2.3 MB | `3bdff4f17836826eec027abc86559394e162dc58bacd25f0b265d7b2acd4b09e` |
| [`atglance_2.2.0_armhf.deb`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_armhf.deb) | 2.3 MB | `469a4c5d634cdaa0d2a95296f053bb081d0751b846d2f62294fc8fbafc2a0237` |
| [`atglance_2.2.0_linux_amd64.tar.gz`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_linux_amd64.tar.gz) | 2.8 MB | `023f87f3dd73988a792175c2508f5102f03685cb5285659df1d83646e7d14330` |
| [`atglance_2.2.0_linux_arm64.tar.gz`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_linux_arm64.tar.gz) | 2.6 MB | `addc6e3c0fa1ea5cda4d43ed5206f73b7c9774f8e68baac061e3727b8cfa6d55` |
| [`atglance_2.2.0_linux_armhf.tar.gz`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.2.0/atglance_2.2.0_linux_armhf.tar.gz) | 2.6 MB | `24be99cc44992ccf40875e2f29caaf98734e925f3c60073dbe909f0cd1ae2efb` |

## 2.1.0

Only the ARM Debian packages (arm64, armhf) are published. On other systems use 2.2.0 or 2.0.0.

[Folder](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages/2.1.0) · [SHA256SUMS](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.1.0/SHA256SUMS)

| File | Size | SHA-256 |
|---|---|---|
| [`atglance_2.1.0_arm64.deb`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.1.0/atglance_2.1.0_arm64.deb) | 2.3 MB | `dcb3315cddc4054b10a41d9768f22616dd56526f31f331388787ca26499510fd` |
| [`atglance_2.1.0_armhf.deb`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.1.0/atglance_2.1.0_armhf.deb) | 2.3 MB | `0020e67bd28286886f987d153a4f7a00ccaa48f82d76902c54ca34097688446d` |

## 2.0.0

Rewrite in Go (2026-10-21): one static binary, `.deb`, `.rpm` and `.tar.gz`.

[Folder](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages/2.0.0) · [SHA256SUMS](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.0.0/SHA256SUMS)

| File | Size | SHA-256 |
|---|---|---|
| [`atglance-2.0.0-1.aarch64.rpm`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.0.0/atglance-2.0.0-1.aarch64.rpm) | 2.3 MB | `282f18262c2f696e6b527143c03fb63c4431e7d8775c3167bd02ed41a8f9260c` |
| [`atglance-2.0.0-1.x86_64.rpm`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.0.0/atglance-2.0.0-1.x86_64.rpm) | 2.6 MB | `510c93af887b0d4f84fff07d28ef07a0f74cf6358b027ad699cac48d8aab1654` |
| [`atglance_2.0.0_amd64.deb`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.0.0/atglance_2.0.0_amd64.deb) | 2.6 MB | `66f70e6a4a55b0bb35fb44ad7c425408f1299895eac062a42466cc2ab73d7abc` |
| [`atglance_2.0.0_arm64.deb`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.0.0/atglance_2.0.0_arm64.deb) | 2.3 MB | `2a819d16acc2b85884b2729b6c08ac86d91e67d0960c87613229c187c5636527` |
| [`atglance_2.0.0_armhf.deb`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.0.0/atglance_2.0.0_armhf.deb) | 2.3 MB | `ae687f5c6befdac04368900ad27258edc2468883a98f2469e846427b93d28f76` |
| [`atglance_2.0.0_linux_amd64.tar.gz`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.0.0/atglance_2.0.0_linux_amd64.tar.gz) | 2.8 MB | `fbff23cf0817aa4e6a45e3dfaec669038186b55669895fe90985bc7346ad1405` |
| [`atglance_2.0.0_linux_arm64.tar.gz`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.0.0/atglance_2.0.0_linux_arm64.tar.gz) | 2.5 MB | `5f2380fada4a53e708c688f1b27606c53b6afbc61b2da008465fabae42a93ee1` |
| [`atglance_2.0.0_linux_armhf.tar.gz`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/2.0.0/atglance_2.0.0_linux_armhf.tar.gz) | 2.6 MB | `ca693be2d6b5b8d4b02f3d0e36d0ae20d597fc3b0165c7841806c3b0ebb93e4b` |

## 1.2

Legacy Python CLI: one `.deb` for Debian and Ubuntu, needs Python 3.8+.

[Folder](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages/1.2) · [SHA256SUMS](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/1.2/SHA256SUMS)

| File | Size | SHA-256 |
|---|---|---|
| [`atglance_1.2.deb`](https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/1.2/atglance_1.2.deb) | 31 KB | `953239ece00e192178f8f0ea7337d0442052e1cbf0435a5d5107e734d6a1e5ca` |
