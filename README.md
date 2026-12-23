# hapd

[中文](README_CN.md) | English

[![validate](https://github.com/lql341/hapd/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/lql341/hapd/actions/workflows/validate.yml)
[![release](https://img.shields.io/github/v/tag/lql341/hapd?label=release&color=blue)](https://github.com/lql341/hapd/releases) · [CHANGELOG.md](CHANGELOG.md)

**Sign, install and debug HarmonyOS HAP packages from Linux — no DevEco Studio, no Windows, no macOS.**

`hapd` is a single-file, dependency-free Python CLI that wraps the official
HarmonyOS Command Line Tools (`hdc` + `hap-sign-tool`) into one non-interactive
interface. It exists because Huawei ships no DevEco Studio for Linux, and driving
`hdc` / `hap-sign-tool` by hand is a minefield of certificate-chain ordering,
profile/bundle matching and opaque error codes.

> How HarmonyOS signing actually works: [docs/harmonyos-signing.md](docs/harmonyos-signing.md)

---

## Features

- **One-command deploy** — `hapd deploy app.hap` signs, installs and launches.
- **Any HAP, not just yours** — `--rename-bundle` rewrites `app.bundleName` inside
  the package so a downloaded HAP can be signed with *your* profile.
- **Permission fixing** — `--strip-unsupported` drops permissions the profile does
  not grant, which is the cure for install error `9568289`.
- **Shared packages (HSP)** — pass several packages at once; `hapd` installs the
  shared bundles first with `hdc install -s`, then the entry HAP.
- **Automatic certificate-chain repair** — AppGallery Connect ships the chain
  root-first; `hap-sign-tool` wants leaf-first. Handled transparently.
- **Preflight checks** — `hapd doctor` verifies toolchain, Java, signing material,
  profile expiry, and whether the connected device's UDID is in the profile.
- **Agent friendly** — every command accepts `--json`, `--dry-run`, and returns
  documented exit codes. No prompts, no colours, no TTY assumptions.
- **Error-code translation** — `hapd explain 9568257` tells you what happened.

## Prerequisites

| Requirement | Notes |
|---|---|
| Linux x86_64 | glibc ≥ 2.28 (Debian 11+, Ubuntu 20.04+) |
| **HarmonyOS Command Line Tools** | The only non-obvious download. Brings `hdc`, `hap-sign-tool.jar`, and the SDK. Requires a (free) Huawei developer account. |
| JDK 17 or 21 | CLT 26.x recommends JDK 21; older releases want 17. Used only to run `hap-sign-tool.jar`. |
| Python 3.8+ | Standard library only. |
| `openssl`, `keytool` | For certificate-chain ordering and keystore inspection. |
| Huawei developer account | Free. Needed once, to obtain a **debug certificate** and a **debug profile** from AppGallery Connect. |
| HarmonyOS device | With *Developer options → Wireless debugging* (or USB). |

### Step 1 — install the Command Line Tools (the only awkward part)

`hapd` is a thin wrapper; `hdc` and `hap-sign-tool.jar` come from Huawei's
**Command Line Tools**. They are not packaged for any distro, so install them by
hand, once:

```bash
# 1. download commandline-tools-linux-x64-<version>.zip  (~2.3 GB)
#    https://developer.huawei.com/consumer/cn/download/  -> "Command Line Tools" -> Linux-x64
#    (a free Huawei developer account is required)
# 2. unpack into a versioned directory
mkdir -p ~/opt/apps/harmonyos
unzip commandline-tools-linux-x64-<version>.zip -d ~/opt/apps/harmonyos/<version>
# 3. install the one dependency it needs
sudo apt install unzip openssl openjdk-21-jdk-headless
# 4. check
~/opt/apps/harmonyos/<version>/command-line-tools/sdk/default/openharmony/toolchains/hdc -v
```

Match the version to your device: **CLT 26.0.0.x ↔ HarmonyOS 7.0 / API 26 /
JDK 21**, CLT 5.x ↔ HarmonyOS 5.x / JDK 17. `hapd` auto-discovers
`~/opt/apps/harmonyos/*/command-line-tools` (newest first); override with
`HAPD_TOOLCHAIN` or `COMMANDLINE_TOOL_DIR`.

**Full guide — download, JDK matrix, PATH/module setup, shrinking the 7 GB
install to 108 MB, and a login-free mirror fallback:
[docs/command-line-tools.md](docs/command-line-tools.md).**

### Step 2 — get signing material (once)

A HAP must be signed with a certificate the device trusts. Community/OpenHarmony
certificates are **rejected by commercial HarmonyOS devices** (`9568257`), so you
need AppGallery Connect material:

1. `HAPD_P12_PWD='<pw>' hapd keygen --name my-key -o signing`
   (creates `signing/my-key.p12` and `signing/my-key.csr`; plain `keytool` works too)
2. In AGC: register the bundle name (APP ID) → upload `my-key.csr` to get a
   **debug certificate** `.cer` → register the device UDID → create a **debug
   profile** `.p7b` bound to that certificate and device.
3. Put `*.cer` and `*.p7b` next to the `.p12` in `./signing/`.

Full walkthrough with screenshots-level detail: [docs/harmonyos-signing.md](docs/harmonyos-signing.md).

## Install

`hapd` ships as an [Environment Modules](https://modules.readthedocs.io/) package,
which keeps it out of your shell rc files and lets you pin or roll back versions.

```bash
git clone https://github.com/lql341/hapd.git ~/work/hapd
cd ~/work/hapd
./install.sh                       # -> $MODULEFILES_DIR/hapd/<version>
module load hapd
hapd --version
```

`install.sh` options:

| Option | Effect |
|---|---|
| `--module-dir DIR` | Write the modulefile to `DIR/hapd/<version>` (default `$MODULEFILES_DIR` or `~/opt/modulefiles`) |
| `--no-link` | Skip the convenience symlink in `~/.local/bin` |

If your `MODULEPATH` does not include the module directory yet, add it once in your
module init file (`module use ~/opt/modulefiles`) — **do not** export hapd's
variables from `.bashrc`.

No module system? A symlink is enough:

```bash
ln -s "$PWD/hapd" ~/.local/bin/hapd
```

### Signing material via the module overlay

`install.sh` creates `hapd.local.tcl` next to the script (git-ignored). The
generated modulefile sources it on `module load`, so keys never touch your shell
rc and never enter the repository:

```tcl
# hapd.local.tcl
setenv HAPD_P12      /path/to/my-key.p12
setenv HAPD_CERT     /path/to/my-debug.cer
setenv HAPD_PROFILE  /path/to/my-debug.p7b
setenv HAPD_P12_PWD  <keystore password>
setenv HAPD_ALIAS    my-key
```

After that, `hapd doctor` and `hapd deploy` need no arguments or environment setup.


## Quick start

```bash
module load hapd

# 1. Is everything in place?
hapd doctor

# 2. Connect the phone (wireless debugging shows "ip:port")
hapd connect 192.168.1.63:32907
hapd udid                    # paste this into AGC when registering the device

# 3. Sign + install + launch
hapd deploy app-unsigned.hap

# 4. Follow logs
hapd log --filter myapp
```

## Commands

| Command | Purpose |
|---|---|
| `hapd doctor` | Check toolchain, Java, signing material, profile validity, device/UDID match. |
| `hapd devices` | List connected devices. |
| `hapd connect <ip:port>` | Wireless connect (`hdc tconn`). |
| `hapd udid` | Print the device UDID (needed for AGC). |
| `hapd info <hap>` | Inspect bundle name, version, API levels, permissions, abilities (`--verify` runs `verify-app`). |
| `hapd profiles` | List local profiles: bundle name, expiry, device count. |
| `hapd sign <hap...>` | Sign one or more packages. |
| `hapd install <hap...>` | Install one or more packages (add `--sign` to sign first, `--uninstall` to replace, `--replace` to recover from `9568332`). |
| `hapd uninstall <bundle>` | Remove a bundle (`--hap` reads the name from a package). |
| `hapd keygen` | Create a `.p12` + `.csr` for AppGallery Connect. |
| `hapd renew` | Compare new signing material with the current one before the certificate expires. |
| `hapd screenshot` | Grab a device screenshot (`-o file`). |
| `hapd push <local> <remote>` | Push a file to the device. |
| `hapd pull <remote> [local]` | Pull a file from the device. |
| `hapd run <bundle>` | Start an ability (`--hap` reads `mainElement` from the package). |
| `hapd log [--filter X]` | Stream `hilog`. |
| `hapd deploy <hap...>` | sign → install → run (`--auto-fix` retries on `9568332` / `9568289`). |
| `hapd update <url|path>` | Download a build, then deploy. |
| `hapd explain <code>` | Decode a device error code (works without the Command Line Tools). |

Global flags: `--json`, `--dry-run`, `--version`.

### Signing material resolution

Module overlay → explicit flag → environment → `./signing/` (newest file wins):

| Value | Flag | Env |
|---|---|---|
| Keystore | `--p12` | `HAPD_P12` |
| Certificate | `--cert` | `HAPD_CERT` |
| Profile | `--profile` | `HAPD_PROFILE` |
| Keystore password | `--password` | `HAPD_P12_PWD` |
| Key alias | `--alias` | `HAPD_ALIAS` |
| Material directory | `--signing-dir` | — |

## Apps that use shared packages (HSP)

An app built with a dynamic shared package ships more than one file: an entry HAP
plus one or more `.hsp`. The HSP must be installed **first** and with `-s`, or the
entry module fails to resolve its dependency. Hand `hapd` everything at once and
the ordering is automatic:

```bash
hapd deploy entry-default-unsigned.hap libshared-default-unsigned.hsp
```

```
[dry-run] sign entry-default-unsigned.hap -> entry-default-signed.hap
[dry-run] sign libshared-default-unsigned.hsp -> libshared-default-signed.hap
[dry-run] hdc install -r -s libshared-default-signed.hsp     # shared bundle first
[dry-run] hdc install -r entry-default-signed.hap
[dry-run] hdc shell aa start -a EntryAbility -b com.example.app -m entry
```

Every package is signed with the same profile, so all of them must share the
app's `bundleName` — which is how HarmonyOS packages HSPs anyway. Use `--dry-run`
to confirm the order before touching a device.

If you only have an `.app` archive, unpack it first (`app_unpacking_tool.jar`
from `toolchains/lib/`) and pass the resulting HAP/HSP files.

## Signing a HAP that is not yours

A downloaded HAP is signed for someone else's profile, or not signed at all.
Two things can be adjusted locally:

```bash
# the profile grants fewer permissions than the HAP asks for (9568289)
hapd sign downloaded.hap -o mine.hap --profile my.p7b --strip-unsupported
```

`--strip-unsupported` drops only `system_basic` / `system_core` permissions your
profile does not grant. Normal-level permissions (`INTERNET`, `CAMERA`, …) are
left alone — removing them yields a package that installs and then cannot work.

**Changing the bundle name only works for packages whose bytecode does not embed
it.** ArkTS compiled for API 12+ stores module records as
`@bundle:<bundleName>/<module>/…` inside `ets/*.abc`, so rewriting `module.json`
makes the runtime fail with *Cannot find module … which is application Entry
Point*. `hapd` detects this and refuses:

```
hapd: cannot rename the bundle of this package:
    compiled bytecode references ['com.follow.clash'] (normalized OHM URLs);
    renaming module.json cannot change that
```

Options in that case:

1. **Ask AGC for a profile with the original bundle name** — no rename needed.
   This is the clean path and what you should try first.
2. **Rebuild the app** with your bundle name in `AppScope/app.json5`, then sign
   the freshly built HAP (its bytecode already carries the new name).

> Respect the licence of the app you are re-signing.

## Using it from an agent

`hapd` is designed to be driven by an LLM agent or a CI job. See
[AGENTS.md](AGENTS.md) for the full contract. In short:

```bash
export HAPD_P12_PWD=...      # never pass secrets on the command line in CI
hapd --json doctor           # -> {"ok": true, "checks": [...]}
hapd --json info app.hap     # -> bundle_name, version, permissions ...
hapd --dry-run deploy app.hap
hapd --json deploy app.hap   # -> {"out": ..., "bundle": ...}
```

Exit codes: `0` success, `1` doctor found problems, `2` usage/problem with the
inputs, `3` missing dependency, `4` signing or verification failed,
`5` install failed, `6` launch failed.

## Troubleshooting

| Error | Meaning | Fix |
|---|---|---|
| `9568257` fail to verify pkcs7 file | Chain does not lead to a trusted root (usually OpenHarmony community certs) | Sign with AGC debug material |
| `9568322` | HAP bundle name ≠ profile bundle name | `--rename-bundle` or create a matching profile |
| `9568289` | A requested permission is not granted by the profile | `--strip-unsupported` |
| `9568332` | Same bundle installed with a different signature | `hapd install --replace` (destroys app data) or uninstall first |
| `9568263` | Version downgrade: a higher `versionCode` is already installed | install a newer build, or `--replace` |
| `9568266` | Device UDID not in the profile | Add it in AGC, download a new profile, re-sign |
| `10106102` | `aa start` refused while the screen is locked | Unlock the phone |
| `verify certificate chain failed` | `.cer` is root-first | Handled automatically; make sure you did not strip it |
| `hdc` device shows `Unauthorized` | Authorization dialog not accepted | Unlock the phone, accept "always allow", `hdc kill` then reconnect |

## Security

Never commit `*.p12`, `*.p7b`, `*.cer` or `*.csr` — `.gitignore` covers them.
The keystore password is best supplied via `HAPD_P12_PWD`, not `--password`
(avoids shell history).

## License

MITNC-1.0. See [LICENSE](LICENSE).
