# Beyond Browser

A native Windows browser built in Go — hand-drawn chrome, Chromium power, zero noise.

## About

**Beyond Browser** is not another Electron wrapper. Every part of the browser chrome — tabs, the omnibox, the bookmarks bar, hover fades, and the loading vein — is laid out and rasterised in Go directly on Win32, while WebView2 supplies the modern Chromium engine for web pages.

The result is a focused, keyboard-first browser with a restrained violet interface, a hand-written tab and bookmark model, built-in tracker blocking, and local-only JSON storage. No account, no sync server, no telemetry.

## Architecture & Components

| Component | Description | Tech Stack |
| :--- | :--- | :--- |
| **Native Shell** | Window management, chrome layout, hit-testing, DPI scaling, and 60 fps animations | Go, Win32, GDI, Custom Rasteriser |
| **Web Engine Bridge** | Tab controllers, navigation events, CDP calls, and docked DevTools | Go, WebView2 / Chromium, COM |
| **Internal Pages** | `beyond://` New Tab, Settings, and History guarded by a per-run nonce | HTML, CSS, JS, `go:embed` |
| **Data & Import Layer** | Atomic JSON storage; custom parsers for Chromium `SNSS` and Firefox `mozLz4` sessions | Pure Go |
| **Theme & Icon Pipeline** | Unified token palette for native chrome and CSS; native + canvas icon decoders | Go, CSS, WebView2 |

## Key Capabilities

* **Zero-overhead tabs:** Pinned tabs, lazy background session restore, full context menu, and quick switching (`Ctrl+1…9`, `Ctrl+Shift+A`).
* **Omnibox & Migration:** Instant suggestions from bookmarks and history; direct tab/bookmark import from Chrome, Edge, Brave, Opera, Vivaldi, Yandex, and Firefox (even while running).
* **Reading & Page Tools:** Reader mode (`Ctrl+Alt+R`), per-site zoom, site dark mode (`Ctrl+Shift+L`), Picture-in-Picture (`Alt+P`), PNG screenshots, and PDF export.
* **Privacy by Default:** Engine-level tracker and ad blocking via DevTools URL filtering; deferred site data cleanup on restart.
* **Themes & DevTools:** Built-in Beyond, Safari, and Material You palettes; docked Chromium DevTools (`F12`) over a loopback-only debugging endpoint.

## Getting Started

### Prerequisites

* Windows 10 or 11 (x64)
* [Go 1.27.4+](https://go.dev)
* **Microsoft Edge WebView2 Runtime** (preinstalled on modern Windows)

### Build & Run

```powershell
# Build GUI executable
go build -ldflags "-H=windowsgui" -o Beyond.exe .

# Or use the helper script (stops running instances and builds)
.\build.bat

# Launch (optionally pass a starting URL)
.\Beyond.exe https://example.com
```

## Project Structure

```text
├── main.go          # Entry point, DPI setup, startup modes
├── app.go           # Window, tabs, navigation, commands, shortcuts
├── chrome.go        # Pure-Go layout, hit-testing, and chrome rendering
├── theme.go         # Palettes, design tokens, CSS variables
├── store.go         # Preferences, bookmarks, history, sessions
├── importer.go      # Chromium SNSS / Firefox mozLz4 importers
├── favicon.go       # Icon decoding and candidate selection
├── pages.go         # beyond:// internal page rendering
├── internal.go      # Nonce-guarded IPC for settings and history
├── wv2.go           # WebView2 COM bindings
├── win32.go         # Win32 API bindings
└── assets/          # Internal pages, CSS, fonts, and brand assets
```

> **Note:** State is stored locally in `%LOCALAPPDATA%\Beyond Browser\UserData\` as plain JSON (`Settings.json`, `Bookmarks.json`, `History.json`, `Session.json`).

## Testing

The browser core (`chrome.go`, `theme.go`, `store.go`, `importer.go`, `favicon.go`, `pages.go`) is platform-independent and can be tested on any OS:

```powershell
go test ./...
```

To render chrome UI previews to PNG on non-Windows machines:

```bash
BEYOND_PREVIEW_DIR=/tmp/beyond-preview go test -run TestPreview
```

## Contributing & Community

Beyond is a small, opinionated project. Feedback, bug reports, and focused pull requests are welcome:

* **Discussions:** Use the repository's **Discussions** tab for ideas, questions, and roadmap talk.
* **Bug Reports:** Open an issue with steps to reproduce, your Windows version, WebView2 runtime version, and Beyond build number.
* **Pull Requests:** Run `gofmt`, `go vet ./...`, and `go test ./...`, verify the Windows build, and follow [Conventional Commits](https://conventionalcommits.org).
