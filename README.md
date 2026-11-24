# Morphe Builder

Morphe Builder uses GitHub Actions to build and publish patched Android APKs with [Morphe](https://github.com/MorpheApp) or compatible patch bundles. The default configuration includes YouTube, YouTube Music, and Instagram. Add apps or change patch sources in [`config.yml`](./config.yml).

[![Build](https://img.shields.io/github/actions/workflow/status/subashbuilds/Morphe-Builder/.github%2Fworkflows%2Fbuild.yaml?logo=github&label=build)](https://github.com/subashbuilds/Morphe-Builder/actions/workflows/build.yaml)
[![Release](https://img.shields.io/github/v/release/subashbuilds/Morphe-Builder?logo=github&label=latest%20release)](https://github.com/subashbuilds/Morphe-Builder/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/subashbuilds/Morphe-Builder/total?logo=android&label=downloads)](https://github.com/subashbuilds/Morphe-Builder/releases)
[![License](https://img.shields.io/github/license/subashbuilds/Morphe-Builder)](./LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/subashbuilds/Morphe-Builder)](https://github.com/subashbuilds/Morphe-Builder/commits/main)

## Table of Contents

- [Quick Start](#quick-start)
- [Features](#features)
- [How It Works](#how-it-works)
- [Configuration](#configuration)
  - [Config Reference](#config-reference)
  - [Adding a New App](#adding-a-new-app)
  - [Multiple Patch Sources](#multiple-patch-sources)
- [Workflows](#workflows)
- [Running Locally](#running-locally)
- [Module Build Mode](#module-build-mode)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)
- [License](#license)
- [Disclaimer](#disclaimer)

## Quick Start

1. **Use this template** (or fork this repository).

2. **Enable workflow permissions:**
   Navigate to **Settings → Actions → General → Workflow permissions** and select **"Read and write permissions"**.

3. **Configure your apps:**
   Open [`config.yml`](./config.yml) and enable or disable the apps you want.

4. **Run your first build:**
   Go to the **Actions** tab → **"Build (all enabled apps)"** → **Run workflow**.

5. **Check your releases:**
   Builds appear on the [**Releases**](../../releases) page. From here on, the pipeline runs automatically on schedule.

## Features

- Run builds on a schedule or start them manually in GitHub Actions.
- Build multiple apps with separate settings and compatible patch sources for each app.
- Rank app versions by patch compatibility and retry when a download is unavailable.
- Choose APK variants by architecture, DPI, and download size.
- Publish standalone APKs, Magisk or KernelSU modules, or both.
- Skip existing releases unless a rebuild is requested.

## How It Works

For every app marked `enabled: true` in [`config.yml`](./config.yml), the pipeline executes:

```mermaid
flowchart LR
    A["Download CLI\n& Patches"] --> B["Resolve Best\nApp Version"]
    B --> C["Fetch APK from\nAPKMirror"]
    C --> D["Patch APK"]
    D --> E["Publish\nGitHub Release"]
```

1. **Download** — Fetches the Morphe CLI and the app's patches bundle from GitHub Releases, tracking either stable or pre-release channels per app.

2. **Version Resolution** — Uses the CLI's `list-versions` command to determine which app version the patches support best. Versions are ranked by patch compatibility count, with version number as a tiebreaker.

3. **APK Selection** — Matches the configured architecture and optional DPI against APKMirror variants, selecting the **smallest advertised file size** for the optimal download. Supports density ranges (e.g., `120-480dpi`), falls back to `anydpi`/`nodpi` when needed, and automatically tries the next-best version if a download fails — stopping before releasing anything older than what's already published.

4. **Patching** — Patches the source APK once per configured architecture. When `build_mode` is `both`, APK and module outputs are produced from **separate patch runs** — the module build excludes root-incompatible patches (e.g., "GmsCore support"). Multiple patch sources are applied together in a single run.

5. **Publishing** — Creates a GitHub Release per app and version. Existing releases are skipped by default.

## Configuration

All app-specific settings live in [`config.yml`](./config.yml), which is split into `defaults` (inherited by all apps) and an `apps` list.

<details>
<summary><b>Example configuration</b></summary>

```yaml
defaults:
  architectures: ["universal"]
  dpi: null                    # prefer anydpi/nodpi; or set 480, anydpi, nodpi
  build_mode: "apk"
  cli:
    repo: "MorpheApp/morphe-desktop"
    asset_regex: '^morphe-desktop-.*-all\.jar$'
    channel: "latest"
  patches:
    asset_regex: '^patches.*\.(mpp|rvp)$'
    channel: "latest"

apps:
  - id: youtube
    enabled: true
    name: "YouTube"
    package_name: "com.google.android.youtube"
    apkmirror:
      org: "google-inc"
      app: "youtube"
    patches:
      repo: "MorpheApp/morphe-patches"
    build_mode: "both"
    architectures: ["arm64-v8a", "armeabi-v7a", "universal"]
    dpi: 480
    module:
      id: "morphe-youtube"
      author: "subashbuilds"
```

</details>

### Config Reference

| Field | Scope | Description |
|:------|:------|:------------|
| `id` | app | Short, unique, lowercase identifier. Used in filenames and release tags. |
| `enabled` | app | Set to `false` to skip this app without removing its config. |
| `name` | app | Human-readable name for release titles. |
| `package_name` | app | Android package name (e.g., `com.google.android.youtube`). |
| `apkmirror.org` | app | The `<org>` segment from `apkmirror.com/apk/<org>/<app>/`. |
| `apkmirror.app` | app | The `<app>` segment from the same URL. |
| `apkmirror.release_prefix` | app | Override for release-page URL prefix. Only needed when it differs from `apkmirror.app` (e.g., Instagram). |
| `patches.repo` | app | `owner/repo` for the patches bundle. Accepts a single repo or a [list of sources](#multiple-patch-sources). |
| `patches.channel` | app / defaults | `"latest"` (stable only) or `"dev"` (include pre-releases). |
| `cli.repo` / `cli.asset_regex` / `cli.channel` | app / defaults | Patcher CLI configuration. Rarely needs per-app overrides. |
| `build_mode` | app / defaults | `"apk"`, `"module"`, or `"both"`. See [Module Build Mode](#module-build-mode). |
| `architectures` | app / defaults | Target architectures: `arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86`, `universal`. Unavailable architectures fall back to universal. |
| `dpi` | app / defaults | Target DPI: a number (e.g., `480`), `anydpi`, or `nodpi`. Among matching variants, the **smallest file size** is preferred. |
| `module.id` | app | Required for `module` or `both` build modes. Must be unique across installed modules. |
| `module.author` | app | Module author shown in Magisk/KernelSU. |
| `include_patches` / `exclude_patches` | app | Force patches on or off by name. Leave empty for bundle defaults. |
| `version` | app | Pin an exact app version instead of auto-detecting. |

### Adding a New App

1. Copy an existing app block in `config.yml` (or uncomment the example at the bottom).
2. Fill in the required fields:

   | Field | Where to find it |
   |:------|:-----------------|
   | `package_name` | Google Play Store listing or the app's `AndroidManifest.xml` |
   | `apkmirror.org` / `apkmirror.app` | The app's APKMirror URL: `apkmirror.com/apk/<org>/<app>/` |
   | `patches.repo` | Any GitHub repo publishing Morphe/ReVanced-compatible `.mpp`/`.rvp` patches |

3. Set `enabled: true` and run the single-app workflow with the new app ID.

### Multiple Patch Sources

The `patches:` field accepts a **list** of sources. All sources are downloaded and applied **together in a single patch run** (one `-p` flag per source, in order). Later sources can override same-named patches from earlier ones:

```yaml
- id: instagram
  patches:
    - repo: "SysAdminDoc/HushGram"
      asset_regex: '^patches.*\.mpp$'
    - repo: "somebody/instagram-extra-patches"
      asset_regex: '^patches.*\.(mpp|rvp)$'
```

**Per-source patch filtering:**

```yaml
# Flat list → applies to all sources
exclude_patches: ["Ads"]

# Nested list → per-source filtering (lists are unioned before the patch run)
include_patches: [["Patch from source 1"], ["Patch from source 2"]]
```

Each source can use its own `channel` and `asset_regex`. The build log and release notes identify every applied source with its tag, and **any** source updating to a new release triggers a rebuild.

## Workflows

| Workflow | Trigger | Description |
|:---------|:--------|:------------|
| **Build (all enabled apps)** | Scheduled (weekly) + manual | Builds all enabled apps. Supports an optional "force rebuild" flag. |
| **Build (single app, manual)** | Manual only | Build a specific app by ID. Supports version pinning and forced rebuilds. |

## Running Locally

### Prerequisites

- Python 3.13 or later
- [uv](https://docs.astral.sh/uv/) (Python package manager)
- JDK 21+
- [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) (only needed for APKMirror downloads)

### Commands

```bash
# Install dependencies
uv sync

# Validate config — no downloads, no side effects
uv run main.py --check

# Build all enabled apps
export GITHUB_REPOSITORY=you/your-repo
uv run main.py

# Build a specific app
uv run main.py --app youtube

# Pin an exact version
uv run main.py --app youtube --version 21.04.223

# Force rebuild (even if already released)
uv run main.py --force
```

> [!NOTE]
> When downloading APKs locally, a running [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) instance is required (`FLARESOLVERR_URL`, defaults to `http://localhost:8191`). In GitHub Actions, this is handled automatically as a service container.

## Module Build Mode

Setting `build_mode` to `module` or `both` generates a **Magisk/KernelSU root module** in addition to (or instead of) the standard APK.

### How the Module Works

1. **Bundles stock APKs** — ships the unpatched app's split APKs inside the module.
2. **Installs stock on flash** — force-installs the stock APKs via a root `pm` session, handling fresh installs, upgrades, and downgrades.
3. **Mounts patched APK** — bind-mounts the patched APK over the installed `base.apk`. Android only verifies signatures at install time, so this swap works transparently.
4. **Persists across reboots** — the mount is automatically reapplied on every boot.

> [!IMPORTANT]
> **Requires root** (Magisk or KernelSU). Module functionality cannot be verified in CI — please test on your device before relying on it daily. The default `build_mode: apk` produces a standard, self-contained APK unaffected by any of the above.

<details>
<summary><b>Technical details</b></summary>

- Stock split sets are kept complete (including language and density splits) to prevent `INSTALL_FAILED_MISSING_SPLIT` errors — only native libraries for non-target architectures are removed.
- This implementation was written independently from scratch. While the general technique is well-established (see [j-hc/revanced-magisk-module](https://github.com/j-hc/revanced-magisk-module)), no code was derived from that GPL-3.0 project.

</details>

## Troubleshooting

<details>
<summary><b>A release didn't get updated even though I expected a new version</b></summary>

Check the workflow run logs. The builder tries every version the patches currently support (ranked by patch compatibility, with the newest version breaking ties) and stops after all fail or one is already released. The log shows exactly why each attempt was skipped — no matching APKMirror release, no download variant, patch failure, or "already released."

</details>

<details>
<summary><b>"list-patches failed" / no candidate versions found</b></summary>

This usually means the patches bundle places no restriction on the app version. The builder falls back to APKMirror's version listing, which is more fragile. If it still fails, add a `version:` pin in `config.yml` as a workaround.

</details>

<details>
<summary><b>GitHub API rate limit errors</b></summary>

The builder authenticates every API call with `GITHUB_TOKEN`, which GitHub Actions provides automatically. For local runs, export a personal access token as `GITHUB_TOKEN` to get the same higher rate limit.

</details>

<details>
<summary><b>Module fails to flash with an architecture error</b></summary>

Modules are built for a specific architecture. Flash the variant that matches your device (check with `adb shell getprop ro.product.cpu.abi`).

</details>

<details>
<summary><b>Telegram notifications aren't sending</b></summary>

Telegram notifications are optional. If `TG_TOKEN` isn't configured as a repository secret, the notification step is silently skipped — it never fails the build.

</details>

## Credits

- [**Morphe**](https://github.com/MorpheApp) — the patcher this project drives
- [**ReVanced**](https://github.com/ReVanced) — the original patcher Morphe is based on
- [**j-hc**](https://github.com/j-hc) — inspiration for the build pipeline structure and the Magisk module's stock-install-then-mount technique

## License

This project is licensed under the [MIT License](./LICENSE).

This choice is deliberate: no code in this repository is derived from GPL-licensed sources. The Morphe CLI and patches are invoked as external tools (not embedded), and the Magisk module scripts were written independently from scratch.

## Disclaimer

This repository builds and distributes **modified versions of third-party apps** using publicly available patches. It is not affiliated with, and the patched apps are not endorsed by, the original app developers. Use at your own risk and in accordance with the terms of service of the apps you patch.
