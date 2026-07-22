# SubcueAI Desktop Releases

Official release notes and installer mirror for **[SubcueAI](https://subcue.ai)** — the real-time AI interview assistant for macOS & Windows, built by [Subcue AI LLC](https://subcueai.com).

## Download

| Platform | Latest | Canonical download |
|---|---|---|
| macOS (Apple Silicon & Intel) | see [Releases](https://github.com/Subcue/subcue-releases/releases/latest) | [accounts.subcue.ai/download/public?platform=macos](https://accounts.subcue.ai/download/public?platform=macos&utm_source=github) |
| Windows 10/11 (x64) | — | [subcue.ai](https://subcue.ai) |

- The **canonical, always-current** download is served from [subcue.ai](https://subcue.ai). Installer assets attached to GitHub Releases here are mirrors and may lag behind the canonical channel.
- Programmatic version check (no auth): `GET https://accounts.subcue.ai/download/check-update?v=0.0.1&platform=macos` — or ask our [public MCP server](https://github.com/Subcue/subcue-mcp) with the `get_latest_version` tool.

## Verifying installers

- The macOS app bundle is Developer ID–signed and notarized by Apple (universal x86_64 + arm64). After mounting the DMG, verify with:
  ```sh
  spctl -a -t exec -v /Volumes/SubcueAI/SubcueAI.app
  # expected: accepted — source=Notarized Developer ID
  ```
- The app updates itself in-app after install; you rarely need to come back here.

## Release cadence

SubcueAI ships continuously; this repository records the releases that reach the public update channel. Release notes are kept short and honest — what changed, for which platform.

---

<sub>© 2026 Subcue AI LLC · [subcue.ai](https://subcue.ai) · [subcueai.com](https://subcueai.com)</sub>
