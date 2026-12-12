# iOS Developer Toolkit

<p align="center">
  <img src="ios_developer_toolkit/assets/iosdevtoolkit.png" width="260" alt="iOS Developer Toolkit logo">
</p>

### iOS Developer Toolkit: a guided pymobiledevice3 GUI, Developer Disk Image mounter, and evidence workbench for macOS

[![CI](https://github.com/hideouts-io/iOS-Developer-Toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/hideouts-io/iOS-Developer-Toolkit/actions/workflows/ci.yml)
[![Documentation](https://github.com/hideouts-io/iOS-Developer-Toolkit/actions/workflows/docs.yml/badge.svg)](https://hideouts-io.github.io/iOS-Developer-Toolkit/)
[![Latest release](https://img.shields.io/github/v/release/hideouts-io/iOS-Developer-Toolkit?display_name=tag)](https://github.com/hideouts-io/iOS-Developer-Toolkit/releases/latest)
![Platform](https://img.shields.io/badge/platform-macOS-000000?logo=apple&logoColor=white)
![Devices](https://img.shields.io/badge/device-iPhone%20%7C%20iPad-0969da)
![Python](https://img.shields.io/badge/Python-3.10%E2%80%933.13-3776ab?logo=python&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-PySide6-41cd52)
![pymobiledevice3](https://img.shields.io/badge/pymobiledevice3-11.15.1-8250df)
[![License](https://img.shields.io/badge/license-MIT-2da44e)](LICENSE)

> **Scope:** iOS Developer Toolkit is a macOS front end for authorized Apple-device development, diagnostics, testing, backup, and evidence-preservation workflows. It does not jailbreak iOS, bypass a passcode, disable the sandbox, defeat code signing, decrypt protected traffic, or provide unrestricted filesystem access.

![iOS Developer Toolkit Home workspace](docs/screenshots/home.png)

The current interface organizes Apple-device work into 16 focused workspaces. It mounts modern DDIs, checks device and developer-service readiness, runs validated `pymobiledevice3` presets, exposes the installed command help, simulates test locations, streams three forms of device logs, captures packets, inspects and installs eligible IPAs, inventories apps, creates encrypted backups, launches an isolated UFADE acquisition, hands decrypted backups to an external MVT analysis, and builds hashed evidence cases.

The screenshots use an illustrative device name, model, version, build, and UDID. They contain no real device capture, account identifier, backup, credential, or case evidence.

Use the focused [documentation site](https://hideouts-io.github.io/iOS-Developer-Toolkit/) for quick start, architecture, safety, troubleshooting, release verification, contribution, and physical-device testing paths. This README remains the canonical complete feature and workspace reference. The [project page](https://hideouts.io/apps/ios-developer-toolkit/) provides a concise app overview.

## Contents

- [Start here](#start-here)
- [Current release additions and visual tour](#current-release-additions-and-visual-tour)
- [What the workbench covers](#what-the-workbench-covers)
- [How the service layers fit together](#how-the-service-layers-fit-together)
- [Requirements](#requirements)
- [Installation](#installation)
- [First-device walkthrough](#first-device-walkthrough)
- [Workspace guide](#workspace-guide)
  - [Home](#home)
  - [Device and DDI](#device-and-ddi)
  - [Device Capability Matrix](#device-capability-matrix)
  - [Location Lab](#location-lab)
  - [Live Logs](#live-logs)
  - [Command Center](#command-center)
  - [Installed Apps](#installed-apps)
  - [Backup](#backup)
  - [Sideload IPA](#sideload-ipa)
  - [Evidence Capture](#evidence-capture)
  - [Man Pages](#man-pages)
  - [Simulators](#simulators)
  - [Xcode Tools](#xcode-tools)
  - [Security Analysis](#security-analysis)
  - [Firmware](#firmware)
  - [Scope and Safety](#scope-and-safety)
  - [Eligible Action Palette](#eligible-action-palette)
  - [Session Activity and operation manifests](#session-activity-and-operation-manifests)
- [Developer Disk Images explained](#developer-disk-images-explained)
- [Guided command catalog](#guided-command-catalog)
- [Evidence case contents](#evidence-case-contents)
- [Command-line tools](#command-line-tools)
- [Privacy, integrity, and interpretation](#privacy-integrity-and-interpretation)
- [Troubleshooting](#troubleshooting)
- [Development and packaging](#development-and-packaging)
- [Project boundaries and credits](#project-boundaries-and-credits)
- [Contributing, support, and security](#contributing-support-and-security)
- [License](#license)

## Start here

Start with [Clone the repository and run the app](#clone-the-repository-and-run-the-app) to launch the current source in a dedicated environment with the verified Cocoa accessibility repair. If you prefer a portable application that does not require a repository checkout, use the architecture-specific downloads later in the Installation section. The GUI does not expose an interactive shell. IPython and Jedi remain source-installation tools, while the xonsh runtime is bundled because pymobiledevice3's AFC and backup services import it.

Connect an unlocked iPhone or iPad with a data-capable USB cable, tap **Trust** on the device, and select the intended target in the top-right device picker. Developer Mode and a mounted DDI are required only for workflows that use Apple developer services; basic pairing, Lockdown, apps, backups, AFC, classic syslog, and many diagnostics can work without them.

For a new device, a sensible sequence is:

1. Open **Device & DDI**, confirm the selected device, and check Developer Mode.
2. Mount the downloaded personalized DDI or install the local Xcode DDI Cryptex when a developer workflow requires it.
3. Run **Capability Matrix** to verify the exact host, trust, DDI, tunnel, and developer-service path.
4. Begin with read-oriented presets in **Command Center**.
5. Use **Live Logs**, **Installed Apps**, or **Evidence Capture** for the intended task.
6. Save sensitive output to protected local storage.
7. Stop streams, clear a simulated location, and unmount the developer image when finished.

The application executes the project-pinned binary directly. Guided values become an argument vector; the GUI does not pass them through a shell. Advanced Mode uses `shlex` to split arguments, but it does not evaluate pipes, redirects, substitutions, aliases, or shell operators.

## Current release additions and visual tour

Release `v0.3.4` combines the complete 13-workspace interface with the latest connection, streaming, packaging, and repository-readiness work:

- **Guided Command Drift** checks the live `pymobiledevice3 --help` surface for all 49 presets before a device command is run, highlighting missing routes, changed options, failed checks, and cancellations without contacting a device;
- **Action Safety** makes state boundaries explicit: local-output actions require review, device changes require a typed device-bound `RUN` phrase, and high-impact actions additionally require a current-backup acknowledgement and an `IRREVERSIBLE` phrase;
- **Create Support Bundle…** produces an opt-in local ZIP with sanitized environment, readiness, status, and command-drift metadata plus a SHA-256 manifest; it excludes device identity, captures, backups, logs, command output, credentials, and common host/network identifiers;
- **Retry Scan** performs an immediate usbmux device check, while **Reconnect & Retry…** opens a guided detection window without attempting to restart SIP-protected Apple services;
- **Connection diagnostic** records whether usbmux did not launch, failed, returned malformed output, found no devices, or returned selectable devices; its privacy-safe summary is visible in Device & DDI and included in a sanitized support bundle;
- **Selected command readiness** maps each guided Command Center action to the exact connection, trust, Developer Mode, DDI, tunnel, CoreDevice, DVT, or Web Inspector checks it needs, with a one-click route to the bounded read-only matrix;
- **Action Palette** (`⌘ K`) searches all workspaces, guided presets, utilities, and currently eligible read actions while withholding device-only operations until a physical target is selected;
- **Session Activity** correlates completed typed operations with workspace, target, transport, exact argument vector, timing, terminal status, prerequisite snapshot, output paths, and output hashes without automatically persisting raw command output;
- **Workspace Profiles** preview and import/export reviewed control defaults for team reuse without including device identity, credentials, paths, coordinates, case text, command parameters, or output;
- **MVT Analysis** validates a user-installed `mvt-ios` executable and runs a consented decrypted-backup analysis with isolated output, opt-in indicators, network access off by default, no password input, and no clean-device verdict;
- the desktop UI starts independently of the MobileBackup2 transport, and device discovery consumes output both while the child process runs and after it exits, so a fast successful `usbmux list` result is not lost before the picker is updated;
- **Demo Mode** shows a prominently labeled simulated iPhone for walkthroughs and screenshots, while deliberately withholding a selected physical-device target and disabling device operations;
- the manual **Capability Matrix** reports host, trust, Developer Mode, DDI, tunnel, DVT, CoreDevice, and related readiness as separate bounded results, then compares completed local probes across real devices and previews sanitized JSON or Markdown exports without disclosing stored device fingerprints;
- **DVT network activity** and **CoreDevice applications** are handled as long-running streams with explicit Stop controls instead of misleading finite snapshots;
- Unified Logs, classic syslog, and DVT OSLog use independent pop-out windows with raw spooling, pause, filtering, save, and explicit close behavior;
- Location Lab supports validated coordinates, saved places, offline map selection, generated routes, GPX playback, event evidence, and explicit location clearing;
- app inventory, local IPA inspection, eligible installation, encrypted MobileBackup2 workflows, isolated UFADE launch, external MVT analysis, PCAP, screenshots, crashes, and hashed evidence cases are integrated into one workbench;
- native Apple Silicon and Intel release ZIPs are built separately and verified with 133 tests, embedded CLI checks, a 138-button GUI smoke test, full-bundle architecture and deployment-floor inspection, strict code-signature validation, and one SHA-256 manifest;
- public contribution paths now include structured issues, Discussions, pull requests, CI, CodeQL, dependency review, Dependabot, private vulnerability reporting, and protected `main`.

The README contains 22 sanitized screenshots. The six views below provide a quick tour; each workspace section later in the README contains the relevant full-size image and operational walkthrough.

| Prepare the device and DDI | Observe live services | Run guided commands |
|---|---|---|
| [![Device and DDI workspace](docs/screenshots/device-and-ddi.png)](docs/screenshots/device-and-ddi.png) | [![Live Logs workspace](docs/screenshots/live-logs.png)](docs/screenshots/live-logs.png) | [![Command Center workspace](docs/screenshots/pymobiledevice3-console.png)](docs/screenshots/pymobiledevice3-console.png) |

| Simulate test locations | Create protected backups | Preserve correlated evidence |
|---|---|---|
| [![Location Lab workspace](docs/screenshots/location-lab.png)](docs/screenshots/location-lab.png) | [![Backup workspace](docs/screenshots/backup.png)](docs/screenshots/backup.png) | [![Evidence Capture workspace](docs/screenshots/evidence-collection.png)](docs/screenshots/evidence-collection.png) |

### New in v0.3.4

| Function | What it does | Safety boundary |
|---|---|---|
| Guided Command Drift | Checks the installed help surface for all 49 presets before device work and reports changed routes, options, failures, timeouts, or cancellation. | Read-only; does not run a preset or contact a device. |
| Action Safety | Classifies every guided and advanced command as read-only, host-write, device-change, or high-impact. | Device changes require a typed device-bound acknowledgement; high-impact actions additionally require backup acknowledgement and `IRREVERSIBLE`. |
| Reconnect & Retry | Opens a bounded, guided 30-second device-detection window. | Does not restart SIP-protected Apple services. |
| Real-Device Compatibility | Compares completed Capability Matrix observations across locally tested devices, builds, and connection types, then previews sanitized JSON or Markdown reports. | Local history stores a one-way fingerprint; exports omit names, raw identifiers, stored fingerprints, and local paths. |
| Guided Cases | Records authorized purpose and scope before a bounded evidence collection. | Creates local intake metadata only; collection remains explicit. |
| Investigative Live Logs | Adds references, annotated findings, reviewed findings, raw hashing, and evidence-bundle export to pop-out streams. | Keeps raw output distinct from analyst annotations and does not upload captures. |
| Keyboard-first access | Adds named controls, standard navigation, and application-wide workspace shortcuts. | Shortcuts never bypass action confirmation. |
| Sanitized Support Bundle | Creates a reviewable local ZIP with environment/readiness summaries and a SHA-256 manifest. | Excludes device identity, captures, backups, command output, credentials, and common host/network identifiers. |
| Demo Mode | Shows a local simulated iPhone for an honest product walkthrough or screenshot. | The banner identifies the simulation and no device service, command, mount, capture, backup, or location operation can run. |
| Eligible Action Palette | Searches workspaces, utilities, guided presets, and read actions that are valid for the current device and process state. | Selecting a preset opens it for review; it never runs automatically or bypasses confirmation. |
| Session Activity | Correlates completed typed operations and previews an exportable structured JSON manifest. | Session-only by default; raw output is omitted, and explicit exports can still contain identifiers and local paths. |
| Workspace Profiles | Shares reviewed DDI, guided-command, app, backup, evidence, and location-control defaults as validated JSON. | Exact preview; owner-only, no-overwrite export; import changes controls only and never runs a command. |
| Guided MVT handoff | Validates and records external MVT provenance, then analyzes one authorized decrypted backup into a new result path. | No password input; inherited password/IOC variables are removed, network is off by default, and no result is translated into a clean-device claim. |

## What the workbench covers

| Workspace | Primary purpose | DDI needed? | Important result |
|---|---|---:|---|
| **Home** | Understand the workflow and jump to a task | No | Service-layer overview and guided entry points |
| **Device & DDI** | Check Developer Mode; manage a developer image; hand off to CoreDevice, RVI, Xcode, or Instruments | For mounting and some CoreDevice details | Explicit device target, image source, and native-tool output |
| **Capability Matrix** | Test host, connection, trust, DDI, tunnel, and developer-service readiness | Only for the developer-service rows | Bounded per-capability state, evidence, remediation, and real-device comparison |
| **Location Lab** | Set a coordinate or replay a validated GPX track | Usually | Structured location-event evidence and explicit Clear |
| **Live Logs** | Open independent Unified Logs, classic syslog, and DVT OSLog windows | Only DVT OSLog | Complete raw spool plus filtered working view |
| **Command Center** | Run 49 guided commands or explicit advanced arguments | Command-specific | Validated parameters, risk label, exact preview, exit output |
| **Installed Apps** | Search the service-visible app inventory and uninstall with confirmation | No | Names, bundle IDs, versions, types, optional sizes |
| **Backup** | Run MobileBackup2, launch separate UFADE, or analyze a decrypted backup with external MVT | No | Encrypted backup, external acquisition, or isolated forensic records |
| **Sideload IPA** | Inspect a local IPA before attempting installation | No DDI for normal install | Archive, provisioning, and signature report |
| **Evidence Capture** | Correlate snapshots, timed streams, screenshots, crashes, and PCAP | Partial coverage without it | Timestamped case, coverage states, manifest, SHA-256 inventory |
| **Man Pages** | Browse 59 command routes instantly and request live help on demand | No | Version-matched syntax rather than copied examples |
| **Simulators** | Manage an explicit simulator target, apps, location, screenshots, logs, and recordings | No physical-device DDI | Separate simulator UUID and reviewed actions |
| **Xcode Tools** | Use native CoreDevice, saved-log, sysdiagnose, Instruments, and developer-image workflows | Action-specific | Explicit Apple-tool target and original artifacts |
| **Security Analysis** | Inspect authorized local evidence against attributable intelligence | No | Investigative leads, source provenance, and reviewable local reports |
| **Firmware** | Fetch or inspect IPSWs and prepare a reviewed Update or Restore | No | File-, device-, and mode-bound installation plan |
| **Scope & Safety** | Keep access and interpretation limits visible | No | Operational boundaries inside the app |

### Accessibility and keyboard-first use

The interface gives named controls and descriptions to the primary device picker, workspace navigation, command and help browsers, app inventory, capability results, reports, and the keyboard alternative to Location Lab's mouse map. The offline map is intentionally skipped in keyboard tab order; use the coordinate importer or latitude and longitude fields instead.

Use **Keyboard Shortcuts** in the window header, or press `⌘ /`, for the complete reference. The most useful shortcuts are `⌘ K` to open the eligible Action Palette, `⌘ L` to focus workspace navigation, `⌘ F` to focus contextual search, `⌘ R` to retry discovery, `⌘ 1` through `⌘ 0` to open the first ten workspaces, `⌘ ⇧ M` for Man Pages, and `⌘ ⇧ S` for Scope & Safety. `⌘ ⌥ ←` and `⌘ ⌥ →` move between workspaces. Tab, Shift-Tab, Space, Return, and Arrow keys retain their standard Qt behavior. Shortcuts never skip device-action confirmation or typed acknowledgements.

### Eligible Action Palette

![Eligible Action Palette](docs/screenshots/action-palette.png)

Press `⌘ K` or use **Action Palette** below the workspace list to search the interface without memorizing where an operation lives. The result set is computed from the current app state: host-only presets remain available while disconnected, device-only presets appear only after a physical target is selected, and actions disappear while their process controller is busy. Workspace and utility navigation is always available.

Choosing a guided preset opens Command Center with that preset selected and its exact command, prerequisites, risk, and confirmation path visible. It does not execute the command. Direct entries are limited to eligible read actions such as discovery, Developer Mode status, developer-image listing, CoreDevice or RVI details, the Capability Matrix, app inventory, backup-encryption status, Command Drift, and Man Pages help. State is checked again at activation so a device disconnect or newly busy controller cannot use a stale palette result.

### Session Activity and operation manifests

![Session Activity and structured operation manifest](docs/screenshots/session-activity.png)

**Session Activity** in the sidebar shows completed operations from typed controllers in the current app session. The journal currently covers Device & DDI and Apple handoffs, Command Center, Installed Apps, IPA inspection and installation, MobileBackup2, MVT, Evidence Capture, and live Man Pages. Periodic discovery, Command Drift's internal per-route probes, and raw live-log streams are intentionally excluded; those have their own aggregate reports or evidence sidecars.

Each record distinguishes the workspace and target from the transport, exact argument vector, start and finish timestamps, duration, terminal process outcome, exit code, process error, prerequisite-state snapshot, declared output paths, and SHA-256 plus byte count for each captured output channel. The manifest does **not** embed stdout or stderr. The UI keeps at most 250 records in memory and writes nothing automatically.

Use **Copy Selected Manifest** or **Save Selected Manifest…** only when you intend to preserve a record. A saved JSON file is created with owner-only permissions and is never overwritten. Because exact arguments and targets can include a UDID, device details, IPA or GPX paths, case locations, and other sensitive values, review the manifest before sharing it. Session Activity is separate from the sanitized support bundle, which continues to exclude command arguments and device identity.

### Local workspace profiles

Use **Export Workspace…** and **Import Workspace…** below the workspace list to share reviewed workflow defaults without copying operational data. A profile can set the default workspace, DDI source, guided-command category and preset, app-inventory and IPA-install options, backup policy, evidence coverage and duration, and non-coordinate Location Lab timing and route-builder settings.

Export shows the exact JSON before creating an owner-only file and refuses to overwrite an existing file. Import accepts only the bounded versioned schema, previews every proposed setting, refuses to apply while an operation is active, and rechecks the imported values immediately before changing the controls. It does not persist automatically, run a command, choose a device, fill a path, import an acknowledgement, or start a device action. The schema excludes device identity, credential fields, local paths, coordinates, command parameters, case text, and captured output. Profile name and description are user-supplied text; common path, account, device, and network identifier patterns are rejected, but the exact preview still must be reviewed before sharing.

### Sanitized support bundle

**Create Support Bundle…** in the window header creates a local ZIP for a bug report or support request. It is opt-in and never uploads anything. The ZIP contains toolkit and dependency versions, macOS/Python metadata, selected workspace, device count without identity, aggregate Capability Matrix states, sanitized status summaries, the sanitized Command Drift report, and a SHA-256 manifest.

It explicitly excludes device names, UDIDs, serial numbers, pairing records, backups, cases, screenshots, raw logs, PCAPs, crash reports, IPA files, command output, live-log payloads, passwords, typed confirmations, user-entered values, host names, user names, home directories, full filesystem paths, network addresses, and email addresses. The generator also redacts known connected-device identifiers and names plus common identifier, local-path, IP, MAC, and email patterns. Review the ZIP before sharing; sanitization reduces exposure but cannot make a support artifact risk-free.

![Sanitized support bundle confirmation](docs/screenshots/support-bundle.png)

Highlights of the current build:

- shared, explicit device selection across the full interface;
- a manual, read-only capability matrix with bounded subprocesses, cancellation, exact evidence, and no automatic probing;
- downloaded and local Xcode/CoreDevice DDI paths kept separate;
- fixed and GPX location simulation with bounded route generation and cleanup tracking;
- independent log windows that keep capturing while the visible view is paused;
- guided presets across device, app, logging, DVT, CoreDevice, discovery, Web Inspector, and device-action families;
- local IPA archive, provisioning, and macOS signature inspection before installation is enabled;
- searchable app inventory with optional size calculation and confirmed uninstall;
- MobileBackup2 encryption checks and new-password handling through a private helper input stream;
- isolated external UFADE validation and launch without importing its dependencies into this project;
- consent-based external MVT validation and backup analysis without accepting passwords or weakening MVT's warning model;
- a multi-source collector that retains failures as coverage evidence and hashes finalized artifacts;
- no one-click erase, restore, activation, supervision, reboot, shutdown, or nonce-changing shortcut.

## How the service layers fit together

```mermaid
flowchart LR
    Device[iPhone or iPad]
    Trust[USB pairing and Trust]
    Usbmux[usbmuxd]
    Lockdown[lockdownd services]
    Basic[AFC, apps, backup, diagnostics, syslog, PCAP]
    Mode[Developer Mode]
    DDI[Personalized DDI at /System/Developer]
    RSD[RemoteXPC / RSD tunnel]
    Dev[DVT and CoreDevice services]
    Toolkit[iOS Developer Toolkit]
    Case[Local evidence or working output]

    Device <--> Trust <--> Usbmux <--> Toolkit
    Toolkit <--> Lockdown <--> Basic
    Toolkit <--> RSD <--> Dev
    Mode --> DDI --> Dev
    Basic --> Case
    Dev --> Case
```

These layers are related but not interchangeable:

- **USB detection** means `usbmuxd` can see a paired device. It does not prove every service is available.
- **Trust** authorizes the host pairing relationship. It is separate from Developer Mode.
- **Developer Mode** enables development services after an on-device restart and confirmation.
- **A DDI** supplies the matching developer-service components. It does not grant root or bypass iOS protections.
- **RemoteXPC/RSD** is used by many modern developer services, especially on iOS 17 and later.
- **DVT/CoreDevice output** is a service-mediated view. A path such as `developer dvt ls /` is not a raw filesystem image.

## Requirements

- macOS 13 or later;
- Python 3.10 through 3.13 for this project;
- an unlocked iPhone or iPad you are authorized to test or examine;
- a data-capable USB cable;
- enough protected disk space for logs, PCAPs, backups, crash reports, and case output;
- internet access when the downloaded DDI cache must be populated or Apple TSS personalization is required;
- Xcode when using the local candidate DDI path or when iOS needs Xcode pairing before it exposes Developer Mode.

Current pinned runtime:

| Component | Version or path |
|---|---|
| Python | `>=3.10,<3.14` |
| PySide6 Essentials | `6.9.3` |
| pymobiledevice3 | `11.15.1` |
| Local Xcode candidate | `/Library/Developer/CoreDevice/CandidateDDIs/iOS_DDI.dmg` |
| Toolkit release | `0.3.4` |

The current GUI and launcher are macOS-specific. Although upstream `pymobiledevice3` supports other host platforms, this application currently depends on macOS tools and conventions such as Xcode/CoreDevice, `hdiutil`, `security`, `codesign`, `.app` bundles, and macOS user-library paths.

## Installation

### Clone the repository and run the app

Clone the current main branch:

```bash
git clone https://github.com/hideouts-io/iOS-Developer-Toolkit.git
cd iOS-Developer-Toolkit
```

Follow [development setup](CONTRIBUTING.md#development-setup) to create the Python
3.13 environment, install dependencies, build and install the verified Qt Cocoa
accessibility repair, and launch with `venv/bin/python -m ios_developer_toolkit`.
The unmodified Qt 6.9.3 Cocoa plugin can crash when accessible table cells or
filtered dialogs are destroyed. Keep this repaired environment dedicated to the
direct source launch; the legacy wrapper reinstalls dependencies and can overwrite
the repair.

The self-contained release builder compiles, verifies, and embeds this repair
automatically. Use the architecture-specific release asset described below when
you need a portable application.

### Download the native application

Each release provides two independent application bundles. Download the ZIP whose architecture matches the current Mac, plus `SHA256SUMS.txt`. The manifest published with that release is the source of truth for its exact asset sizes and SHA-256 digests.

| Mac | Release asset pattern |
|---|---|
| Apple Silicon (`arm64`) | `iOS-Developer-Toolkit-vVERSION-macOS-arm64.zip` |
| Intel (`x86_64`) | `iOS-Developer-Toolkit-vVERSION-macOS-x86_64.zip` |

Check the Mac architecture before downloading:

```bash
uname -m
```

Download the matching ZIP and `SHA256SUMS.txt` from the [latest release page](https://github.com/hideouts-io/iOS-Developer-Toolkit/releases/latest) and place them in the same directory. Verify only the archive for the current Mac; the manifest contains entries for both architectures, so checking the complete manifest after downloading only one ZIP would correctly report the other archive as missing.

```bash
toolkit_arch="$(uname -m)"
grep "macOS-${toolkit_arch}.zip" SHA256SUMS.txt | shasum -a 256 -c -
```

The expected result ends in `OK`. If it reports `FAILED`, a missing line, or a different digest, do not open that download. Delete it and download the asset and checksum file again from the release page.

Releases built by the current workflow also publish one CycloneDX SBOM per architecture and record GitHub build-provenance and SBOM attestations for each ZIP. Verify the downloaded archive against GitHub's transparency-backed attestation with the [GitHub CLI](https://cli.github.com/):

```bash
toolkit_arch="$(uname -m)"
gh attestation verify \
  "iOS-Developer-Toolkit-vVERSION-macOS-${toolkit_arch}.zip" \
  --repo hideouts-io/iOS-Developer-Toolkit
```

Current tagged releases are built and attested through GitHub Actions. A successful verification ties the ZIP digest to this repository's GitHub Actions workflow. It does not make the ad-hoc signature a Developer ID signature or an Apple notarization ticket.

The matching `iOS-Developer-Toolkit-vVERSION-macOS-ARCH.cdx.json` is both a downloadable release asset and embedded inside the app at `Contents/Resources/BOM.cdx.json`. License notices, the source-availability statement, and generated installed-package inventory are embedded at `Contents/Resources/Licenses/`.

Extract the verified ZIP in Finder, or use:

```bash
toolkit_arch="$(uname -m)"
toolkit_version="v0.3.4"
ditto -x -k "iOS-Developer-Toolkit-${toolkit_version}-macOS-${toolkit_arch}.zip" "iOS Developer Toolkit ${toolkit_version}"
```

Open the extracted folder and drag **iOS Developer Toolkit.app** into `/Applications`. The application is self-contained; Python and the pinned runtime do not need to be installed separately.

### Open the ad-hoc-signed app safely

The published bundles pass strict nested code-signature verification, but the signature is ad-hoc: it does not identify a Developer ID publisher and the app is not Apple-notarized. Gatekeeper may therefore block the first launch even when the ZIP matches the published SHA-256 value.

Use the Apple-supported per-app opening path:

1. In Finder, open **Applications** and try to open **iOS Developer Toolkit.app** once.
2. If macOS blocks it, Control-click or right-click the app and choose **Open**.
3. Review the warning and choose **Open** when that option is available.
4. If Finder still offers no Open option, open **System Settings → Privacy & Security**.
5. Scroll to the Security section, find the message that iOS Developer Toolkit was blocked, and click **Open Anyway**.
6. Authenticate through the macOS-owned prompt if requested, review the final warning, and choose **Open**.

The exception applies to this app; it does not require turning off Gatekeeper. On a managed Mac, organization policy may remove **Open Anyway** or require administrator approval. That policy has no safe local workaround—the administrator must approve the application or provide a trusted distribution path.

After moving the app to `/Applications`, the bundled code can be checked independently:

```bash
codesign --verify --deep --strict --verbose=2 "/Applications/iOS Developer Toolkit.app"
```

A successful `codesign` check confirms that the extracted bundle is internally consistent with its ad-hoc signature. It does not turn the build into a Developer ID-signed or notarized application; the release checksum is what ties the downloaded ZIP to the asset published by this repository.

Do not disable Gatekeeper globally, alter System Integrity Protection, or run broad commands such as recursive quarantine removal. If the verified app still will not open after the supported exception, retain the exact macOS warning, confirm the Mac architecture, download a fresh copy, and open a sanitized support request.

### Use a GitHub source archive

Download the source archive from the [releases page](https://github.com/hideouts-io/iOS-Developer-Toolkit/releases), extract it, and open Terminal in the extracted folder. Follow [development setup](CONTRIBUTING.md#development-setup) to prepare the repaired source environment and launch the application.

GitHub's automatically generated source ZIP and tarball are source packages. The two explicitly named macOS ZIP assets are the prebuilt applications.

### Verify the host first

```bash
sw_vers -productVersion
python3 --version
xcode-select -p
```

If Python 3.10 through 3.13 is unavailable, install a supported Python locally before launching. Dependencies belong in the project-created `venv/`; do not install this project's pinned packages globally.

If macOS warns about downloaded content, follow [Open the ad-hoc-signed app safely](#open-the-ad-hoc-signed-app-safely). Source installations and local development wrappers are also not a substitute for Developer ID signing and notarization.

### Launch and diagnostic modes

Use the dedicated repaired environment and direct launch command in [development setup](CONTRIBUTING.md#development-setup). The [verification guide](CONTRIBUTING.md#verification) lists the source checks; keep native launch and device validation separate from offscreen checks.

## First-device walkthrough

### 1. Connect and trust

1. Connect the device by USB.
2. Unlock it.
3. Tap **Trust** if iOS prompts.
4. Enter the device passcode on the device, never into this toolkit.
5. Select the intended device in the global picker.

The blue banner reports discovery state. Keep only the intended device attached during a sensitive backup, install, location test, or acquisition.

### 2. Enable Developer Mode when needed

![Developer Mode instructions](docs/screenshots/developer-mode-guide.png)

On iOS:

1. Open **Settings → Privacy & Security → Developer Mode**.
2. Turn Developer Mode on and restart when prompted.
3. After restart, unlock the device and confirm **Turn On** or **Enable**.
4. Reconnect and trust the Mac again if requested.

If the Developer Mode setting is missing, pair the device in Xcode through **Window → Devices and Simulators**, then check Settings again. Developer Mode expands the device's development attack surface; turn it off and restart after the work if it is no longer needed.

### 3. Mount the matching DDI

Open **Device & DDI**. For iOS 17 and later, choose either the downloaded personalized DDI or the local Xcode candidate. List mounted images after the operation and retain the output if the mount state matters to your case.

### 4. Verify capability readiness

Open **Capability Matrix** and run the manual check against the selected device. Review each row independently: a working Lockdown connection does not prove that Developer Mode, the DDI, an RSD tunnel, CoreDevice, DVT, or Web Inspector is ready. Resolve **Needs attention**, **Unavailable**, or **Blocked** results required by your intended workflow before continuing.

The matrix is a point-in-time readiness report, not a permanent certification. Save or copy the report when you need to document why a command was expected to work or which prerequisite remained unavailable.

### 5. Run the intended workflow

Use a guided workspace or a read-oriented Command Center preset first. The exact target, prerequisites, risk label, and argument preview are visible before execution.

### 6. Clean up

- Stop every live log, PCAP, metrics, or GPX playback process.
- Save or explicitly discard each pop-out log capture.
- Clear Location Lab state on the originally tracked device.
- Unmount the downloaded DDI or uninstall the local DDI Cryptex with the matching button.
- Protect or sanitize output before sharing it.

## Workspace guide

**Current source:** Simulators, Xcode Tools, Security Analysis, and Firmware are implemented on `main` and are absent from the `v0.3.4` source tag. Use the [current-source setup](#clone-the-repository-and-run-the-app) for these workspaces. Their availability in the packaged `v0.3.4` application has not been revalidated.

### Home

![Home workspace](docs/screenshots/home.png)

Home is the map of the application. It provides one-click entry points for preparing developer services, testing locations, running guided commands, collecting evidence, and reading advanced help. The protocol summary explains why logs, packets, processes, crash reports, and backups should be correlated rather than treated as interchangeable evidence.

### Device and DDI

![Device and personalized DDI workspace](docs/screenshots/device-and-ddi.png)

This workspace shows the selected device name, iOS/build, model, and UDID; presents the on-device Developer Mode guide; queries Developer Mode state; and keeps the two modern DDI sources distinct.

#### Downloaded personalized DDI

The recommended iOS 17+ path runs `pymobiledevice3 mounter auto-mount`. Upstream retrieves the APFS image, `BuildManifest.plist`, and trust cache when needed, stores them under:

```text
~/.pymobiledevice3/Xcode_iOS_DDI_Personalized/
```

It then requests Apple TSS personalization for the selected device and mounts the result at `/System/Developer`. The matching cleanup action is **Unmount Personalized DDI**.

#### Local Apple/Xcode DDI

![Local Xcode DDI workspace](docs/screenshots/local-xcode-ddi.png)

The local path uses:

```text
/Library/Developer/CoreDevice/CandidateDDIs/iOS_DDI.dmg
```

The toolkit attaches this outer host image read-only, validates its `Restore` payload and build manifest, asks `pymobiledevice3 cryptex auto-install --restore-dir` to personalize and install `com.apple.MobileAsset.DDI`, and detaches the host image even when an error occurs. The outer DMG itself is not uploaded directly to iOS. The matching cleanup action is **Uninstall Local DDI Cryptex**.

Both modern paths normally require Apple TSS access. A cached DDI payload does not guarantee that personalization can complete offline.

Developer Mode queries and DDI mount, list, unmount, install, and uninstall actions use the shared bounded operation controller. It drains both output channels at completion, reports launch failures and crashes distinctly, prevents periodic device refreshes from re-enabling conflicting controls, and stops an action that exceeds the 15-minute safety limit.

#### Apple developer-tool handoff

![Apple developer-tool handoff controls](docs/screenshots/xcode-handoff.png)

The final group in Device & DDI deliberately hands native work back to Apple tools:

- **CoreDevice Details** runs `xcrun devicectl device info details --device <selected UDID> --timeout 30` and displays Apple's human-readable output without treating it as a stable machine schema;
- **List RVI Interfaces** runs the installed `rvictl -l` so an existing Remote Virtual Interface can be cross-checked before packet capture;
- **Open Xcode Project…** validates an `.xcodeproj`, `.xcworkspace`, or `Package.swift` and hands it to Apple's `xed` launcher;
- **Open Result / Trace…** validates and opens an `.xcresult` or `.trace` bundle in Xcode or Instruments.

These are read-only host handoffs. They do not create a project, run tests, start a trace, create or remove an RVI, or parse proprietary Xcode result formats. CoreDevice, RVI, and `xed` handoffs have a 60-second GUI safety limit and retain the exact command and terminal result in the shared output panel.

### Device Capability Matrix

![Device Capability Matrix workspace](docs/screenshots/capability-matrix.png)

The matrix is a manual readiness check for the currently selected device. It never runs merely because a device connects or because you open the workspace. **Run Capability Matrix** starts a separate bounded worker so a slow Apple service or Python import cannot freeze the interface; **Cancel** stops the current probe and preserves every completed result.

The current matrix reports:

- the project-pinned `pymobiledevice3` runtime;
- Apple `devicectl` and `xctrace` availability through `xcrun`;
- the selected device and transport from the most recent usbmux discovery;
- pairing and Lockdown trust;
- Developer Mode state;
- mounted Developer Disk Image records;
- the iOS 17+ Remote Service Discovery/tunnel route, inferred only after a successful CoreDevice request;
- CoreDevice device-information and lock-state services;
- DVT instrumentation reachability;
- Safari Web Inspector response state.

Every row uses one of six explicit states: **Ready**, **Needs attention**, **Unavailable**, **Blocked**, **Not tested**, or **Not applicable**. Select a row to see the bounded evidence and its next step. **Copy Report** creates a plain-text snapshot for a bug report or development note; command errors redact the selected device identifier.

The **Real-Device Compatibility** tab retains a local, append-only observation only after the worker completes a Capability Matrix run against a connected device. It compares the latest observed result for each locally tested device across model, iOS version, build, connection type, and individual capabilities. The history stores a one-way device fingerprint rather than the raw UDID or device name, and it never predicts compatibility for untested hardware or builds. It lives at `~/Library/Application Support/iOS Developer Toolkit/Compatibility/real-device-observations.jsonl`.

**Export Sanitized JSON…** and **Export Sanitized Markdown…** build an exact local preview before saving an owner-only file. The exported report includes the toolkit, macOS, architecture, Python, PySide6, and `pymobiledevice3` versions plus device model, iOS version/build, connection type, probe time, states, and sanitized evidence and remediation. It omits device names, raw identifiers, and stored fingerprints, and redacts common local paths, email addresses, IPv4 addresses, and MAC addresses. The application never uploads the report; model and build metadata can still be identifying in a small fleet, so review the preview before sharing it.

The matrix does not mount a DDI, enable Developer Mode, start a tunnel daemon, change Safari settings, or unlock the device. A service being reachable at refresh time is not proof that every command in that family will succeed, and an empty Web Inspector tab list is different from a failed Web Inspector request.

### Location Lab

![Location Lab workspace](docs/screenshots/location-lab.png)

Location Lab uses Apple developer services for explicit application testing. It does not alter GPS hardware and does not claim to hide simulation from applications.

Capabilities:

- click a bundled, offline Natural Earth world map to select a coordinate without contacting a mapping service;
- import coordinates directly or extract visible coordinates from full Apple Maps, Google Maps, and `geo:` links;
- reject shortened or text-only map links instead of resolving them through an external service;
- validate finite latitude and longitude values and enforce geographic ranges;
- set a fixed simulated coordinate;
- nudge coordinate fields north, northeast, east, southeast, south, southwest, west, or northwest;
- select a nudge distance from 1 through 100,000 metres;
- save and remove named places in the local application-support folder;
- accept manual `latitude,longitude` waypoints;
- generate timestamped GPX routes using Walk, Run, Bicycle, Urban drive, Highway, or a custom speed;
- configure 1–60 second point intervals, 1–20 traversals, and forward or ping-pong travel;
- cap generated routes at 100,000 points;
- inspect a local GPX up to 64 MiB, reject DTD/entity input, require track points, validate every coordinate, and calculate SHA-256;
- report point count, timed-point count, first and last coordinates, distance, and expected duration;
- replay original timing, add bounded timing randomness, or explicitly choose fast playback;
- retain the original target identity for cleanup even if the global device picker changes;
- stop playback and issue Clear, including a retry-and-evidence path during application close;
- append structured events to `location-events.jsonl`.

Saved locations, map selections, imported coordinates, and generated routes stay local. The feature contains no address search, external geocoder, automatic route provider, location-link resolver, or anti-detection behavior. The bundled world map uses public-domain [Natural Earth 1:110m land data](https://www.naturalearthdata.com/downloads/110m-physical-vectors/).

Modern devices use `developer dvt simulate-location`; older supported paths use the legacy developer location service. Availability still depends on the selected iOS build, Developer Mode, DDI, and any required tunnel.

### Live Logs

![Live Logs workspace](docs/screenshots/live-logs.png)

Live Logs opens three independent windows, so investigators and developers can compare service views without forcing all data into a single combined stream.

![Unified Logs pop-out window](docs/screenshots/live-log-window.png)

| Window | Command family | DDI requirement | Format |
|---|---|---:|---|
| **Unified Logs** | `syslog live --format json --label` | No | Structured JSON lines from `os_trace_relay` |
| **Classic Syslog** | `syslog live-old` | No | Raw compatibility text stream |
| **DVT OSLog** | `developer dvt oslog --format json` | Yes | Structured developer-service stream |

Each window provides:

- a continuously scrolling view;
- Pause View without pausing the underlying capture;
- follow-tail control;
- literal or regular-expression filtering;
- case-sensitive filtering;
- optional local case or ticket reference stored with capture metadata;
- selected-line **Mark Finding** annotations with an explicit assessment (**Observation**, **Lead to correlate**, or **Needs corroboration**), tags, analyst note, filter context, capture byte position, and timestamp;
- a separate **Review Findings** register, so analyst annotations remain visibly distinct from raw device output;
- copy-visible, save-filtered, and save-raw actions;
- **Export Evidence Bundle** for the raw capture, metadata, findings, a readable `investigation-report.md`, and a SHA-256 inventory in one local folder;
- an explicit Stop Capture action;
- save, discard, or cancel when closing an unsaved stream.

The complete raw byte stream is spooled below `~/Library/Caches/iOS Developer Toolkit/Live Logs`. A metadata sidecar records the exact command, target UDID, timestamps, byte and line counts, exit code, process error, raw SHA-256 once finalized, investigation reference, and the number of findings. Findings are append-only local annotations in `*.findings.jsonl`; they preserve an analyst-selected visible excerpt and context but are not device-generated facts or proof of causality. `investigation-report.md` makes the same boundary explicit in the export: capture facts first, then analyst annotations and selected snippets. The responsive working view retains the latest 50,000 decoded lines and renders at most 20,000 blocks; those display limits do not truncate the raw spool.

For retained system log archives, use the applicable `syslog collect` command through Command Center/Advanced Mode and analyze the resulting `.logarchive` with Console.app or the macOS `log` tool.

### Command Center

![Command Center](docs/screenshots/pymobiledevice3-console.png)

Command Center is the low-typing interface to the pinned `pymobiledevice3` runtime. Search or filter a preset, review its description and prerequisites, fill only the required parameters, inspect the exact command, and run it directly. The **Selected command readiness** pane evaluates only the capabilities that preset needs. **Run Device Readiness Check** opens the existing bounded, read-only Capability Matrix; it does not execute the selected command or repair the device automatically. Guided and advanced commands use a typed interactive-process controller that drains both output channels at completion, distinguishes launch failure, crash, failure, success, and cancellation, and preserves the explicit **Stop** control required by streaming presets without imposing an arbitrary runtime limit. **Check Guided Command Drift** is a separate host-only preflight that calls the installed CLI's `--help` for every guided route and verifies any preset option flags such as `--out`; it does not run a preset or contact a device. Each drift route uses the shared finite-operation controller for complete output draining, a five-second timeout, cancellation, launch diagnostics, and clean sequential relaunch. The report distinguishes unavailable routes, changed option syntax, failed checks, and routes not completed before cancellation.

Every preset has a visible risk class:

- **Read-oriented** requests information or starts an observation stream.
- **Writes output** creates a host-side artifact, such as a screenshot, crash pull, or PCAP.
- **Changes device state** launches an app, opens a URL, changes a simulated location, or performs another explicit device action.

Advanced Mode accepts a `pymobiledevice3` argument string. It never invokes a shell, but it can still reach high-impact upstream commands. The workbench classifies commands before execution: read-only commands run normally; local-output commands require a review dialog; device-state changes require typing `RUN` plus the selected device's final six alphanumeric identifier characters; and restore, erase, activation, supervision, reboot, shutdown, and nonce-related actions also require a current-backup acknowledgement and typing `IRREVERSIBLE` plus that suffix. The typed phrase prevents an accidental click and binds the approval to the selected device; it does not authenticate the user, override iOS security, or make an unsafe command safe. These high-impact operations are intentionally not promoted as guided one-click actions.

Long-running commands remain attached to a visible Stop control. Stopping a process requests termination; always inspect the command output to determine whether the device or host operation completed before it stopped.

### Installed Apps

![Installed Apps workspace](docs/screenshots/installed-apps.png)

Refresh loads the app inventory for the selected trusted device. The table can search and sort by app name, bundle ID, version, build, type, and optional calculated size. It can copy a selected bundle ID and uninstall a selected app only after explicit confirmation.

Inventory and uninstall operations use the shared bounded controller, including terminal output draining, explicit launch/crash/timeout/cancellation results, and a 10-minute safety limit. The visible Stop control requests controller cancellation and retains the terminal result in the workspace output.

The inventory is held in memory unless it is included in an evidence collection. App names and bundle IDs can reveal sensitive usage or organizational information; do not publish them without review.

An empty inventory is not proof that no apps exist. It may instead indicate device lock state, pairing, service availability, filters, command failure, or incomplete visibility.

### Backup

![Backup providers workspace](docs/screenshots/backup.png)

The Backup workspace keeps three providers isolated.

#### MobileBackup2

The built-in provider supports full and reusable incremental backup state. Before starting, it can query whether persistent backup encryption is enabled and enforce an encrypted-backup policy.

If encryption is currently off and **Require encrypted backup** is selected:

1. enter and confirm a new backup password;
2. the toolkit passes it to a private helper over standard input as structured data;
3. the password is cleared from the fields;
4. it is never placed in process arguments, normal logs, or saved settings;
5. the operation becomes a full backup because encryption state changed.

Backup encryption is a persistent device setting. The toolkit never disables it automatically. Store the password securely: an encrypted backup cannot be restored without it. Do not reuse an account password or device passcode.

The GUI starts the backup helper asynchronously, validates each structured progress event, drains terminal output, and converges launch failure, worker failure, cancellation, and success on one typed result. Malformed worker output stops the operation instead of silently continuing with an unreliable progress channel. Stopping a backup asks the worker to stop and preserves visible status. Confirm the finalized backup state before depending on it for recovery or evidence.

#### UFADE External

[UFADE](https://github.com/prosch88/UFADE) remains an independent GPL-3.0 application. This toolkit does not vendor, import, patch, relicense, or redistribute it.

![External UFADE provider workspace](docs/screenshots/ufade-backup.png)

The external provider validates:

- an absolute path to a user-managed UFADE checkout;
- the presence of `ufade.py`, `LICENSE`, and `requirements.txt`;
- the expected GPL-3.0 license text and UFADE version declaration;
- a separate Python 3.11 executable;
- UFADE's required runtime imports in that isolated environment;
- a user-selected working/output directory.

After validation, **Launch UFADE** starts its own process and UI. UFADE controls device selection, passwords, acquisition type, stop behavior, and output. The toolkit does not read its passwords or acquisition data and does not terminate it when the toolkit closes.

Acquisition choices are made inside UFADE:

- **Logical** — MobileBackup2-style acquisition;
- **Logical+** — backup plus additional service-visible media, shared folders, crash reports, and optional Unified Logs;
- **Logical+ UFD** — advanced logical ZIP with a UFD descriptor;
- **PRFS** — a decrypted, filesystem-shaped logical archive assembled from service-visible data;
- **Full filesystem** — only when the device is already jailbroken; the integration supplies no jailbreak or bypass.

##### Set up and launch UFADE on macOS

UFADE must use its own Python 3.11 environment. Do not install UFADE's pinned dependencies into the iOS Developer Toolkit environment. The **Copy Setup Commands** button provides the current recommended commands:

```bash
brew install python@3.11 python-tk@3.11
git clone --recurse-submodules https://github.com/prosch88/UFADE.git
cd UFADE
python3.11 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r requirements.txt
```

Then, in **Backup → UFADE External**:

1. Choose the cloned `UFADE` folder containing `ufade.py`, `requirements.txt`, and `LICENSE`.
2. Click **Use Checkout .venv**, or select `UFADE/.venv/bin/python` manually.
3. Choose a protected working/output directory with enough free space for the intended acquisition.
4. Click **Validate Installation** and resolve every missing-file, Python-version, submodule, or import error.
5. Connect, unlock, and trust only the intended device, then click **Launch UFADE**.
6. Select the acquisition and answer password prompts inside UFADE. Use UFADE's own progress and stop controls.

The selected toolkit device is shown only as a cross-check; UFADE performs its own discovery and device selection. Closing iOS Developer Toolkit does not stop the separately launched UFADE process. UFADE output may contain decrypted backups, app-shared data, logs, device identifiers, and account content, so keep it outside the source checkout on access-controlled storage.

Use UFADE's own documentation to assess version compatibility, licensing, dependencies, and the forensic meaning of each output format.

#### MVT Analysis

[MVT](https://github.com/mvt-project/mvt) is an independent forensic research tool intended for consented mobile-device analysis. It remains separately installed under the MVT License; the toolkit does not bundle, import, patch, update, relicense, or redistribute it.

![Guided external MVT backup analysis](docs/screenshots/mvt-analysis.png)

The guided handoff validates the selected `mvt-ios` executable asynchronously, records its resolved path, version, and SHA-256, and disables automatic MVT version and indicator update checks for a reproducible run. Choose one decrypted iTunes-style backup containing `Manifest.db` and `Info.plist`, a new output path that does not exist, and optional `.stix`, `.stix2`, or `.json` indicator files. An encrypted backup is rejected with instructions to prepare a protected decrypted working copy outside the toolkit.

The toolkit has no MVT password field. It removes inherited MVT backup-password, implicit IOC, VirusTotal-key, profiling, and hashing variables before starting the external process. MVT receives an isolated temporary configuration directory that is deleted when the process completes. Network access is off by default; enabling it can allow shortened-URL resolution and other MVT requests. The selected source backup is never modified by the toolkit, and MVT must create a fresh result directory outside that source.

Both acknowledgements are required: the operator must own the backup or have explicit authorization and consent, and must accept that successful completion or no findings does not prove that a device is clean, safe, uncompromised, or never targeted. The toolkit displays and records process outcome but does not parse MVT output into a verdict. Public indicators may be incomplete or stale; high-risk cases require qualified forensic support and appropriate non-public threat intelligence.

##### Install and run MVT on macOS

The **Copy Setup Commands** button follows MVT's separate-installation approach:

```bash
brew install python3 pipx sqlite3
pipx ensurepath
pipx install mvt
```

Then, in **Backup → MVT Analysis**:

1. Click **Find Installed** or choose an absolute `mvt-ios` path, then click **Validate Installation**.
2. Choose the authorized decrypted backup. If the backup is encrypted, follow the [official decryption and backup-check guide](https://docs.mvt.re/en/latest/ios/backup/check/) outside this app; never place its password in a command, issue, or support bundle.
3. Choose a parent for a new result folder. Existing paths and locations inside the source backup are rejected.
4. Optionally select reviewed STIX2/JSON indicators, Fast mode, MVT hashing, or explicit network access.
5. Read and select both required acknowledgements, review the complete launch confirmation, and start the analysis.
6. Use **Stop** to request termination. A stopped or failed output directory is partial and must not be interpreted as a completed analysis.
7. Review MVT's `command.log`, structured records, alerts, timeline, hashes, tool version, and indicator provenance directly. Protect the output before sharing it.

### Sideload IPA

![Sideload IPA workspace](docs/screenshots/sideload-ipa.png)

Selecting an IPA starts host-side inspection before the install control can be enabled. The inspector:

- rejects absolute, parent-traversal, duplicate, ambiguous, and unsafe archive paths;
- locates the main `.app` and reads its `Info.plist`;
- extracts into a protected temporary directory;
- decodes `embedded.mobileprovision` with the macOS `security` tool when present;
- verifies the extracted app through macOS `codesign --verify --deep --strict`;
- reports bundle ID, display name, version, build, executable, signature status, team, certificate authorities, provisioning UUID, expiration, device count, debugging entitlement, and all-device provisioning state where available;
- keeps installation disabled when the signature is missing or invalid.

After inspection, choose normal installation or **Install as developer package** and confirm the operation. Inspection and installation use the same bounded operation lifecycle as other finite toolkit actions: terminal output is drained, launch failures are explicit, installation can be cancelled, inspection is limited to five minutes, and installation is limited to 15 minutes. The toolkit does not sign, patch, re-sign, decrypt, or repair the IPA. Stock iOS still enforces package integrity, provisioning, trust, device eligibility, entitlements, and any App Store DRM. A DDI does not bypass those policies.

Successful installation refreshes the Installed Apps inventory. Removal is a separate confirmed action in that workspace.

### Evidence Capture

![Evidence Capture workspace](docs/screenshots/evidence-collection.png)

Evidence Capture starts with an optional guided case intake. Start with **Run Device Readiness Check** to launch the existing bounded, read-only Capability Matrix for the selected device, then enter a title and a local-purpose note, acknowledge that you own the device or are authorized to examine it, and create the case. The readiness shortcut does not mount images, change device settings, start a capture, or write device data; it opens the full matrix so every prerequisite and its remediation remain visible. The intake is stored locally as `case-intake.json`; it records the selected UDID, creation time, authorization acknowledgement, title, and purpose without transmitting anything.

Start collection from an active guided case to attach the normal bounded snapshot, stream, manifest, and hash workflow to that folder. A guided case finalizes once; create another case for another collection. The standard **Start Evidence Collection** path remains available when an intake is not needed and creates a timestamped case immediately.

Every run includes the core snapshot set and can add timed streams or larger artifacts.

Core snapshots:

- connected-device inventory;
- Lockdown device information;
- mounted developer images and installed Cryptex inventory;
- diagnostics service information;
- known MobileGestalt values;
- IORegistry;
- one battery snapshot;
- installed apps;
- process inventory;
- configuration and provisioning profiles;
- crash-report inventory;
- AFC media-root listing;
- DVT device information;
- DVT detailed process snapshot;
- DVT root service-view listing.

Optional scope:

- classic syslog stream;
- DVT structured OSLog stream;
- device-side network PCAP;
- current device screenshot;
- complete crash-report pull.

The collector retries failed snapshots once, keeps the final artifact and a complete per-attempt command log, records semantic validation failures, and distinguishes required identification failures from optional coverage gaps. Its typed GUI controller reassembles JSON events across arbitrary output chunks, drains terminal output, and records launch, protocol, cancellation, crash, and exit outcomes explicitly.

**Stop/Finalize** sends a graceful stop request and gives the collector up to two minutes to close streams, write `manifest.json`, and regenerate `SHA256SUMS.txt`. Closing the application while a collection is active waits for that finalization instead of immediately killing the worker. If finalization is not confirmed, the guided case remains active for review or retry rather than being labeled complete.

### Man Pages

![Man Pages and Possibilities workspace](docs/screenshots/man-pages.png)

The Man Pages browser indexes 59 top-level and nested command routes. Selecting a route is immediate and does not start a process or contact the device. Click **Refresh Live Help** when you want the project-local executable's verbatim `--help` output. The shared finite-operation controller drains output at completion, accepts help written to either output channel, supports cancellation and clean relaunch, and stops a request automatically after 15 seconds so the page cannot remain stuck on “Loading live help.” Successful results are cached for the current app session. You can also copy the command prefix or send it to Command Center's Advanced Mode.

This is the safest source for exact syntax in the installed environment. A command listed by the client is still not proof that the selected device build advertises the corresponding Apple service.

The index covers activation, AFC, apps, backup, Bluetooth logging, Bonjour, companion, crash, Cryptex, developer services, diagnostics, IDAM, Lockdown, mounter, notifications, PCAP, power assertions, processes, profiles, provisioning, RemoteXPC, restore, SpringBoard, syslog, usbmux, Web Inspector, version, DVT, CoreDevice, DebugServer, accessibility, WDA, and other installed families.

#### Advanced command interpretation

The command catalog tells you what the installed client can request. Interpret its output according to the Apple service layer that produced it:

| Layer | Examples | Correct interpretation |
|---|---|---|
| Lockdown services | AFC, Installation Proxy, MobileBackup2, diagnostics, syslog, profiles | Apple-defined views available through the pairing relationship; not root or unrestricted storage access. |
| RemoteXPC / RSD | `remote`, CoreDevice, modern display, HID, and location services | A transport and service-discovery layer; an advertised service can still reject a request or be absent on a particular build. |
| DVT / DTX | Sysmon, graphics, energy, OSLog, notifications, CoreProfile | Instruments-like developer telemetry that generally depends on Developer Mode, a compatible DDI, and the required tunnel. |
| Packet and log capture | PCAP, syslog, OSLog, Bluetooth HCI | Complementary observations with independent encryption, retention, permission, and visibility limits. |
| Process control | Launch, signal, kill, DebugServer | Runtime-changing operations that remain constrained by Apple service authorization. |
| Web automation | Web Inspector, CDP, WDA | Features requiring explicit device settings or a correctly signed WebDriverAgent; not arbitrary application automation by default. |
| Restore and profile management | IPSW, erase, supervision, activation, profile installation | High-impact administrative operations requiring exact authorization, current syntax, backups, and a verified recovery plan. |

### Simulators

Choose a simulator explicitly in **Simulators**. Its UUID selector is separate from the physical-device picker, and its actions use Apple's installed `simctl` tools. The workspace can boot, shut down, show, or erase a selected simulator; change its appearance; list, install, launch, terminate, or remove simulator apps; and open a URL. State-changing actions retain their review and confirmation path.

For location testing, set a validated coordinate or choose a local GPX track. Playback can follow recorded timestamps or a chosen fixed interval. **Stop and Clear Location** ends playback and clears the location tracked by this app; location changes made by other applications cannot be detected. Capture a PNG, open the simulator's Unified Log viewer, or save a bounded Instruments `.trace` using an installed template. These are simulator workflows, separate from physical-device acceptance.

### Xcode Tools

**Xcode Tools** has its own explicit CoreDevice target selector for devices returned by the installed Apple toolchain, including reachable network targets. Review that target before requesting details or app inventory, installing a device `.app`, launching an app, or opening a URL. The existing IPA workflow remains in **Sideload IPA**.

The workspace can collect a saved `.logarchive` or sysdiagnose, read a selected saved log archive, open an artifact in the appropriate Apple application, and record an Instruments `.trace` with a chosen template and duration. It also exposes logging-XML export, the preferred iOS DDI, reviewed host-DDI updates, and verbatim help from installed `devicectl`, `simctl`, and `xctrace`. Availability depends on the installed Xcode version, selected target, and action prerequisites; inspect the exact operation and output rather than treating a listed action as a successful collection.

### Security Analysis

**Security Analysis** examines authorized local evidence: a decrypted iOS backup, unpacked sysdiagnose, an imported file or folder, or existing MVT results. Its acquisition shortcuts open the existing Backup, Evidence Capture, or external MVT workflow; selecting an evidence type does not perform an acquisition.

Import JSON or supported STIX indicators, or explicitly choose **Update Selected Source** to fetch a curated public intelligence source. STIX support is limited to equality/OR expressions. Evidence stays local, and the recorded source digest identifies the intelligence bytes rather than providing a signature or a trust verdict. Review findings and their supporting artifacts, then export JSON, CSV, or HTML; **Redact private export values** is selected initially. Matches are investigative leads, and a non-detection does not establish a clean device.

### Firmware

**Firmware** combines an Apple firmware catalog with a local IPSW library. Select a physical target or query a recovery device, fetch the relevant catalog, and choose a download or existing IPSW. Downloads have progress, cancellation, and validated resume state. Inspect the manifest and integrity results before preparing an installation; a catalog hash comparison establishes byte consistency with that catalog, not a safety verdict.

**Update — retain device data** and **Restore — erase all device data** are distinct reviewed plans bound to the selected target, IPSW, and mode. The board/build signing check uses synthetic identity values; the installer must still obtain the actual device-specific ticket. Update never silently falls back to Restore. Installation requires a fresh readiness check and explicit target/mode confirmation, and the normal close action is blocked while installation is active. The pinned firmware helpers require macOS 14 or later; the rest of the toolkit retains its documented macOS 13 floor.

### Scope and Safety

![Scope and Safety workspace](docs/screenshots/scope-and-safety.png)

The final workspace states the application's boundaries where they are visible during use:

- the app is a guided macOS workbench, not a jailbreak;
- a personalized DDI is a device-specific developer-service payload;
- a DVT listing is not unrestricted filesystem acquisition;
- TLS, process, app, DNS, profile, and endpoint observations require context;
- a failed command is a coverage gap, not proof of absence;
- Developer Mode, mounted images, logging, and location simulation can change device state or create sensitive artifacts;
- destructive upstream command families are documented through live help but not promoted as guided presets.

## Developer Disk Images explained

A Developer Disk Image supplies Apple device-side components used by developer and diagnostic services. The image must match the supported device generation and, on modern iOS, be personalized for the specific device.

| Generation | Typical image | Toolkit path |
|---|---|---|
| iOS below 17 | `DeveloperDiskImage.dmg` plus matching `.signature` | Supported upstream; not the main GUI workflow |
| iOS 17 and later | APFS image, build manifest, and trust cache | Downloaded personalized mount or local Xcode Cryptex install |

Modern personalization uses identifiers and a nonce obtained from the selected device. Apple TSS returns a device-specific personalization manifest, and the result is mounted as a developer image at `/System/Developer`.

What mounting a DDI can enable:

- DVT device and process instrumentation;
- developer OSLog streaming;
- CoreDevice queries;
- screenshots through developer services;
- simulated location services;
- developer-service filesystem listings;
- other services explicitly exposed by the device build.

What mounting a DDI does not do:

- grant root;
- bypass a passcode or Secure Enclave;
- disable app sandboxing or entitlements;
- decrypt protected data or traffic;
- make an invalid IPA installable;
- turn a developer-service view into physical or full-filesystem acquisition;
- guarantee every client-side command exists on every iOS build.

## Guided command catalog

The current Command Center contains 49 presets in six categories.

| Category | Count | Presets |
|---|---:|---|
| **Device Basics** | 13 | Connected devices; Lockdown overview; activation state; Developer Mode status; diagnostics overview; battery; IORegistry; MobileGestalt; processes; configuration profiles; provisioning profiles; screen orientation; Home Screen icon metrics |
| **Apps & Files** | 6 | Installed apps; one-app query; AFC directory; DVT path; crash inventory; crash pull |
| **Logging & Capture** | 4 | Live syslog; DVT Unified Logging; network PCAP; Bluetooth HCI capture |
| **Developer & DVT** | 19 | DVT device, process, app, network, PID, energy, system/process metrics, graphics, notifications, KDebug, screenshot; CoreDevice information, display, lock, processes, apps; mounted images; personalization identifiers |
| **Web & Discovery** | 3 | RSD discovery; RemoteXPC browsing; Safari and WebView tabs |
| **Device Actions** | 4 | Launch app; open URL; set location; clear location |

Presets minimize typing, not judgment. The displayed prerequisites and risks are part of the operation, and the exact argument preview should be retained when reproducibility matters.

## Evidence case contents

A finalized case follows this shape:

```text
ios-case-YYYYMMDDTHHMMSSZ-<udid-suffix>/
├── case-intake.json             # optional guided title, scope, target, and acknowledgement
├── artifacts/
│   ├── crashes/                 # optional
│   ├── network.pcap             # optional
│   └── screen.png               # optional
├── snapshots/
│   ├── afc-root.txt
│   ├── apps.json
│   ├── battery.json
│   ├── crash-list.txt
│   ├── cryptex-list.json
│   ├── diagnostics-info.json
│   ├── dvt-device-information.json
│   ├── dvt-root-listing.txt
│   ├── dvt-sysmon-processes.txt
│   ├── ioregistry.json
│   ├── lockdown-info.json
│   ├── mobilegestalt.json
│   ├── mounter-list.json
│   ├── processes.txt
│   ├── profiles.json
│   ├── provisioning.txt
│   ├── usbmux.json
│   └── *.command.log
├── streams/
│   ├── dvt-oslog.txt            # optional
│   ├── pcap-metadata.txt        # optional
│   └── syslog.txt               # optional
├── manifest.json
└── SHA256SUMS
```

`manifest.json` records the toolkit and `pymobiledevice3` versions, target UDID, selected options, timestamps, commands, output paths, attempts, exit codes, and status for each step. `SHA256SUMS` inventories finalized files.

Hashes help detect later change; they do not by themselves prove when, where, or by whom evidence was acquired. Preserve the original case on protected storage, document custody separately, and analyze a verified copy.

Collector exit status:

| Exit | Meaning |
|---:|---|
| `0` | Required steps completed and no optional coverage failed |
| `2` | Case finalized with one or more optional gaps |
| `1` | Fatal setup or required target-identification failure |

## Command-line tools

The virtual environment exposes four entry points:

```bash
venv/bin/ios-developer-toolkit
venv/bin/ios-developer-collect --help
venv/bin/ios-local-ddi --help
venv/bin/ios-ipa-inspect --help
```

### Evidence collector

```bash
venv/bin/ios-developer-collect \
  --udid 00008110-0000000000000000 \
  --output-root "$PWD/cases" \
  --duration 300 \
  --include-syslog \
  --include-oslog \
  --include-pcap \
  --include-screenshot \
  --include-crash-pull
```

To attach collection to a guided case created in the app, use that case folder instead of `--output-root`:

```bash
venv/bin/ios-developer-collect \
  --udid 00008110-0000000000000000 \
  --case-directory /absolute/path/to/ios-case-YYYYMMDDTHHMMSSZ-UDIDSUFFIX \
  --duration 300 \
  --include-syslog
```

`--output-root` and `--case-directory` are mutually exclusive. A supplied guided case must contain a valid `case-intake.json`, match the selected UDID, and not already contain `manifest.json`.

Use only the optional flags needed for the task. PCAP, screenshots, app lists, crash reports, profiles, and logs can contain private information.

### Local Xcode DDI installer

```bash
venv/bin/ios-local-ddi \
  --candidate /Library/Developer/CoreDevice/CandidateDDIs/iOS_DDI.dmg \
  --udid 00008110-0000000000000000
```

### IPA inspector

```bash
venv/bin/ios-ipa-inspect /absolute/path/to/Application.ipa
```

The CLI inspector reports local package state; it does not install or repair the IPA.

## Privacy, integrity, and interpretation

### Sensitive material

Treat these outputs as potentially sensitive:

- UDIDs, serials, pairing metadata, device names, and OS/build information;
- app and provisioning-profile inventories;
- URLs, hostnames, IP addresses, packet payloads, and Bluetooth traffic;
- Unified Logs, classic syslog, DVT logs, process lists, and crash reports;
- screenshots, AFC listings, GPX routes, and simulated coordinates;
- MobileBackup2 and UFADE acquisitions;
- MVT source backups, indicator files, command logs, and analysis results;
- IPA provisioning records and signing identities.

The repository `.gitignore` excludes the toolkit's common backup, case, capture, crash, log, packet, GPX, UFADE, MVT, DDI, certificate, profile, and IPA artifact patterns. That is a publication guard, not an access-control system. Store evidence outside a public checkout when possible, restrict filesystem permissions, encrypt sensitive archives, and review every staged file before committing.

### Capability is not observed behavior

| Observation | Supported conclusion | Unsupported shortcut |
|---|---|---|
| A DDI mounted | Developer services may now be available | The device is jailbroken or compromised |
| A process or app appears | The queried service reported it at that time | It performed a specific malicious action |
| A hostname appears in PCAP or logs | Traffic or text referenced that hostname | Ownership, purpose, or compromise without correlation |
| A profile appears | The profile service reported installation metadata | Who authorized it or how it was used without provenance |
| A DVT root path is listed | The DVT service exposed a path view | Raw, complete filesystem access |
| A command returned no data | The request produced empty output | The data or activity does not exist |
| A command failed | That collection path lacked coverage | The device is clean or the feature is absent |

Correlate timestamps and independent sources. Logs, network packets, processes, apps, profiles, crash reports, and backups answer different questions.

### Device-changing operations

Mounting a DDI, enabling Developer Mode, installing or uninstalling an app, changing backup encryption, creating a backup, launching an app, opening a URL, and simulating location all change device or host state. Obtain authorization, preserve pre-change state when relevant, and record the action.

## Troubleshooting

### No device detected

- click **Retry Scan** for an immediate usbmux check, or **Reconnect & Retry…** for a guided 30-second detection window;
- use a known data-capable cable and direct USB port;
- unlock the device and keep its Home Screen visible before reconnecting;
- on a USB-C iPhone or iPad, review **Settings → Privacy & Security → Wired Accessories** and allow the connection while unlocked;
- accept **Allow accessory to connect** on macOS, then accept **Trust** on iOS; Finder can also expose the device-level **Trust** action;
- reconnect after the trust prompt completes;
- close competing tools that may be holding device services;
- run `venv/bin/pymobiledevice3 usbmux list` and retain its error output;
- verify the selected device when more than one is connected.

The toolkit does not use `sudo`, delete pairing records, or restart SIP-protected Apple discovery agents or the root-owned `usbmuxd` service. If the iPhone is absent from both the macOS USB device tree and `usbmux list`, resolve the physical data connection before changing DDIs, tunnels, or developer services.

If `usbmux list` returns a device but the picker remains empty, use **Retry Scan** once more, then create a sanitized support bundle. The scanner retains stdout and stderr that become available only when its child process exits; the support bundle records the redacted connection state without including your UDID, pairing record, or command output.

### Developer Mode is missing

- pair the device in Xcode through **Window → Devices and Simulators**;
- wait for Xcode's device preparation to complete;
- check **Settings → Privacy & Security** again;
- restart and complete the post-restart confirmation on the device.

### Personalized DDI does not mount

- confirm Developer Mode is enabled, not merely visible;
- verify that the device is unlocked and trusted;
- check internet access to the payload source and Apple TSS;
- open **List Mounted Images** before retrying;
- inspect the full command output for service, tunnel, version, personalization, or cache errors;
- do not substitute a random legacy DDI for a modern personalized image.

### Local Xcode DDI is unavailable

```bash
ls -l /Library/Developer/CoreDevice/CandidateDDIs/iOS_DDI.dmg
xcode-select -p
```

Install or update Xcode if the candidate is absent. The toolkit requires the expected `Restore` contents and rejects an incomplete or wrong container.

### A DVT/CoreDevice command fails

- confirm Developer Mode and DDI state;
- establish the modern tunnel when required by the installed `pymobiledevice3` command;
- treat **DVT network activity** and **CoreDevice applications** as streams: let them run for the intended observation window, then use **Stop**;
- read the corresponding live Man Page;
- remember that client syntax can exist even when an iOS build does not advertise the service;
- keep the failure as a coverage result.

### IPA inspection or installation fails

- treat archive-path and signature failures as package problems, not installer problems;
- confirm that the provisioning profile is current and includes the target device where required;
- confirm certificate trust, entitlements, team identity, and app identifier;
- do not expect a DDI to repair signing or bypass DRM;
- inspect the complete host and device error rather than repeatedly retrying.

### Backup does not start

- unlock and trust the device;
- verify free space and permissions on the destination;
- check encryption state explicitly;
- confirm and securely retain a new encryption password before enabling it;
- use a new destination to distinguish corrupt incremental state from a device-service failure;
- remember that changing encryption forces a full backup.

### Live Logs becomes visually busy

- pause the view; raw capture continues;
- apply a literal or regex filter;
- save the filtered view only as an analysis derivative;
- use Save Raw for the complete capture and metadata;
- stop and close the window cleanly to make the save/discard decision explicit.

## Development and packaging

### Repository layout

```text
.
├── ios_developer_toolkit/
│   ├── app.py                  # PySide6 workbench and workflow orchestration
│   ├── action_palette.py       # searchable state-eligible navigation and actions
│   ├── action_safety.py        # typed confirmation policy for state-changing actions
│   ├── backup_process.py       # password-safe backup-worker lifecycle controller
│   ├── backup_protocol.py      # dependency-free backup request/event schema
│   ├── backup_worker.py        # MobileBackup2 worker and password-input protocol
│   ├── capability_matrix.py    # typed readiness catalog, probes, and result validation
│   ├── capability_matrix_worker.py # bounded NDJSON capability worker
│   ├── case_workflow.py        # guided evidence-case intake and validation
│   ├── catalog.py              # evidence snapshot catalog and mutation classification
│   ├── collector.py            # case creation, streams, retries, manifest, hashes
│   ├── command_catalog.py      # guided presets and live-help routes
│   ├── collection_process.py   # evidence-worker lifecycle and graceful finalization
│   ├── collection_protocol.py  # validated collector JSON-line events
│   ├── device_compatibility.py # redacted local real-device readiness history
│   ├── file_integrity.py       # shared streaming file SHA-256 helper
│   ├── gui_pages.py            # stateless Home, Live Logs, Safety pages and styling
│   ├── installed_apps.py       # app inventory validation and formatting
│   ├── interactive_process.py  # typed user-stoppable process lifecycle controller
│   ├── ipa_inspector.py        # safe IPA extraction, provisioning, signature checks
│   ├── live_logs.py            # independent raw-spooling log windows
│   ├── local_ddi.py            # local Xcode candidate/Cryptex workflow
│   ├── location_lab.py         # coordinates, GPX, routes, saved places, evidence
│   ├── models.py               # typed device and collection models
│   ├── mvt_connector.py        # external MVT provenance, request, and isolation policy
│   ├── operation_history.py    # session journal, output digests, and explicit JSON export
│   ├── entrypoint.py           # packaged internal CLI and worker dispatch
│   ├── qt_process.py           # typed, bounded finite-process lifecycle controller
│   ├── runtime.py              # source/frozen commands and device environment
│   ├── ufade_connector.py      # isolated external UFADE validation and launch
│   ├── xcode_handoff.py        # validated CoreDevice, RVI, project, and artifact handoffs
│   └── assets/
├── .github/workflows/          # native Intel and Apple Silicon release builds
├── docs/screenshots/           # sanitized current-interface captures
├── macos/                      # wrapper executable, Info.plist, and icon
├── packaging/                  # pinned PySide6 deployment configuration
├── scripts/                    # self-contained native release builder
├── script/build_and_run.sh     # legacy wrapper; use the repaired source setup
├── tests/                      # core, capability, and packaged-runtime tests
├── pyproject.toml              # package metadata and pinned dependencies
└── LICENSE
```

### Run the verification suite

```bash
venv/bin/python -m unittest discover -s tests -v
venv/bin/python -m compileall -q ios_developer_toolkit
venv/bin/python -m ios_developer_toolkit.collector --help
venv/bin/python -m ios_developer_toolkit.local_ddi --help
venv/bin/python -m ios_developer_toolkit.ipa_inspector --help
QT_QPA_PLATFORM=offscreen venv/bin/python -m ios_developer_toolkit --toolkit-internal-smoke-test
```

The final check validates GUI actions offscreen. Follow [development setup](CONTRIBUTING.md#development-setup) for a native launch from the repaired environment; do not run launch or device checks during an active capture, collection, or backup.

Build the focused documentation site with its isolated pinned dependency:

```bash
venv/bin/python -m pip install --requirement requirements/docs.txt
venv/bin/python -m mkdocs build --strict --clean
```

Documentation pushes and pull requests validate the site without publishing it. Publishing requires an authorized manual dispatch of the documentation workflow from `main` and human approval in the protected `github-pages` environment.

Physical-device validation is opt-in and is not required for pull requests. Use the [physical-device test protocol](docs/PHYSICAL_DEVICE_TEST_PROTOCOL.md) to separate USB, usbmux, CoreDevice, Developer Mode, DDI, tunnel, DVT, and state-changing checks; publish only sanitized results.

### Swift feature parity

The local Python implementation now includes Firmware, Security Analysis, Simulators and Xcode Tools, plus native log artifacts, selected local developer images, CoreDevice DDI preparation, app launch/filter controls and reviewed Swift profile import. The [Swift/Python comparison](docs/swift-python-parity.md) lists the differences, implementation coverage and remaining runtime checks. Firmware helpers require macOS 14; the rest of the application retains macOS 13 support.

### Release model

The release workflow builds natively on separate Apple Silicon and Intel GitHub-hosted macOS runners. Each job creates a self-contained PySide6/Nuitka `.app`, runs the full unit test suite, verifies the embedded pymobiledevice3 command, checks the internal worker route, runs the offscreen GUI smoke test, verifies live help and a synthetic external-adapter lifecycle from inside the app, verifies the native launcher architecture, and checks the architecture and macOS deployment floor of every bundled Mach-O file. It also embeds third-party notices and a CycloneDX SBOM with the serial number required for GitHub attestation, applies an ad-hoc signature, and uploads an architecture-labeled ZIP and SBOM. The release job publishes both architectures with one SHA-256 inventory and creates GitHub build-provenance and SBOM attestations for each ZIP.

The builder requires `MACOSX_DEPLOYMENT_TARGET=13.0`. It rejects application executables, libraries, extensions and framework slices that require a newer macOS version or omit the native release architecture. The exact two manifest-validated optional firmware helpers are verified separately as universal binaries with a macOS 14 floor; the Firmware workspace refuses them on macOS 13. A component may support an older minimum because the application still advertises macOS 13 as its supported floor. PySide6 is pinned to the newest validated line whose actual Shiboken load commands satisfy that floor; wheel filenames alone are not treated as compatibility evidence. Local release builds should use a Python toolchain capable of producing macOS 13-compatible binaries; GitHub release CI supplies the target explicitly.

The artifacts are not universal binaries: choose the ZIP matching `uname -m`. They are also not Developer ID signed or Apple-notarized because this repository has no release signing identity. A future signing upgrade should use a narrowly scoped Developer ID Application certificate, hardened runtime, Apple notarization, and stapling without changing the two-architecture verification gates.

Each bundle also includes the source-built Qt 6.9.3 Cocoa plugin with the
two accessibility ownership guards, packaged for the app's native architecture.
The plugin producer verifies both architecture slices before Nuitka selects and
relocates the matching slice. Packaging requires native selection and
dialog teardown checks, binds the final signed plugin to its manifest and SBOM,
and emits the corresponding Qt source archive beside the ZIP. Its build recipe,
patch, and licenses are retained with that source.

Windows and Linux would require a separate host implementation or deliberately isolated adapters for discovery, pairing, filesystem paths, DDI acquisition, local signature inspection, packaging, and platform-specific dependencies. Copying the macOS wrapper is not a cross-platform port.

## Project boundaries and credits

- [`pymobiledevice3`](https://github.com/doronz88/pymobiledevice3) supplies the Apple-device protocol implementation and command surface.
- [`DeveloperDiskImage`](https://github.com/doronz88/DeveloperDiskImage) supplies the downloadable modern DDI payload used by upstream auto-mount.
- [Apple Developer Mode documentation](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device) describes the on-device security workflow.
- [`UFADE`](https://github.com/prosch88/UFADE) is supported only as a separately installed and independently licensed external provider.
- [`MVT`](https://github.com/mvt-project/mvt) is supported only as a separately installed external analysis provider under its own license and warning model.
- [`ostrace`](https://github.com/BerkayCaglar/ostrace) informed live-log interaction design; no GPL source is copied, imported, or linked into this MIT project.
- [`LocationSimulator`](https://github.com/Schlaubischlump/LocationSimulator) informed the offline map/teleport workflow. Its GPL source is not copied or linked, and its public backend does not support iOS 17 or later.
- [Natural Earth](https://www.naturalearthdata.com/) provides the public-domain 1:110m land geometry rendered into the bundled offline Location Lab map.
- The project logo is stored at `ios_developer_toolkit/assets/iosdevtoolkit.png` and appears in the application and this README. The macOS Dock icon is `macos/iOSDeveloperToolkit.icns`; the documentation logo, favicon, and [GitHub social-preview image](docs/assets/social-preview.png) use the same supplied branding pack.

The release-critical dependency versions, declared licenses, source links, generated inventory, and redistribution boundary are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). [SOURCE_AVAILABILITY.md](SOURCE_AVAILABILITY.md) identifies the matching tagged project source and bundled-component upstream sources. Each packaged app carries its own copies of both documents and the license files supplied by the installed Python distributions.

Location Lab uses the pinned `pymobiledevice3` developer-service commands and this project's own map interaction, link parsing, validation, route, cleanup, and evidence code. Modern devices use the DVT path instead of the incompatible public LocationSimulator backend.

Apple, iPhone, iPad, iOS, macOS, and Xcode are trademarks of Apple Inc. This project is independent and is not affiliated with or endorsed by Apple.

Use the toolkit only on devices and data you own or are explicitly authorized to test, administer, develop against, or examine.

## Contributing, support, and security

Everyone is welcome to fork the repository, discuss ideas, report reproducible problems, and submit focused pull requests. Contributions from first-time and experienced iOS developers, testers, incident responders, and documentation writers are welcome within the project's authorization and privacy boundaries.

- Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing code or a new device workflow.
- Use [GitHub Discussions](https://github.com/hideouts-io/iOS-Developer-Toolkit/discussions) for setup and compatibility help, following [SUPPORT.md](SUPPORT.md).
- Open a structured [bug report](https://github.com/hideouts-io/iOS-Developer-Toolkit/issues/new?template=bug_report.yml) or [feature request](https://github.com/hideouts-io/iOS-Developer-Toolkit/issues/new?template=feature_request.yml) when appropriate.
- Report vulnerabilities privately under the [security policy](SECURITY.md); never place sensitive device or evidence data in a public issue.
- Cite the project with the repository's [CITATION.cff](CITATION.cff) metadata when it supports published research.

## License

This repository's original code is released under the [MIT License](LICENSE). External tools, bundled runtimes, and upstream dependencies retain their own licenses; review [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) before redistributing a prebuilt or modified application.
