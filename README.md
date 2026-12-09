# Valorant DMA ESP

Box ESP with health bars for Valorant. Runs on a 2nd PC using a DMA card. Use a fuser to overlay it onto your main monitor.

## Requirements

- Windows 11
- HVCI enabled
- DMA card with VGK firmware
- Second PC
- Hardware fuser
- The following files placed next to the exe:
  - `vmm.dll`
  - `leechcore.dll`
  - `FTD3XX.dll`
  - `offsets.json`

## Setup

1. Build the project
2. Put `vmm.dll`, `leechcore.dll`, `FTD3XX.dll`, and `offsets.json` next to the exe
3. Open Valorant
4. Run the exe

> **Note:** Make sure you are running this on your 2nd PC, not your gaming PC.

## Controls

| Key | Action |
|-----|--------|
| F1  | Show ESP |
| F2  | Hide ESP |
| INSERT | Settings menu (click-through when closed) |
| F3  | Exit |

Settings are saved to `esp_settings.ini` next to the exe (box/skeleton/head dot/health/distance/snaplines/filters/colours/thickness/update rate). Everything is read-only: no memory writes, no input injection.
