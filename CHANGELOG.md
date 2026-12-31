# Changelog

## [0.1.1] - 2026-12-31

- First release with downloads: a Windows installer, plain programs and a Claude Desktop extension.
- Build models from stocks and flows, move sliders, run up to 10,000 random variations with percentile bands, and compare scenarios. Three example models are included.

## [0.1.0] - 2026-11-23

### Added
- Built 3-tier Pure-Rust ArtCraft workspace (`chronocraft-core`, `chronocraft-mcp`, `chronocraft-app`).
- Added 6 hierarchical workbenches (`Canvas Studio`, `Sliders & Parameters`, `Fan-Chart Viewer`, `Runs & Scenarios`, `Assistant Chat`, `Help`).
- Added stocks-and-flows graph, flow-rate expression evaluator, RK4 solver, seeded Monte Carlo engine with p10/p50/p90 bands, scenario compare, and sensitivity sweep, with bundled SQLite persistence (`rusqlite` 0.41).
- Added 11 MCP `2026-07-28` tools and 11 CLI subcommands sharing `Command::dispatch`.
