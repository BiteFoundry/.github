# Six-Platform Rust Build, Test, and Release Playbook

How BiteFoundry ships fast, reproducible, honestly verified six-platform Rust releases (`windows-x64`, `windows-arm64`, `linux-x64`, `linux-arm64`, `darwin-arm64`, `darwin-x64`) — both on **GitHub Actions** (via the shared reusable workflow in this repository) and on an optional **local hybrid workstation pair** (for multi-binary/heavy releases or avoiding hosted-runner queues). For the concise agent skill, see [`BiteFoundry/skills/skills/six-platform-rust-release/SKILL.md`](https://github.com/BiteFoundry/skills/blob/main/skills/six-platform-rust-release/SKILL.md).

## 1. Why this exists (measured bottlenecks)

Baseline runs across BiteFoundry repositories exposed four repeatable bottlenecks:

| Repo / Release | Observed Wall Time | Dominant Bottleneck |
| --- | --- | --- |
| `BiteFoundry/pptx` `v0.4.0` | `27m 01s` | `x86_64-apple-darwin` on `macos-15-intel` took **`19m 57s`** vs `5m 58s` on Apple Silicon (`macos-latest`, 3.3× faster) |
| `BiteFoundry/docx` `v0.17.0` | `22m 46s` | `macos-15-intel` took `10m 49s`; `windows-arm64` cross-build `9m 24s`; `CI Gate` `nextest` re-ran for `20m 11s` on tag push |
| `BiteFoundry/teams` `v0.14.1` | `26m 37s` | Same 6-platform `lto = "fat"` matrix + `macos-15-intel` + runner queue jitter |
| `BiteFoundry/workstack` `v0.4.1` | `24m 32s` | Same pattern (`lto = "fat"`, `codegen-units = 1`, `opt-level = "s"`) |
| `StackBite` `0.9.12` (hosted CI) | `36m 26s`–`63m 01s` (failed) | `macos-15-intel` `36m 26s`; `windows-11-arm` hosted runner lost server connection at `1h 03m 01s` |
| `StackBite` `0.9.13` (local hybrid) | **`536.6s` (`8m 56.6s`)** | Full 2-lane reproducible builds (5 binaries + relays) + MSRV + lifecycle + 44-scenario sharded smoke across all 6 platforms, `$0` CI |
| `StackBite` `0.9.14` (local hybrid) | **`564.7s` (5/6) + `65s` rerun** | Warm `thin` LTO + selective clean (`10–11` crates/target); `macos-x64` 2-lane build `84.8s`/`84.6s` |

## 2. Choose the right mode

| Mode | When to use | Strengths | Trade-offs |
| --- | --- | --- | --- |
| **Cloud CI** (`.github/workflows/reusable-rust-release.yml`) | Standard public single-binary / CLI+TUI+MCP BiteFoundry apps (`docx`, `xlsx`, `pptx`, `teams`, etc.) and any release requiring OIDC provenance | Automatic **npm Trusted Publishing (`--provenance`)** and **GitHub Artifact Attestations**; ~30-line caller per repo; zero local hardware dependency | `windows-arm64` and `linux-arm64` are cross-compiled only (no native ARM64 runtime smoke); subject to public runner queue latency |
| **Local Hybrid (Approach B)** | Multi-binary workspaces, native C/Zig cores, full 2-lane reproducibility + native ARM64/upgrade QA, or rapid patch releases without CI queues | 6/6 native/VM/Rosetta runtime QA in ~9 minutes; warm persistent Cargo caches; offline Ed25519 private key stays on one workstation; zero Actions minutes | Requires a local Windows x64 + Apple Silicon Mac pair; manual/interactive `npm publish` (or separate OIDC workflow) and offline Ed25519 signatures instead of GitHub OIDC attestations |

You can combine both: use **Cloud CI** for standard releases or minor (`x.y.z` `y`-bump) cross-checks (including optional `macos-x64-runner: macos-15-intel` for native Intel validation), and **Local Hybrid** for heavy workspaces or rapid patch loops.

## 3. Cloud CI: quick adoption (`reusable-rust-release.yml`)

Use the organization workflow template (`Actions → New workflow → Rust 6-Platform Release`) or copy [`workflow-templates/rust-release.yml`](../workflow-templates/rust-release.yml) into `.github/workflows/release.yml` and replace its `@v1.2.2` placeholder with the full `@<40-char-sha>` (required by `pinact`).

```yaml
name: Release

on:
  push:
    tags: ['v*']
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: false

permissions: {}

jobs:
  release:
    permissions:
      contents: write # create GitHub Release and upload release assets
      id-token: write # npm Trusted Publishing and GitHub build provenance OIDC
      attestations: write # publish GitHub artifact provenance attestations
    uses: BiteFoundry/.github/.github/workflows/reusable-rust-release.yml@c7301e4ef25c59f1fcb85a585321a4db51f67552 # v1.2.2
    with:
      binary: docx
      release-summary: "Prebuilt pure ISO/IEC 29500 binary (CLI, TUI, HTTP API, MCP)."
```

### Key defaults & knobs

- **`macos-x64-runner: macos-15`** (default): cross-compiles `x86_64-apple-darwin` on Apple Silicon using the universal Xcode SDK (`SDKROOT` + `MACOSX_DEPLOYMENT_TARGET`), audits `lipo -archs` and `otool -l` `minos`, and runs `arch -x86_64` `--version`/`--help` smoke under Rosetta 2 (preinstalled on GitHub-hosted `macos-15`). Set `macos-x64-runner: macos-15-intel` for an explicit native Intel build.
- **Per-OS LTO (`lto-windows: thin`, `lto-linux: thin`, `lto-macos: fat`)**: applied via `CARGO_PROFILE_RELEASE_LTO` without editing `Cargo.toml`, and included in the `Swatinem/rust-cache` key (`${target}-lto-${lto}`) so `thin` and `fat` caches never collide.
- **Linux GLIBC floor (`linux-libc: gnu`, `glibc-version: "2.28"`)**: downloads the official Zig `0.13.0` tarball directly with pinned SHA-256 verification and builds with `cargo-zigbuild` (for both `gnu` and `musl`), checks symbols via `scripts/verify-glibc.mjs`, and smoke-tests `x86_64` in `almalinux:8`. Keep `gnu` for the current 13 BiteFoundry apps (their `build-npm.mjs` rejects `musl` targets and most platform manifests specify `glibc`); set `linux-libc: musl` (disables GLIBC check) only when `build-npm.mjs` and platform manifests support `musl`, or `publish-npm: false`.
- **Multi-crate, subdirectory & alias layouts**: set `cargo-package` (e.g. `gdocs-cli`; `-p` is appended only when non-empty, avoiding empty Bash 3.2 array expansion on macOS under `set -u`), `package-prefix`, `root-npm-dir` (e.g. `npm/gdocs`), `copy-readme-to-root-npm: true`, and `alias-binary` (e.g. `bitefoundry-onedrive` — copied into `.zip` on both Windows targets, staged as raw `<alias>.exe` only on `x86_64-pc-windows-msvc` when `include-raw-windows-exe: true`, added as a symlink in Unix `.tar.gz`, and smoke-tested on Linux `x86_64`). `binary: atlassian` also runs `ATLASSIAN_PERSONA=confluence` in the AlmaLinux 8 smoke step.
- **Runtimes & npm Trusted Publishing**: pinned actions (`upload-artifact@v7.0.2`, `download-artifact@v8.0.2`, `action-gh-release@v3.0.6`, `checkout@v5`, `setup-node@v6`, `rust-cache@v2`) run on the Node 24 action runtime; the `build` job sets up Node `22`, while the `publish` job sets up Node `24` (requires npm `>= 11.5.1`). npm validates the **calling** workflow filename (`release.yml`), **not** the reusable workflow filename. Keep `release.yml` registered as the Trusted Publisher on npmjs.com and grant `id-token: write` on **both** the caller job and the reusable workflow job.
- **Idempotent publishing & verification**: `build` checks tag/version match (on tags), `sync-version --check` (skipped on Windows runners), and `verify-glibc --self-test` (`gnu`, all OS) before compiling. `publish` verifies all root `package.json` `bin` entries and any `files` matching `bin/*.js` or `scripts/postinstall.mjs` exist, skips already-published platform/root versions, and runs `npm publish "./${dir}" --provenance --access public` (both platform and root; `./` prevents npm 11/12 from parsing relative paths as GitHub repo specs) for up to 4 attempts total (max 3 retries), sleeping `10s`, `20s`, `30s`, `40s` after failures.
- **Dry runs vs tag publishing**: only a **branch** `workflow_dispatch` is a dry run — `ci` and `build` run checks (the tag-match check does not run on branches) and upload `binary-*` (plus `npm-*` when `publish-npm: true`), while `publish` and `release` are skipped. Any run on `refs/tags/v*` — including `workflow_dispatch` targeting a `v*` tag — runs `publish` (gated by `publish-npm: true`) and `release` (gated by `publish-release: true`) in parallel. Downstream `docker.yml` `workflow_run` jobs run only when the triggering `Release` event was `push`.
- **Artifact & cache retention**: uploaded staging artifacts expire after `retention-days: 5` (avoiding 90-day duplicate storage after GitHub Release upload), `Swatinem/rust-cache` in the release `build` job writes only on `refs/tags/v*` or the default branch (`save-if`, so default-branch dispatch also saves while non-default branch dry runs do not; `reusable-rust-ci.yml`'s cache has no `save-if`), and `docker run` containers carry `--rm --label org.bitefoundry.ephemeral=true`.
- **Honest verification disclosure**: the generated release notes automatically append a one-line scope summary distinguishing native smoke, Rosetta 2 cross-build smoke (`translated_host: true`), and cross-compiled-only ARM64 artifacts.

### Expected repository scripts & files (`v1.2.2`)

| Script | Used by | Disable flag |
| --- | --- | --- |
| `scripts/sync-version.mjs --check` | `ci` (`post-check: sync-version`), non-Windows `build`, `publish` | `post-check: none`, `run-sync-version: false` (`build`/`publish`) |
| `scripts/verify-glibc.mjs --self-test` | All OS `build` and `publish` when `linux-libc: gnu` | `run-verify-glibc: false` |
| `scripts/verify-glibc.mjs <bin> --max <ver>` | Linux `build` when `linux-libc: gnu` | `run-verify-glibc: false` |
| `scripts/build-npm.mjs --target <triple>` | `build` when `publish-npm: true` (including branch dry runs) | `publish-npm: false` |
| `tests/npm-launcher.test.mjs` | `publish` (mandatory for `obsidian`/`workstack`; run if present for others) | `publish-npm: false` |

`${root-npm-dir}/package.json` (`version`) is required even when `publish-npm: false` (read in `build` pre-checks and archive naming), alongside `Cargo.lock`, repo-root `LICENSE`, `rust-toolchain.toml`, and `[profile.ci]` (when `run-ci: true` and `ci-profile: ci`).

## 4. Local Hybrid Pipeline (Approach B)

For heavy workspaces needing native ARM64 runtime verification, 2-lane reproducibility (`binary_hashes_equal: true`), offline signing, or sub-10-minute patch releases, split work across **two owned machines** (zero extra hardware):

```mermaid
flowchart LR
  subgraph WIN["Signing Workstation (Windows x64 + WSL2)"]
    SRC["Fixed clean checkout"]
    W64["windows-x64: 2-lane build + parallel QA"]
    WA64B["windows-arm64: MSVC cross-build + clang"]
    LX64["WSL2 Podman (AlmaLinux 8): linux-x64 + QA"]
    SIGN["Verify hashes + offline Ed25519 sign + gh release"]
    SRC --> W64 --> SIGN
    SRC --> WA64B
    SRC --> LX64 --> SIGN
  end

  subgraph MAC["Apple Silicon Mac Host"]
    MSRC["Fixed clean checkout"]
    MA64["darwin-arm64: native build + Mach-O + QA"]
    MX64["darwin-x64: cross-build + Mach-O + Rosetta 2 QA"]
    LA64["Podman (AlmaLinux 8 ARM64, --network=none): linux-arm64 + QA"]
    VM["Headless QEMU/HVF Win11 ARM64 VM: batch verify + package + QA"]
    MSRC --> MA64
    MSRC --> MX64
    MSRC --> LA64
  end

  SRC -- "git fetch / bundle" --> MSRC
  WA64B -- "1x tar over SSH" --> VM
  VM -- "unsigned zip + awaiting-sig + receipts" --> SIGN
  MA64 -- "unsigned tar.gz + awaiting-sig" --> SIGN
  MX64 -- "unsigned tar.gz + awaiting-sig" --> SIGN
  LA64 -- "unsigned tar.gz + awaiting-sig" --> SIGN
```

### Security boundary & host config

- **Private signing key never leaves the signing workstation.** Remote hosts and the VM hold only the public key (`.pub`) and return unsigned archives + `.awaiting-signature.json` + logs/receipts.
- **No machine-specific secrets or paths in Git.** Store SSH aliases, toolchain versions, lane commands, and key paths in an **untracked** local config (e.g. `%LOCALAPPDATA%/<App>/release-hosts.json` or `~/.config/<app>/release-hosts.json`):

```json
{
  "schema": "bitefoundry.release-hosts.v1",
  "toolchain": "1.99.1",
  "msrv": "1.85.1",
  "signing_key": "<LOCAL_PRIVATE_KEY_PATH>",
  "update_public_key": "<LOCAL_PUBLIC_KEY_PATH>",
  "platforms": {
    "windows-x64":   { "serial_group": "windows-x64",   "command": ["..."], "archive": "{out_dir}/windows-x64/..." },
    "windows-arm64": { "serial_group": "windows-arm64", "command": ["..."], "archive": "{out_dir}/windows-arm64/..." },
    "linux-x86_64":  { "serial_group": "linux-x86_64",  "command": ["..."], "archive": "{out_dir}/linux-x86_64/..." },
    "linux-arm64":   { "serial_group": "mac-podman",    "command": ["..."], "archive": "{out_dir}/linux-arm64/..." },
    "macos-arm64":   { "serial_group": "mac-host",      "command": ["..."], "archive": "{out_dir}/macos-arm64/..." },
    "macos-x86_64":  { "serial_group": "mac-host",      "command": ["..."], "archive": "{out_dir}/macos-x86_64/..." }
  }
}
```

Serialize only the lanes that share one host build slot (`macos-arm64` → `macos-x86_64` under `mac-host`) and overlap all other lanes (including `mac-podman` and the Win11 ARM64 VM).

## 5. Seven speed & correctness lessons learned

1. **Always build from a fixed source checkout path.**
   Put `--remap-path-prefix` pointing at a stable path (e.g. `<cache>/src` updated via `git fetch && git reset --hard <sha>`), never a per-version directory (`rel0912-win`, `rel0913-win`). Changing the checkout path alters `CARGO_ENCODED_RUSTFLAGS`, invalidates Cargo/lane cache keys, and forces a 100% cold rebuild of every dependency (`+59s` per lane even on a tiny patch).
2. **Key persistent build lanes on every input that changes codegen.**
   Hash: role (`build`/`msrv-check`), target triple, `rustc -Vv`, `cargo -V`, sysroot, `RUSTC`, normalized `CARGO_ENCODED_RUSTFLAGS`, `CARGO_INCREMENTAL`, `CARGO_PROFILE_RELEASE_LTO`, target C compiler (`CC_*`, `CFLAGS_*`), linker SHA-256, `clang` SHA-256 (for `ring`), `SDKROOT` / `SDKSettings.json` hash, `MACOSX_DEPLOYMENT_TARGET`, and **case-normalized** Windows env vars (`VCToolsVersion`, `WindowsSDKVersion` — Python/MSVC sometimes expose uppercase `VCTOOLSVERSION`). Deliberately exclude the source commit, version string, and `SOURCE_DATE_EPOCH` so dependencies stay warm while `build.rs` `rerun-if-env-changed` rebuilds metadata.
3. **Never trust mtimes across `rsync` or extracted archives — use selective first-party `cargo clean`.**
   Record each lane's last verified `git rev-parse HEAD^{tree}` plus per-package tree SHAs from `git ls-tree --full-tree` (and shared workspace inputs). When the tree changes, compute changed local packages plus their transitive `normal`/`build` reverse dependents via `cargo metadata`, and run `cargo clean --release --locked --package ...` **only** for those crates. Registry/git dependencies stay warm (e.g., a 5-crate patch cleaned `10–11` local crates per target instead of the whole workspace). Rewrite the `.source.json` record only **after** both lanes pass all checks.
4. **Use per-OS LTO (`thin` on Windows/Linux, `fat` on macOS).**
   `lto = "fat"` + `codegen-units = 1` creates a long single-threaded tail on large binaries (on `windows-x64`, one launcher binary alone ran `123.7s`, with an `83s` solo tail). `CARGO_PROFILE_RELEASE_LTO=thin` cuts Windows/Linux wall time cleanly (warm 2-lane `241s → 162s`) while keeping `fat` where Apple Silicon linkers are already fast (`~85–100s`). Always keep `lto` inside the cache key.
5. **Cross-build `darwin-x64` on Apple Silicon + batch-verify and package under Rosetta 2.**
   Avoid wrapping every `cargo`/`--build-info` invocation in a generic launcher (which breaks `rustc.host == target` checks and adds repeated overhead). Instead, allowlist the two cross pairs (`win-x64 → win-arm64`, `mac-arm64 → mac-x64`), send all lane artifacts once to a single **batch verifier** (`--target-verifier`) on the target architecture (checking ABI + SHA-256 + `--build-info`), and run the unmodified packager and QA under Rosetta 2 (`x86_64` Python and Node) with an explicit opt-in flag (`--allow-translated`). Always record `translated_host: true` in release notes.
6. **Approach B for `windows-arm64`: cross-build on Windows x64, qualify in a headless QEMU/HVF VM.**
   - Cross-build with `vcvarsall.bat amd64_arm64`, Windows SDK, and LLVM `clang` on `PATH` (required by `ring` on `aarch64-pc-windows-msvc`).
   - Run verification, packaging, `lifecycle-single`, `lifecycle-update`, and `smoke` inside a headless `Windows 11 ARM64` VM on Apple Silicon using `qemu-system-aarch64 -machine virt,highmem=on,gic-version=3 -accel hvf` (4 vCPU, 6 GB RAM, 64 GB thin `qcow2`, installed with `BypassTPMCheck=1`, OpenSSH server on localhost port forward). Once the installer ISO is detached, cold boot to SSH takes **~6s**.
   - Note: `tpm-tis-device` is rejected with `HV_BAD_ARGUMENT` under Apple Silicon HVF, so omit `swtpm` and use `BypassTPMCheck=1`.
   - Shut the VM down cleanly after staging the new signed baseline (`QEMU_PROCS=0`) so it consumes zero RAM/CPU between releases.
   - Disclose virtualized ARM64 execution (not bare-metal ARM64 hardware) in release notes.
7. **Shard QA by dependency-closed components and overlap independent suites.**
   Splitting smoke scenarios naively with LPT duplicates prerequisite chains (e.g. `native.install` running once per shard). First run Union-Find over shared `lane` and `needs` edges to form strictly independent scenario groups, then LPT-pack those groups across shards. Overlap `lifecycle-single`, `lifecycle-update`, and sharded `smoke`, and verify the merged receipts enforce: zero missing IDs, zero duplicates, unchanged bundle hashes, `cleanup_ok: true`, and `all_expected_covered: true`.

## 6. OS & tooling gotchas checklist

- **macOS `SDKROOT` & file descriptors**: When overriding `PATH`, `libsqlite3-sys` can fail to find `<stdio.h>` unless `export SDKROOT="$(xcrun --show-sdk-path)"` is set. Also set `ulimit -n 4096` for parallel Rust tests/links.
- **macOS Python version**: System Python 3.9 lacks `tomllib`; install Python `3.12+` (e.g. Homebrew).
- **macOS `/var` and `/tmp` symlinks**: `/var` → `/private/var` and `/tmp` → `/private/tmp`. Any security check that rejects symlinked ancestor paths will refuse `tempfile.mkdtemp()` unless you call `.resolve()` (e.g. `/private/tmp/...`).
- **macOS MSRV strip bug & `rust-objcopy`**: Disable release stripping in the macOS MSRV `1.85.1` check lane (`rust-lang/rust#157750`), and set `DYLD_FALLBACK_LIBRARY_PATH` if `rust-objcopy` fails on newer macOS toolchains.
- **Self-hosted Apple Silicon macOS**: Unlike GitHub-hosted `macos-15`, Rosetta 2 is **not** preinstalled on fresh self-hosted macOS; install once via `softwareupdate --install-rosetta --agree-to-license`.
- **Linux AlmaLinux 8 ARM64 license paths**: Check `lib64/` in addition to `lib/` when collecting system/Python license notices.
- **Clean environment isolation**: Set `CARGO_INCREMENTAL=0`, `RUSTUP_AUTO_INSTALL=0`, `PYTHONUTF8=1`, `PYTHONDONTWRITEBYTECODE=1`, and strip parent-session routing env vars (e.g. `STACKBITE_*`) before running `cargo test` or release lanes so inherited live-session state cannot poison unit tests. Also unset `RUSTC_WRAPPER` / `CARGO_BUILD_RUSTC_WRAPPER=""` during 2-lane reproducibility builds.
- **Parallel ephemeral-port TOCTOU**: Tests that bind port `0`, read the port, `drop(listener)`, and re-bind that exact port strictly can collide with concurrent QA/smoke suites running on the same host. Isolate or rerun cleanly and avoid weakening assertions.
- **Installer line endings on Windows**: When generating `install.sh` on Windows and pushing to a public repo, verify pure LF (no `\r\n`) and `git update-index --chmod=+x install.sh` (`100755`), with `install.ps1` at `100644`.

## 7. Release cadence, separation & closeout hygiene

- **Separate the frozen runtime commit from the release metadata commit.** Build, qualify, and sign all 6 archives from a single immutable runtime commit first; only afterward update `package.json`, npm manifest pins, `README.md`, and `docs/release-X.Y.Z.md` in a separate metadata commit.
- **Dry-run versions**: If your signer enforces numeric `X.Y.Z` versions, use a private numeric sentinel (e.g. `0.9.99`) instead of `-rc1` during dry runs.
- **Keep a verified previous baseline per target** (for `lifecycle-update` tests) and promote the newly signed archive right after verification; never retire `N-1` until `N` is SHA-256-verified on every host and lane script references are updated.
- **Safe closeout (`_trash/` → purge → receipt)**:
  1. Confirm zero active builds/VMs and verify `*.cache-retention.json` reports `skipped: []`.
  2. Enumerate exact regenerable paths (`archives/`, `rust-package/`, `base/`, `base-cache/`, `relays/`, unpacked staging copies, superseded `baselines/`). Refuse symlinks/junctions and never delete by age/version glob.
  3. **Always retain**: the latest release in full, active Rust lane cache keys, still-referenced native inputs (e.g. pinned `terminal-core`), VM disk images, all `logs/`, `*.cache-retention.json`, `*.signature.json`, `run-summary.json`, signing/diagnostic keys, and live installed user state.
  4. Move each exact path into the host's `_trash/` directory on the same volume, then purge those exact moved paths.
  5. Record actual before/after free space (bytes), logical removed sum, removed count, `skipped: []`, and retained cache keys in the release notes and a JSON closeout receipt.

## 8. Multi-product hygiene & zero-residue rules (shared local hosts)

When 10+ products share a single local workstation pair (for example a Windows x64 host and an Apple Silicon Mac with ~65 GiB free plus a single 64 GB thin `qcow2` Windows ARM64 VM), **manual post-release cleanup is not enough** — leftover QA scratch, disposable `base-cache` trees, duplicated `CARGO_HOME` copies, and debug `test-target` directories will exhaust disk space within a handful of apps.

### Three-tier storage layout

Keep every shared host organized into explicit tiers instead of piling everything under one app directory:

```text
<cache-root>/
  shared/                         # Tier 0: ONE copy shared across all apps
    rustup/                       # toolchains (1.99.1, MSRV, etc.)
    cargo/                        # shared CARGO_HOME (registry/index + cache + src)
    zig/                          # zig toolchain
    rosetta/                      # x86_64 Python & Node for Rosetta 2 QA
    vm/win11-arm64.qcow2          # single Win11 ARM64 VM (never 1 VM per app)
  locks/                          # host-wide exclusive locks (vm-win11, mac-host, podman-arm64)
  apps/<app>/                     # Tier 1: isolated per app, bounded & LRU-evicted
    src/                          # fixed clean checkout (git fetch && reset --hard)
    rust-lanes/                   # warm release build lanes (auto-pruned to latest key/target)
    baselines/<latest>/           # ONLY the latest signed baseline archive (~15–20 MiB/target)
  receipts/<app>/<version>/       # permanent small records (<3 MiB: logs, *.json, .signature.json)
  runs/<app>-<version>-<runid>/   # Tier 2: strictly ephemeral — deleted in trap EXIT / finally
  _trash/                         # same-volume staging dir; must be empty after every purge
```

- **Tier 0 (shared fleet-wide, 1 copy total)**: never duplicate `CARGO_HOME` or `rustup` or the Win11 VM per app. Share `CARGO_HOME` across same-OS builds and default pure-Rust BiteFoundry apps to **Cloud CI** (0 bytes on local disks).
- **Tier 1 (per-app warm release lanes, hard cap + LRU)**: retain only for actively built local-hybrid apps. Keep the published release archive only on GitHub Releases and in `baselines/<latest>/` — do **not** keep multi-gigabyte unpacked staging folders or `base-cache` directories from the "latest" release on disk. When host free space drops below its watermark (e.g. `< 20 GiB` on the Mac host), retire the least-recently-used app's `apps/<app>/rust-lanes` through `_trash/` → purge.
- **Tier 2 (strictly ephemeral per run, deleted automatically)**: once logs, `*.result.json`, `*.cache-retention.json`, and the final archive are copied out, **always** delete `TMPDIR`/`TEMP`/`TMP`, short QA roots (`C:\t\<app>-*`, `/private/tmp/qmac-<app>-*`), disposable 2-bundle `base-cache`/`base`/`baseline`, `rust-package/`, unpacked `signed/*/` folders, and VM `C:\sbqa\run` inside `finally:` (Python) or `trap cleanup EXIT` (Bash) — **never** wait until the *next* run starts to clean the previous run's scratch. Treat debug `test-target` directories as Tier 2 disposable artifacts unless the host has ample spare disk.

### Process, container, VM, and `TMPDIR` hygiene

- **Per-run `TMPDIR` isolation**: point `TMPDIR`, `TEMP`, and `TMP` (and any app-specific state dir) to a dedicated per-run folder deleted on exit for **both** release lanes and ad-hoc `cargo test` runs. Never let thousands of scratch folders accumulate in OS-global `%TEMP%` or `/tmp`.
- **Host-wide concurrency locks**: serialize shared resources with exclusive PID/start-time locks (`locks/mac-host.lock`, `locks/vm-win11.lock`, `locks/podman-arm64.lock`) so two apps cannot contend on the same Win11 VM, `CARGO_HOME`, or ephemeral TCP ports.
- **Label-scoped Podman cleanup only**: always pass `--rm --label org.bitefoundry.ephemeral=true` to `podman run`. Prune only dangling intermediate layers (`podman image prune -f`) or containers matching `--filter label=org.bitefoundry.ephemeral=true`. **Never** run blind `podman system prune -a`, which would destroy unrelated containers/images on shared developer machines.
- **Prevent monotonic `qcow2` VM growth**: attach the Win11 ARM64 disk with `discard=unmap,detect-zeroes=unmap` in QEMU, delete installation ISOs (e.g. `virtio-win.iso`) once drivers are installed, wipe `C:\sbqa\run` after pulling logs/archives back, and periodically run `Optimize-Volume -DriveLetter C -ReTrim -Verbose` before shutting down (or `qemu-img convert -O qcow2` offline when reclaiming several gigabytes). Always confirm the VM is powered off (`pgrep -f qemu-system-aarch64` returns nothing) after each release.
- **Pre-flight & post-flight gates**:
  - **Pre-flight**: abort before building if free space is below the host floor (recommended: `>= 20 GiB` Windows, `>= 15 GiB` Mac host, `>= 10 GiB` WSL2, `>= 10 GiB` inside the Win11 VM).
  - **Post-flight**: record `trash_empty: true`, `leftover_qa_roots: 0`, `ephemeral_containers: 0`, `vm_running: false`, `skipped: []`, and `free_before_bytes -> free_after_bytes` in the run's receipt.

## 9. Security & `workflow-security` compliance

Every change under `.github/workflows/**` in `BiteFoundry/.github` is automatically checked by `workflow-security.yml` using `actionlint`, `pinact`, and `zizmor` (`persona: pedantic`, `min-severity: low`):

- Declare top-level `permissions: {}` and grant minimal permissions per job.
- Pin every external `uses:` to a full 40-character commit SHA with `# vX.Y.Z` comment.
- Pass `persist-credentials: false` on every `actions/checkout`.
- Never interpolate `${{ ... }}` directly inside `run:` blocks; bind through `env:` and double-quote shell variables.
- Constrain runner/LTO inputs through literal allowlist expressions instead of forwarding arbitrary strings.
