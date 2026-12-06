<!-- Generated from private documentation source. Do not edit directly. Source SHA256: 89f7d7bd8ccdd67ecfae0a2ae168d13d570b98ed3272f12f2d0b1a70d5e4009d -->

# gd-playwright-cli

Open-source Rust companion to [gd-playwright](https://github.com/aviorstudio/gd-playwright).

## Install

Linux and macOS, x86_64 or arm64:

```sh
curl -fsSL https://raw.githubusercontent.com/aviorstudio/gd-playwright-cli/main/scripts/install.sh | sh
```

The installer selects this repository's published `cli-v` releases, verifies archive checksums and installs `gd-playwright-cli` into `~/.local/bin`. Use `sh -s -- --version X.Y.Z --install-dir /absolute/path` to select a release or destination. Windows x86_64 and arm64 ZIPs are available from GitHub Releases. Rust is only required to build from source.

## Usage

```sh
gd-playwright-cli --json status
gd-playwright-cli list --visible
gd-playwright-cli get start_button
gd-playwright-cli wait route_loaded --timeout 10000
gd-playwright-cli --json script click start_button
```

`gd-playwright-cli` reads Godot web-game elements, events and state through Chrome DevTools Protocol. It generates Playwright action scripts for another tool to execute. Install the gd-playwright addon separately and open a diagnostic web export in a browser exposing CDP.

Select an owned browser with `--cdp URL`, `--port PORT`, `GDPW_CDP` or `GDPW_PORT`. Finite commands support `--json`; `watch` retains its event stream. WSS uses system trust roots. Use `gd-playwright-cli --help` for command flags.

## Development

`mise.toml` pins Akros and the contributor tools. `akros.toml` declares the repository checks and dependency update policy.

```sh
mise run help
mise run setup
mise run build
mise run test
```

`mise run help` works offline before setup. `mise run setup` prepares the pinned tools and locked dependencies. `mise run build` compiles the executable, packages the native archive and verifies its source and output identity. `mise run test` runs lint, deterministic native unit tests, security checks and the declared integration journeys against those verified artifacts. Run build again after changing source; tests do not install tools or build missing shipping artifacts.

Use `mise run fmt` to apply formatting, `mise run test:lint`, `mise run test:unit`, `mise run test:security` or `mise run test:integration` to select a group, and `mise run clean` to remove the declared generated outputs. The verified executable and its source checksum are written to `.artifacts/build`.

CI retains Linux, macOS and Windows builds for x86_64 and arm64. The integration group preserves installer and TLS trust checks. Published installers continue to use checksummed release archives.

## License and provenance

MIT. `SOURCE.json` records the original public source revision and file hashes.
