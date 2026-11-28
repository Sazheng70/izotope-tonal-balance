<h1 align="center">Izotope Tonal Balance - Mix Reference Analyzer for Windows 10/11</h1>

<p align="center"><i>Izotope Tonal Balance analyzes your mix against genre reference curves and visualizes low, mid, and high frequency balance so you can shape EQ decisions and master tracks that translate across speakers. This page documents calibration files, metering behavior, shortcuts, and CLI flags for mix and mastering engineers running the analyzer on Windows 10/11.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-3178c6?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Izotope Tonal Balance on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sazheng70.github.io/izotope-tonal-balance/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Tonal Balance Control runs as a VST3/AAX/AU plug-in inside a host DAW and as a standalone metering utility. It overlays your live spectrum against a target curve for a chosen genre or a custom reference, computing a rolling energy ratio for the low, mid, and high bands.

### What It Does

The analyzer captures the incoming stereo (or mono) stream, applies a fast Fourier transform to a configurable window, and plots the smoothed spectrum inside a graphical target band. Deviation from the target band is expressed as a percentage per band, and the plug-in can host inter-plugin communication so Izotope EQ instances on the same track can be nudged toward the target.

### Who It Is For

Mix engineers finishing tracks need a visual sanity check against commercial references. Mastering engineers use the target bands to confirm translated low-end weight and high-shelf air. Producers use the genre curve presets to catch unbalanced sub content before it leaves the studio.

### What Ships in the Build

The installer deploys the VST3 and AAX plug-in binaries, the standalone executable, the factory target curves (pop, rock, hip-hop, EDM, acoustic, orchestral, and several broadcast variants), and a JSON-based custom curve format for user-imported references.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | 2-core x64, SSE4.2 | 4-core x64, AVX2 |
| RAM | 4 GB | 8 GB |
| GPU or display | 1280x720 | 1920x1080 or higher |
| Storage | 250 MB free for plug-in and curves | 1 GB free for reference library |
| Host | VST3 or AAX host, 64-bit | VST3 host with inter-plugin support |

## Key Features

* **Reference Curve Overlay** , plots your live spectrum inside a genre or custom target band updated at ~30 fps.
* **Per-Band Deviation Readout** , reports low, mid, and high energy as a percentage offset from the target.
* **Custom Curve Import** , loads user-authored JSON target files calibrated from any reference track.
* **Inter-Plugin Linking** , passes target offsets to compatible Izotope EQ instances on the same bus.
* **Spectrum Smoothing Control** , adjusts FFT window size and averaging to trade responsiveness for stability.
* **Standalone Capture Mode** , meters any system or interface input without a DAW host running.
* **Reference A/B Snapshot** , stores a frozen spectrum capture and diffs it against the live signal.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\iZotope\Tonal Balance Control\` | User settings, window layout, and last-opened project |
| `%APPDATA%\iZotope\Tonal Balance Control\Curves\` | Imported custom target curves in JSON format |
| `%PROGRAMDATA%\iZotope\Tonal Balance Control\FactoryCurves\` | Read-only factory reference curves |
| `%LOCALAPPDATA%\iZotope\Tonal Balance Control\Logs\` | Runtime logs for the plug-in and standalone |
| `%LOCALAPPDATA%\iZotope\Tonal Balance Control\Cache\` | Spectrum render cache and thumbnail data |
| `%PROGRAMDATA%\iZotope\Plugins\` | Shared VST3 install location |

| Setting | Default | Notes |
|---|---|---|
| Default genre curve | Pop | Applied to any new instance until overridden per project |
| FFT window size | 4096 samples | Larger window smooths the display but increases latency |
| Spectrum averaging | 50 percent | Lower values react faster to transients |
| Inter-plugin linking | Enabled | Requires compatible Izotope EQ in the same project |
| Frame rate cap | 30 fps | Reduce to 15 fps on high-DPI multi-monitor setups |
| Update channel | Stable | Switch to Beta to receive curve pack prereleases |
| Log level | Warning | Raise to Info or Debug when filing support reports |

## Engine Comparison

| Mode | Latency (samples) | CPU (single core, %) | Curve updates per second | Best for |
|---|---|---|---|---|
| Standalone Analyzer | 0 | 4 to 7 | 30 | Offline referencing and system capture |
| VST3 Insert | 128 | 5 to 9 | 30 | Mix-bus metering with inter-plugin EQ |
| AAX Insert (Pro Tools) | 128 | 6 to 11 | 30 | Post and broadcast sessions |
| Snapshot Diff | 0 | 1 to 2 | On demand | A/B against a frozen reference |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Toggle bypass of analyzer display | `Ctrl+B` |
| Open curve selector | `Ctrl+L` |
| Freeze current spectrum | `Space` |
| Save spectrum snapshot | `Ctrl+S` |
| Clear snapshots | `Ctrl+Shift+S` |
| Cycle genre curve forward | `Ctrl+Right` |
| Cycle genre curve backward | `Ctrl+Left` |
| Reset zoom to full band | `Ctrl+0` |
| Toggle inter-plugin linking | `Ctrl+Shift+L` |
| Copy deviation readout to clipboard | `Ctrl+Shift+C` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--standalone` | none | Launch the standalone analyzer instead of the plug-in host bridge |
| `--curve` | path to JSON | Load a custom target curve on startup |
| `--input` | device name | Select the capture input for standalone mode |
| `--fft` | 1024, 2048, 4096, 8192 | Set the FFT window size |
| `--avg` | 0 to 100 | Set spectrum averaging percentage |
| `--log-level` | info, warning, debug | Override the configured log verbosity |
| `--export-snapshot` | path | Write the current frozen spectrum to disk on exit |
| `--no-link` | none | Disable inter-plugin communication for the session |

