# Nexus

Nexus is one Windows shell. One process, one window stack, one config. It sits on top of Windows and draws the island, the dock, Spotlight, and Exposé itself.

The binary is `nexus-os.exe`. A session mutex (`Local\NexusOS.Session`) keeps a second copy from starting. Fail-safe is **Ctrl+Alt+Shift+Esc**, which drops the shell and hands the desktop back.

License: MIT OR Apache-2.0.

## What it does

- **Island.** A small notch on the top edge. It stays out of the way until something needs it: battery (percent, `+` while charging, `AC` on a desktop), the clock, the track, and the assistant. Expanded, it is the place you talk to Nexus.
- **Assistant on the island.** It can open apps, files, and folders; set volume, brightness, mute, Wi-Fi, and Bluetooth; start a timer or reminder; type; press keys; move windows; take a screenshot; and look at the front window plus the cursor. A click is a real left click, and it asks before it does it. Shell deletes and privacy changes go through confirm and the journal.
- **Privacy.** One catalog, applied as a dry-run plan before anything is written. Minimal covers consumer features, WPBT, services, and telemetry. Chosen is the fuller set. A restore point comes first. The journal stores the live value and the documented default, so undo puts back what was there. Re-apply after a Windows update goes through `nx-compat`.
- **Governor.** Safe by default. No RAM purge, no 0.5 ms timer, no fast force-kill. Those switches exist and stay off unless you turn them on.
- **Desktop.** Dock, Spotlight, Exposé, snap, clipboard, and notes live in the same process as the island.

## Layout

nexus-os/
  config/system.toml          # the file the shell actually reads
  crates/
    nx-shell                  # island, dock, spotlight, expose
    nx-assistant              # tools and the look / click path
    nx-privacy                # catalog, dry-run, plan
    nx-privacy-dash           # privacy UI
    nexus-journal             # %LOCALAPPDATA%\nexus-os\state.nxjr
    nx-governor-policy        # what the governor is allowed to do
    nx-power                  # clipboard, notes, snap, volume
    nx-explorer / nx-explorer-ui
    nx-fs  nx-wm  nx-ui  nx-compat
    os-compositor os-session os-shield os-governor os-hal os-core os-config os-vfs
    nexus-model

Config search order: beside the exe, the working directory, then `%USERPROFILE%\.config\nexus-os\system.toml`.

`shell.mode` is `nexus`. Nexus owns the desktop. It does not launch another shell beside itself.

## Build

Rust 2021. GPUI is the vendored fork under `nexus-os/patches/gpui`.

```powershell
Set-Location nexus-os
cargo build --release -p nexus-os

Offline, once the crates are fetched:

cargo check -p nx-shell --offline
cargo test -p nx-privacy --offline

Run

Start nexus-os.exe. The notch sits centered on the top edge. Click it to open the assistant. Battery stays on the notch.

┌────────────────────┬──────────────────────────────────────────────────┐
│ Key                │ Action                                           │
├────────────────────┼──────────────────────────────────────────────────┤
│ Ctrl+Alt+Shift+Esc │ Fail-safe. Shell exits, Windows desktop returns. │
└────────────────────┴──────────────────────────────────────────────────┘

Journal: %LOCALAPPDATA%\nexus-os\state.nxjr.

Status

The Rust core is the product: journal, privacy planner, governor, files, and the shell process. Win32 paths are compile-checked. They are not soak-tested on a machine you depend on. The WFP planner writes a plan; the kernel filters are not installed. Treat a privacy apply as something you can undo from the journal, and make a restore point before the first one.
