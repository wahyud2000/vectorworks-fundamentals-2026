<h1 align="center">Vectorworks Fundamentals 2026 - 2D/3D Design and BIM Drafting on Windows 10/11</h1>

<p align="center"><i>Vectorworks Fundamentals 2026 is a precision drafting and modeling environment for architects, landscape designers, and entertainment professionals working on Windows 10/11. This page documents system requirements, configuration paths, shortcuts, CLI options, and troubleshooting for the desktop build.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-ea580c?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Vectorworks Fundamentals 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://wahyud2000.github.io/vectorworks-fundamentals-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#render-mode-comparison">Render Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Vectorworks Fundamentals 2026 combines 2D drafting, 3D modeling, and presentation rendering in a single Windows application. It targets design professionals who need precise geometry and drawing coordination without the full BIM or entertainment module stack.

### What It Does

Draws 2D plans with parametric dimensioning and object snapping, extrudes and sculpts 3D geometry, and produces presentation viewports with Renderworks-style lighting and texture controls. Sheets and viewports stay linked to the source model so edits propagate automatically.

### Who It Is For

Architects, landscape architects, interior designers, and entertainment designers drafting stage or set layouts. The Fundamentals tier suits independent practitioners and small studios who need core drafting and modeling but not the full Architect, Landmark, or Spotlight tool sets.

### What Ships in the Build

The Windows installer delivers the main editor, the Vectorworks Script Editor, the resource browser with bundled libraries, sample drawings, and the Renderworks preview renderer. A single-user license is activated via the Vectorworks account portal.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or later) |
| CPU | Intel Core i5 or AMD Ryzen 5, 2.5 GHz | Intel Core i7/i9 or AMD Ryzen 7/9, 3.4 GHz+ |
| RAM | 8 GB | 32 GB or more |
| GPU / Display | 1920x1080, DirectX 11, 1 GB VRAM | 2560x1440 or 4K, DirectX 12, 4 GB VRAM, dedicated GPU |
| Storage | 10 GB free on SSD | 40 GB free on NVMe SSD |
| Vectorworks account | Required for activation and cloud sync | Required, plus Vectorworks Cloud Services for publishing |

## Key Features

* **Parametric 2D Drafting** , snaps, constrains, and dimensions geometry so edits to a line propagate to dependent objects.
* **Solid and NURBS Modeling** , creates solids via push/pull, fillet, shell, and loft operations directly from 2D profiles.
* **Sheet and Viewport System** , links model views to sheets and updates annotations when the source geometry changes.
* **Renderworks Preview** , applies textures, lighting, and background environments to shaded and rendered views.
* **Resource Browser** , browses bundled symbol, texture, and hatch libraries and imports them into the active document.
* **Vectorworks Script Editor** , edits and runs VectorScript and Python scripts against the open document.
* **Cloud Publish** , sends sheets and viewports to Vectorworks Cloud Services for PDF and image export.
* **Data Manager** , attaches records and IFC property sets to objects for schedule and report generation.

## Configuration

### Configuration files and folders

