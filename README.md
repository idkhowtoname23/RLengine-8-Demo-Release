# RLengine 8.0 — Demo Alpha Release

Official binary release repository for the **RLengine 8.0 Demo Alpha** (New Year Preview).

> **Released:** December 31, 2026 at **00:00 PST (Los Angeles) / 08:00 UTC**  
> **Package:** `RLengine-8.0-Demo-Alpha-Windows-x64.zip` (`13.08 MB`, standalone `/MT` — no VC++ Redistributable required)  
> **SHA-256:** `b58b97580153c982cf493ad29ea1d822f2df26705cca39422aee139bee8ecde0`

## What's Included
- **Triple RHI:** DirectX 12 (default), DirectX 11 (`--dx11`), and Vulkan 1.3 (`--vulkan --smoke-test`)
- **Winter Showcase:** New Year preset with snowy terrain, pines, cabin hearth beacon, star glow, and snowfall
- **FBM Procedural World Generator 8.0** (with Winter Snow Palette)
- **Gerstner Water** with shoreline foam and subsurface scattering
- **Startup Splash Screen** & **7-Language Editor UI** (`EN`, `RU`, `DE`, `ES`, `FR`, `JA`, `ZH`)
- **Inter v4.1** (SIL OFL 1.1) & **Font Awesome 6 Free Solid** (v6.7.2) — full notices inside `THIRD_PARTY_NOTICES.md`

## Trimmed in This Demo Alpha
Reserved for the full **RLengine 8.0** release:
- Path Tracer 8.0 (BVH)
- Embedded Live MCP Bridge (`127.0.0.1:7842`)
- Standalone Game Exporter
- 10k AI Boids & 100k/1M GPU stress benchmark presets

## How to Run
1. Download `RLengine-8.0-Demo-Alpha-Windows-x64.zip` from the **[Releases](https://github.com/idkhowtoname23/RLengine-8-Demo-Release/releases)** page once published.
2. Extract the archive to any folder.
3. Run:
   - `RLengine8.exe` — DirectX 12 editor
   - `RLengine8.exe --dx11` — DirectX 11 fallback
   - `RLengine8.exe --vulkan --smoke-test` — Vulkan 1.3 smoke test

## Requirements
- Windows 10/11 (64-bit) — no separate Visual C++ Redistributable required
- DirectX 12 or DirectX 11 capable GPU (`vulkan-1.dll` is delay-loaded and only needed for `--vulkan`)

## Links
- Website: [idkhowtoname23.github.io](https://idkhowtoname23.github.io/)
- New Year Announcement: [RLengine-8.0-status-2](https://github.com/idkhowtoname23/RLengine-8.0-status-2)
- Demo Scope: [RLengine-8-Demo](https://github.com/idkhowtoname23/RLengine-8-Demo)
- License: MIT License (see [LICENSE](LICENSE))
