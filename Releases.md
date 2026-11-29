# Releases

Every published package of the atglance CLI, in the repository under
[packages/](https://github.com/AtGlance-system/Atglance-CLI/tree/main/packages). Each release folder has a `SHA256SUMS` file.

Download one file:

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/<version>/<file>
```

Check every downloaded file of a release at once:

```bash
curl -fsSLO https://raw.githubusercontent.com/AtGlance-system/Atglance-CLI/main/packages/<version>/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

Install: [Install](Install). Going back: [Upgrade and downgrade](Upgrade-and-Downgrade#downgrade). What changed: [Changelog](Changelog).

## 2.2.0

Current release (2026-11-10). Application and system services in separate sections, `--type`.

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
