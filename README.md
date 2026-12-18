# RUSK

RUSK is a lightweight scripting language and application toolkit for Windows. It combines a RUSK interpreter, a simple graphics API, a web-style markup compiler, an independent desktop browser, and a file explorer in one Rust workspace.

The project is designed for experimenting with programming, games, desktop applications, and small web-style interfaces.

## Features

- RUSK scripting language with variables, functions, conditions, loops, arrays, strings, numbers, and booleans
- Macroquad-based graphics applications and bundled executable builds
- RSML markup compilation to standalone HTML and CSS
- RUSK event handlers and state binding for browser-based applications
- Independent `rusk_browser` desktop browser built with Wry and WebView2
- `rusk_explorer` desktop file manager built with egui
- Example programs for games, graphics, data structures, and web applications

## Requirements

- Rust and Cargo
- Windows for the desktop browser and explorer
- WebView2 Runtime for `rusk_browser`

## Usage

Run a RUSK program:

```powershell
cargo run -- examples/hello.rusk
```

Build a standalone RUSK executable:

```powershell
cargo run -- build examples/snake.rusk
```

Build a website from RSML:

```powershell
cargo run -- build-web websites/index.rsml
```

The generated HTML will use the `.html` extension next to the source `.rsml` file.

Launch the desktop browser:

```powershell
cargo run --bin rusk_browser
```

Launch the file explorer:

```powershell
cargo run --bin rusk_explorer
```

Check or build all targets:

```powershell
cargo check
cargo build
```

## Project Layout

- `src/` — RUSK interpreter, parser, lexer, graphics support, RSML compiler, browser, and explorer
- `browser/` — browser engine and application modules
- `browser_app/` — RUSK browser application source
- `devapps/` — development applications
- `docs/` — implementation and feature documentation
- `examples/` — example RUSK programs and graphics demonstrations
- `websites/` — sample RUSK Web project

## Documentation

- [RUSK Web documentation](docs/RUSK_WEB.md)
- [Event documentation](docs/EVENTS.md)
- [Layout documentation](docs/LAYOUTS.md)

## Contributing

Bug reports and feature requests are welcome through GitHub Issues. Keep changes focused and run `cargo check` before submitting a contribution.

## License

Copyright (c) 2026 NotRoverplayz

RUSK is licensed under the [MIT License](LICENSE).