# Claude Usage Panel — Wiki

A GNOME Shell + macOS menu-bar panel for **Claude Code** plan usage (and optional **Cursor** team spend).

- 🌐 **Landing site:** https://fschmutz.github.io/claude-usage-panel/
- 💾 **Releases:** https://github.com/fschmutz/claude-usage-panel/releases

## Pages

- [[Installation]] — GNOME (Linux) and macOS
- [[Settings]] — all preferences
- [[Cursor Integration]] — optional team-spend section
- [[macOS]] — the SwiftUI menu-bar app
- [[Status Line]] — condensed usage under the Claude Code prompt
- [[Troubleshooting]] — common issues and fixes
- [[Architecture]] — how the code is laid out
- [[FAQ]]

## What it shows

Session, weekly (all models), and **per-model** weekly limits (Fable, Opus…) from the official
`api.anthropic.com/api/oauth/usage` endpoint — with severity colors, reset timers, limit-crossing
alerts, a usage sparkline, and an optional session cost.