| Path | Purpose |
|------|---------|
| `%APPDATA%\Nemetschek\Vectorworks\2026\` | Per-user preferences, workspaces, and plugin settings |
| `%APPDATA%\Nemetschek\Vectorworks\2026\Workspaces\` | Saved workspace XML files with menu and palette layouts |
| `%LOCALAPPDATA%\Nemetschek\Vectorworks\2026\Cache\` | Render cache, thumbnail cache, and temporary preview files |
| `%PROGRAMDATA%\Nemetschek\Vectorworks\2026\Libraries\` | Machine-wide symbol, texture, and hatch libraries |
| `%PROGRAMDATA%\Nemetschek\Vectorworks\2026\Logs\` | Application and crash logs |
| `%USERPROFILE%\Documents\Vectorworks\2026\` | Default location for user drawings and exports |

### Key settings

| Setting | Default | Notes |
|---------|---------|-------|
| Update channel | Stable | Switch to Beta under Preferences > Update to receive preview builds |
| Workspace | Fundamentals | Alternate workspaces (Architect, Spotlight) can be loaded from the Workspace menu |
| Auto-save interval | 15 minutes | Range 1 to 60 minutes in Preferences > Session |
| Render cache size | 2 GB | Raise to 8 GB on machines with 32 GB RAM for large models |
| Telemetry | Enabled (anonymous) | Disable in Preferences > Privacy |
| Log verbosity | Standard | Set to Verbose for detailed CLI and plugin diagnostics |
| Default export format | PDF | Change under File > Export defaults to DWG, DXF, or IFC |

## Render Mode Comparison

| Mode | Render Engine | Typical Frame Time (single sheet) | GPU Load | Best For |
|------|---------------|-----------------------------------|----------|----------|
| Wireframe | OpenGL | < 1 s | Low | Fast geometry checks and drafting |
| Shaded | OpenGL | 1 to 3 s | Low to medium | Design review and client walkthroughs |
| Renderworks Preview | CPU ray trace | 10 to 60 s | Medium | Presentation images at medium quality |
| Renderworks Final | CPU ray trace | 2 to 15 min | High | Final presentation renders with reflections |
| Hidden Line | OpenGL | 1 to 2 s | Low | Construction and permit drawings |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Select all | Ctrl+A |
| Undo | Ctrl+Z |
| Redo | Ctrl+Y |
| Save | Ctrl+S |
| Duplicate in place | Ctrl+D |
| Group | Ctrl+G |
| Fit to window | Ctrl+Shift+F |
| Zoom in | Ctrl+= |
| Toggle snap to grid | Shift+G |
| Open Resource Browser | Ctrl+R |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `-open` | `<file.vwx>` | Opens the specified drawing in the running instance |
| `-run` | `<script.py>` | Executes a Python script against the open document |
| `-export` | `<format>` | Exports the active document to PDF, DWG, DXF, or IFC |
| `-out` | `<path>` | Sets the output path for the export operation |
| `-workspace` | `<name>` | Loads the named workspace instead of the default |
| `-log` | `<level>` | Sets log verbosity to `info`, `warn`, `debug`, or `verbose` |
| `-batch` | none | Runs headless without showing the main window |
| `-version` | none | Prints the installed Vectorworks build number and exits |

```bash
Vectorworks.exe -batch -open "C:\Drawings\plan.vwx" -export pdf -out "C:\Exports\plan.pdf" -log debug
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Command completed successfully |
| 1 | Invalid argument or missing file |
| 2 | License activation failed |
| 3 | Document open or export error |
| 4 | Script execution error |

## Troubleshooting

### Application fails to launch after Windows update

Vectorworks closes at startup or shows an empty splash screen following a Windows 10/11 update.

1. Confirm the Visual C++ 2015 to 2022 Redistributable x64 package is installed and up to date.
2. Run `Vectorworks.exe -version` from a Command Prompt to verify the binary loads.
3. Delete `%LOCALAPPDATA%\Nemetschek\Vectorworks\2026\Cache\` and relaunch.
4. Review the latest file in `%PROGRAMDATA%\Nemetschek\Vectorworks\2026\Logs\` for a failed module load.

### Renderworks preview is blank or black

Viewports render to solid black or ignore assigned textures.

1. Update the GPU driver to the vendor's current Windows 10/11 release.
2. Set DirectX to 12 under Preferences > Display and restart the application.
3. Reduce render cache size to 1 GB in Preferences > Session to rule out memory pressure.
4. Re-open the viewport and switch between Shaded and Renderworks Preview to force a redraw.

### Cloud Publish returns an authentication error

Publishing to Vectorworks Cloud Services fails with a 401 or "not signed in" message.

1. Sign out of your Vectorworks account from the Account menu, then sign in again.
2. Confirm the system clock and time zone match the network on the Windows host.
3. Remove stale tokens under `%APPDATA%\Nemetschek\Vectorworks\2026\Auth\`.
4. Retry the publish; if it still fails, export locally to PDF and upload manually.

### File Open is extremely slow over network shares

Drawings on a mapped SMB share take minutes to open.

1. Copy the file to a local SSD and open it to compare performance.
2. Disable antivirus real-time scanning on the drawing folder.
3. Confirm the share is SMB3 and not SMB1 by checking the server properties.
4. Turn off "Auto-download referenced resources" in Preferences > Files.

## FAQ

### Can Vectorworks Fundamentals 2026 open files saved by the full Architect or Landmark editions?

Yes. Fundamentals reads `.vwx` documents created in higher tiers, but tools and objects specific to Architect, Landmark, or Spotlight appear as generic objects or are hidden when opened at the Fundamentals license level.

### Does the Fundamentals license include Renderworks rendering?

The Fundamentals tier bundles a preview renderer for shaded and basic Renderworks views, but the full Renderworks engine with advanced lighting, reflections, and final-quality output requires the separate Renderworks add-on license.

### Can I run Vectorworks Fundamentals 2026 alongside an older Vectorworks version on the same PC?

Yes. Each major version installs into its own program folder and uses its own `%APPDATA%\Nemetschek\Vectorworks\<year>` profile directory, so 2025 and 2026 can coexist. Workspaces and preference files are not shared between versions.

## Notes

Vectorworks is a registered trademark of Nemetschek Group. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. Screenshots and paths reflect the 2026 Windows build; consult the official Vectorworks release notes for feature changes in incremental updates.