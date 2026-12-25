# PortWatch

A lightweight native macOS desktop app for monitoring local listening TCP ports, built with the [Blood](https://github.com/anomalyco/blood) programming language and its Metal-accelerated `pkg/ui` toolkit.

## Features

- Lists active listening TCP ports via `lsof -nP -iTCP -sTCP:LISTEN`
- Category filter pills (**All**, **Dev / Web**, **Databases**, **System**) with color-coded port badges
- Live search/filter by port, process name, PID, user, or host
- Sort cycling (**Port**, **Name**, **PID**)
- One-click **Copy URL** (`http://localhost:<port>`), **Open** in browser, and two-step **Kill** → **Confirm Kill** (`SIGTERM`)
- Optional 3-second **Auto-refresh** toggle

## Running

```bash
blood run
```

## macOS `.app` Bundle (with Icon)

Build a double-clickable `PortWatch.app` with a native macOS `.icns` app icon:

```bash
./scripts/bundle_macos.sh
open PortWatch.app
```

## Testing & Building

```bash
blood check
blood test
blood build
```
