# PortWatch

A lightweight native macOS desktop app for monitoring local listening TCP ports, built with the [Blood](https://github.com/anomalyco/blood) programming language and its Metal-accelerated `pkg/ui` toolkit.

## Features

- Lists active listening TCP ports via `lsof -nP -iTCP -sTCP:LISTEN`
- Live search/filter by port, process name, PID, user, or address
- One-click **Copy** (`http://localhost:<port>`), **Open** in browser, and **Kill** (`SIGTERM`)
- Optional 3-second **Auto-refresh** toggle

## Running

```bash
blood run
```

## Testing & Building

```bash
blood check
blood test
blood build
```
