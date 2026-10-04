# Building from Source

## Requirements

- Go 1.25+
- Node.js 20+
- pnpm
- Wails v3 CLI
- Windows WebView2 on Windows
- Xcode Command Line Tools on macOS

## Install Wails

```bash
go install github.com/wailsapp/wails/v3/cmd/wails3@latest
```

## Windows Build

The repository includes Windows build automation.

Set your YouTube API key and run:

```bat
set YOUTUBE_API_KEY=YOUR_API_KEY
build.bat
```

Self-built copies should use their own YouTube Data API v3 key.

## Development

```bash
wails3 dev
```

## Production Build

```bash
wails3 task build
```

## Tests

```bash
go test ./internal/...
```

## Frontend Formatting and Linting

```bash
cd frontend
pnpm fix
```

## Release Builds

Release builds are produced through GitHub Actions. Public releases include the release YouTube API configuration, so normal users do not need to create an API key.

For development or self-built releases, use your own `YOUTUBE_API_KEY`.
