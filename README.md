<h1 align="center">Sift</h1>

<p align="center">A Spotlight-style macOS launcher. ⌘Space finds apps, bookmarks, Bluetooth and audio devices, system commands and what's playing, in one keyboard-driven panel.</p>

<img width="569" height="410" alt="image" src="https://github.com/user-attachments/assets/b0d7a121-8320-499b-8150-715a3f5b7d3e" />

This app is fully vibe coded.

## Now-playing strip

When any app is producing audio, a strip appears under the search field:

![Now-playing strip with visualizer, headphone pill, and source app pills](docs/playing-strip.svg)

- The bars on the left come from a [`CATapDescription`](https://developer.apple.com/documentation/coreaudio/catapdescription) tap on system audio, drawn as per-frame RMS and peak.
- Each **source pill** is an app currently producing audio, with its icon and localized name.
- The **device pill** shows the active output (headphones, speaker, AirPlay receiver, etc.).
- When the source publishes Now Playing info (Music, Safari, Podcasts, Spotify, etc.), the title and artist appear inline. Apps that bypass macOS's media session (Teams call audio, browsers without media-key handling) still get a source pill, just no track text.

The strip shows both idle and during search, anchored to the bottom of the panel.

## Environment-grouped bookmarks

If the same URL exists as `dev`, `test`, `stage`, `staging` or `prod` variants (matched by `.dev.` or `-dev.` and so on in the host), Sift collapses them into one row. `→` expands the row to show every variant with its environment icon, and `Enter` opens the highlighted one.

`Enter` on the collapsed row opens the first variant that exists, in the order dev, test, stage, staging, prod.

`⌥C` copies the highlighted URL and shows a "COPIED" badge. It works on the row and on a variant in the expanded view.

## Requirements

- macOS 14+ (the audio visualizer needs 14.2+)
- Xcode, not just the Command Line Tools: the build script looks for `/Applications/Xcode*.app`, because SwiftUI macros ship only with Xcode
- [`just`](https://github.com/casey/just) as the task runner

## Build

```bash
just build
open build/Sift.app
# or:
just run
```

`just` lists all tasks.

## First-run setup

### Free up ⌘Space

macOS uses ⌘Space for Spotlight by default. To let Sift own it, open **System Settings → Keyboard → Keyboard Shortcuts → Spotlight** and turn off "Show Spotlight search" (or change its shortcut). Sift shows a reminder on first launch.

### Allow system audio capture (for the visualizer)

The visualizer taps system audio output via [`CATapDescription`](https://developer.apple.com/documentation/coreaudio/catapdescription). The first time you open the launcher after a fresh install, macOS asks once for permission ("Sift would like to capture system audio"). Approve it. Without it the strip shows a `waveform.slash` icon in place of the bars, and source pills stop populating.

### (Optional) Sudoers rule for sleep controls

If you want Sift to toggle sleep without a password prompt, install the sudoers rule once after building:

```bash
just sudoers
```

This writes `/etc/sudoers.d/sift`, which allows only `/usr/bin/pmset disablesleep 0|1`. sudo asks for your password once. **Settings → General → Sleep** shows a green check when the rule is in place.

## Usage

### Hotkeys

| Shortcut | Action |
| --- | --- |
| `⌘Space` | Toggle the launcher (configurable) |
| `⇧⌘Space` | Toggle the bookmarks panel (configurable) |
| `↑` / `↓` | Move selection |
| `→` | Expand an env-grouped bookmark into its variants |
| `←` | Collapse back to the bookmark row |
| `⌥C` | Copy the highlighted bookmark or env variant URL |
| `Enter` | Launch app / open bookmark / connect device / switch output / run command |
| `Esc` | Dismiss |

### What you can search for

Examples:

- `slack` → launches Slack.app
- `disable sleep` → toggles `pmset disablesleep`
- `screenshot` → starts a region screenshot
- `airpods` → connects or disconnects AirPods (Bluetooth)
- `bose` → switches the active audio output to Bose

Apps rank above bookmarks when both match. Built-in commands (`sleep`, `screenshot`) rank above both. Short queries (one or two characters) show only tight matches, capped at 12 rows.

Result rows show their type in the trailing label (`DISCONNECT`, `SWITCH OUTPUT`, `SYSTEM`, `CAPTURE`, etc.). Active devices get an accent dot, and the current audio output is labelled `ACTIVE OUTPUT`.

### Status indicators

- **Sleep eye**: a small eye to the right of the search field. Grey when sleep is normal, yellow with a glow when sleep is disabled (`pmset disablesleep 1`). Click to toggle. The menu bar icon turns yellow in the same state.
- **Screenshot button**: a marquee icon to the right of the search field starts a region capture.

### Menu bar

Click the menu bar icon for a small frosted popover with Settings and Quit. Right-click does the same.

## Settings

Settings is a sidebar with six panes: Apps, Bookmarks, Devices, Position, Shortcuts and General. The Bookmarks pane can import from Zen and Firefox. Launch at login, sleep controls, screenshot, and the backdrop (blur and dim while Sift is open) are in General.

## Configuration

User preferences live at:

```
~/Library/Application Support/Sift/config.json
~/Library/Application Support/Sift/bookmarks.json
~/Library/Application Support/Sift/usage.json
```

`config.json` and `bookmarks.json` are missing or empty by default, and Sift treats that as "use defaults." Removing them resets everything. `usage.json` tracks app launch counts and recency to bias ranking toward apps you use.

## App icon

The icon is generated from `Resources/AppIcon.svg`:

```bash
just icon   # rebuilds Resources/Sift.icns from the SVG
```

`just build` regenerates it automatically if it is missing.

## Development

```bash
just test       # SiftCore unit tests
just dev        # unbundled; launch-at-login and the audio tap need the bundled .app
```

Set `SIFT_DEBUG=1` to write a debug log to `/tmp/sift-debug.log`. Without it, nothing is logged.
