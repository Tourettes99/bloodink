# BloodInk v2.0.0

**100% Pure `.blood` replica of InkDeck 2.0** — built for maximum programming efficiency, low RAM usage, low power overhead, zero Node.js, zero Chromium, zero C helper executables, and an end-to-end TRMNL OG (ESP32-C3 + 7.5" 800×480 UC8179 e-paper) workflow.

## Why BloodInk?

| Aspect | Legacy InkDeck 2.0 | **BloodInk v2.0.0** |
| :--- | :--- | :--- |
| Server runtime | Node.js + Express + Sharp + Chokidar | **1 single native `.blood` binary** |
| Plugin renderer | Headless Chromium (Playwright) | **Pure `.blood` 800×480 rasterizer** |
| Adaptive e-paper engine | External C++17 subprocess + temp files | **In-process pure `.blood` reusable-scratch engine** |
| PNG preview encoder | libvips / Sharp | **Pure `.blood` (`std.compress.deflate` + `std.hash.crc32`)** |
| Protocol hashing | Node crypto | **Native `std.crypto.sha256` + IEEE `std.hash.crc32`** |
| MCP Server | None | **Built-in `bloodink mcp` (strict BUGFIX-ONLY legacy sync guardrails)** |
| Firmware source | C++ (PlatformIO) | **Single source of truth in `src/firmware.blood` (v2.0.0)** |
| Source files in repo | JS / HTML / CSS / C++ / Kotlin / PS1 | **100% `.blood`** |

## Firmware v2.0.0 Improvements (vs Legacy v1.1.1)

- **Piecewise-linear 1S LiPo discharge curve** (`battery_mv_to_pct`) fixing the linear `3300-4200mV` bias around `3.65-4.00V`.
- **Brownout-guard low-battery throttle** at `<= 3380 mV`.
- **2x reduced NVS flash wear** (checkpoints every `10` refreshes instead of `5`).
- **New serial diagnostics commands**: `battery`, `stats`.
- **Unified Blood-tested core**: `.inkd` v1 verifier, anti-burn-in waveform FSM, PackBits RLE splash decoder, button gesture FSM, and single-pass XSS-safe captive portal renderer.

> **ESP32-C3 note:** Blood `v0.0.25` currently targets `x86_64`, `arm64`, `wasm32`, and mobile triples (not `riscv32imac-unknown-none-elf` yet). To keep **100% of committed source code in `.blood`** while still producing genuine bootable ESP32-C3 OTA binaries, `bloodink fw-emit` / `bloodink fw-build-ota` emits a gitignored `build/esp32c3/` PlatformIO HAL wrapper directly from `src/firmware.blood` constants and algorithms.

## All 17 Pure-Blood Plugins

1. `voxel-forest-weather` — Isometric 3D voxel woodland reacting to temperature, wind, and daylight
2. `acrylic-weather-cards` — Daily 5-card collectible gallery with fluid acrylic pour art & QR stamp
3. `christmas-bauble-shaders` — Dual Fresnel/specular ray-shaded glass ornaments
4. `christmas-hearth-shaders` — Stone fireplace with procedural flames & 5 stockings
5. `christmas-rubberhose` — Bold countdown with Santa hat & garland
6. `daily-done-log` — Completed tasks log + streak + QR stamp
7. `daily-intake-log` — 4-box daily counter grid + QR stamp
8. `family-polaroid-collage` — 9 Polaroid frames with daily highlight
9. `christmas-family-photo` — Smoked-glass showcase frame
10. `favrskov-news` — 45° diagonal 3-strip editorial layout
11. `ferro-cymatic-gallery` — Chladni standing-wave interference plates
12. `fox-manga-chronicles` — Offline medieval manga strip with halftone screentones
13. `mondrian-year-left` — De Stijl Mondrian grid + 365-day matrix
14. `morning-phrases` — Daily greeting rotation & countdown
15. `op-stripe-gallery` — Optical vector stripes with wave modulation
16. `signal-compliment` — Noise-to-signal line art daily compliment
17. `sudoku-light-countdown` — Hard-edge Post-Painterly triangles + 9×9 Sudoku

## Exclusive Bugfix-Only Legacy Sync MCP

Run `bloodink.exe mcp` (MCP `2024-11-05` JSON-RPC 2.0 over stdio):

- `bloodink_status`
- `bloodink_list_plugins`
- `bloodink_render_plugin`
- `bloodink_firmware_info`
- `bloodink_classify_change` — checks the **BUGFIX_ONLY** policy
- `bloodink_sync_bugfix_to_legacy` — strictly allows **only** verified bug fixes (`change_kind="bugfix"`) on legacy InkDeck desktop & `Tourettes99/InkDeck` GitHub; features, new plugins, upgrades, optimizations, and refactors are **blocked and logged**
- `bloodink_sync_audit_log`

## CLI

```powershell
blood build bloodink.main -o bloodink.exe --opt 3
blood test

.\bloodink.exe serve 8788     # Start native HTTP server + embedded Web Studio
.\bloodink.exe mcp            # Start exclusive bugfix-only MCP over stdio
.\bloodink.exe list           # List all 17 pure-Blood plugins
.\bloodink.exe render-all     # Render all 17 plugins & print benchmark stats
.\bloodink.exe fw-info        # Inspect Firmware v2.0.0 improvements
.\bloodink.exe fw-build-ota   # Emit & compile ESP32-C3 OTA .bin via PlatformIO
```

## File Structure (100% Pure `.blood` Source)

```text
bloodink/
├── package.blood
└── src/
    ├── main.blood              # Unified CLI / server / MCP / OTA entrypoint
    ├── protocol.blood          # .inkd v1 protocol, CRC32, SHA-256, JSON helpers
    ├── png.blood               # Pure Blood PNG encoder (zlib + CRC32)
    ├── adaptive.blood          # 6-profile perceptual e-paper engine (CLAHE + JJN)
    ├── raster.blood            # 800x480 rasterizer, font, QR, 3D iso voxels, fBM
    ├── plugins_core.blood      # Registry & dispatch for all 17 plugins
    ├── plugins_art.blood       # 6 art/3D/shader plugins
    ├── plugins_editorial.blood # 11 editorial/UI/manga/game/photo plugins
    ├── rotation.blood          # Fair-Deck rotation engine
    ├── scheduler.blood         # Conflict-free booking engine
    ├── power.blood             # 7-day 2,016-slot battery estimator + .ics
    ├── store.blood             # Multi-profile atomic store & frame cache
    ├── studio_ui.blood         # Embedded Web Studio & companion pages
    ├── http.blood              # Pure Blood TCP HTTP/1.1 REST & device sync server
    ├── firmware.blood          # TRMNL OG ESP32-C3 Firmware v2.0.0 single source of truth
    ├── fw_codegen.blood        # ESP32-C3 build tree emitter for PlatformIO OTA
    ├── mcp.blood               # Exclusive BUGFIX-ONLY legacy sync MCP server
    └── tests.blood             # Pure Blood test suite
```