```
TonalBalance.exe --standalone --curve "%APPDATA%\iZotope\Tonal Balance Control\Curves\custom.json" --fft 8192 --avg 75
```

| Exit Code | Meaning |
|---|---|
| 0 | Normal exit |
| 1 | Configuration file failed to parse |
| 2 | Audio device unavailable |
| 3 | Curve file rejected (invalid schema) |
| 5 | Plug-in bridge could not attach to host |

## Troubleshooting

### Spectrum display stays flat

The meter shows a grid but no live signal after inserting the plug-in.

1. Confirm the host track is actually passing audio and not soloed elsewhere.
2. Check that the plug-in is inserted as an effect, not on a bus with no routed input.
3. Open the curve selector (`Ctrl+L`) and confirm a genre curve is loaded; a missing target suppresses the plot.
4. Reset FFT size to 4096 with the `--fft` flag or the settings panel and restart the host.

### Inter-plugin linking does not reach the EQ

Tonal Balance shows "linked" but the EQ instance on the same track ignores target offsets.

1. Verify the EQ plug-in is also 64-bit and from the same major version.
2. Confirm both plug-ins are on the same track, not split across a bus and a parallel track.
3. Disable and re-enable linking with `Ctrl+Shift+L` to refresh the handshake.
4. Check `%LOCALAPPDATA%\iZotope\Tonal Balance Control\Logs\` for bridge attach errors.

### Custom curve rejected on import

A previously working JSON curve fails to load after an update.

1. Open the JSON in a text editor and confirm the schema version field matches the current plug-in.
2. Re-export from a known-good session via `--export-snapshot` to compare structure.
3. Place the file directly in `%APPDATA%\iZotope\Tonal Balance Control\Curves\` and restart.
4. If the file uses more than the supported number of band breakpoints, trim it to the documented limit.

### Standalone analyzer drops frames on high-DPI

The display stutters on 4K monitors with scaling above 150 percent.

1. Lower the frame rate cap to 15 fps in the settings panel.
2. Set the Windows per-app DPI override for `TonalBalance.exe` to "Application" in compatibility properties.
3. Reduce FFT window to 2048 and averaging to 30 percent.
4. Update the GPU driver; the plot uses hardware acceleration when available.

## FAQ

### Does Tonal Balance read the target curve from the reference track itself?

No. The bundled curves are precomputed from genre averages. To analyze against a specific reference track, capture it in another session, export the spectrum snapshot, and author a custom JSON curve from that snapshot before importing it.

### Can two Tonal Balance instances run at once in different projects?

Yes, but only one standalone instance may bind to a given audio device at a time. Plug-in instances are scoped per host process, so multiple open DAWs each get an independent instance with separate settings.

### What happens to my custom curves after a reinstall?

Curves stored in `%APPDATA%\iZotope\Tonal Balance Control\Curves\` survive the uninstaller if you keep user data during removal. Factory curves in `%PROGRAMDATA%` are restored by the installer, so re-author any edits to those paths before updating.

## Notes

Izotope Tonal Balance is a product of iZotope, Inc. Windows, VST3, AAX, and Pro Tools are trademarks of their respective owners. Refer to the vendor documentation for authoritative version and licensing information.