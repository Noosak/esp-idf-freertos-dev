# ESP-IDF & FreeRTOS Development Plugin

Portable AI coding agent plugin bundling engineering guides for Espressif ESP-IDF firmware and FreeRTOS real-time systems.

## Bundled Components

- `skills/esp-idf-dev`: ESP32/S3/C3 `idf.py` builds, `sdkconfig`, IRAM/DRAM/DMA/PSRAM placement, dual-core SMP pinning, TinyUSB/Wi-Fi, watchdog/crash analysis, and dual-USB boot recovery.
- `skills/freertos-dev`: Vanilla and ESP-IDF SMP FreeRTOS rules (`*FromISR`, task notifications vs queues/mutexes, spinlocks, stack/heap determinism, tick wrap-around, and software timers).

## Optional Local MCP Setup

Local `mcp_config.json` and `venvs/` are intentionally gitignored. Bind official documentation MCP endpoints locally using your own configuration file.

## Verification

```sh
python -B scripts/verify_plugin.py --install-hooks
python -B scripts/verify_plugin.py
```
