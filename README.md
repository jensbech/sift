# Sift

A Spotlight-style macOS launcher. ⌘Space finds apps, bookmarks, Bluetooth and audio devices, system commands and what's playing, in one keyboard-driven panel.

This app is fully vibe coded.

## Build

Needs macOS 14+ (14.2+ for the audio visualizer), [`just`](https://github.com/casey/just) and full Xcode. The Command Line Tools are not enough, because SwiftUI macros ship only with Xcode.

```bash
just run       # build and open build/Sift.app
just install   # build and copy to /Applications
```

`just` lists the other tasks.

## First run

- **⌘Space:** turn off "Show Spotlight search" in **System Settings → Keyboard → Keyboard Shortcuts → Spotlight**. Sift reminds you on first launch.
- **System audio:** approve the capture prompt the first time the panel opens. Without it the now-playing strip shows no visualizer and no source apps.
- **Sleep toggle without a password (optional):** `just sudoers` writes `/etc/sudoers.d/sift`, which allows only `pmset disablesleep 0|1`.

## Keys

| Shortcut | Action |
| --- | --- |
| `⌘Space` | Launcher (configurable) |
| `⇧⌘Space` | Bookmarks panel (configurable) |
| `→` / `←` | Expand or collapse a grouped bookmark |
| `⌥C` | Copy the highlighted bookmark URL |
| `Enter` | Open, connect, switch output or run |

## Good to know

- Bookmarks for the same site under `dev`, `test`, `stage`, `staging` and `prod` hosts collapse into one row. `Enter` on the row opens the first that exists, in that order.
- GitHub repo bookmarks expand into Actions, pull requests, branches, issues, wiki and releases. Runs, PRs and branches are fetched live with `gh`.
- Apps that bypass the macOS media session, such as Teams calls, show as a source in the now-playing strip but without track text.
- Bookmarks import from Zen and Firefox in **Settings → Bookmarks**.
- Settings live in `~/Library/Application Support/Sift/` (`config.json`, `bookmarks.json`, and `usage.json` for launch ranking). Delete them to reset.

## Development

```bash
just test   # SiftCore unit tests
just dev    # unbundled; launch at login and the audio tap need the bundled app
```

`SIFT_DEBUG=1` writes a log to `/tmp/sift-debug.log`.
