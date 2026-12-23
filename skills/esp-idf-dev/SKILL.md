---
name: esp-idf-dev
description: "Engineering workflow and MCP lookup guide for Espressif ESP-IDF firmware development (ESP32/S3/C3, idf.py, CMake components, sdkconfig, IRAM/DRAM/DMA/PSRAM placement, dual-core SMP pinning, TinyUSB/USB-OTG, Wi-Fi/LwIP, watchdogs, and crash decoding). Use when working on ESP-IDF projects, ESP32-family firmware, sdkconfig, or Espressif drivers."
---

# ESP-IDF Development Guide

## Use the right reference source first

Before guessing ESP-IDF driver headers, Kconfig names, or SoC register/memory constraints, verify against:

1. **Official Espressif Docs MCP (`espressif_docs`)**: Query ESP-IDF Programming Guide, chip datasheets, Technical Reference Manuals (TRMs), and v5/v6 driver migration notes. If unauthenticated, rate-limited, or offline, fall back immediately to item 2 + local `fw_context`/`serena` and `build/config/sdkconfig.h` without blocking or guessing registers.
2. **Upstream ESP-IDF source (`deepwiki` MCP -> `espressif/esp-idf`)**: Primary zero-login fallback when `espressif_docs` is unavailable; trace component implementations, Kconfig dependencies, and official examples.
3. **Build-accurate local symbols (`fw_context` / `serena` MCP)**: Use `build/compile_commands.json` to inspect active `#ifdef` branches, `CONFIG_*` values, and callers instead of raw grep.
4. **Local build ground truth**:
   - Resolved Kconfig: `sdkconfig` and `build/config/sdkconfig.h`
   - Partition layout: `partitions.csv` (or active partition table in `sdkconfig`)
   - Memory / section footprint: `idf.py size`, `idf.py size-components`, `idf.py size-files`

## Core ESP-IDF engineering guardrails

### 1. Build, components, and modern driver APIs
- Keep defaults reproducible in `sdkconfig.defaults` (and target-specific `sdkconfig.defaults.esp32s3` / `esp32c3`) rather than relying only on ad-hoc `sdkconfig` edits.
- Declare component dependencies cleanly in `idf_component_register(SRCS ... INCLUDE_DIRS ... REQUIRES ... PRIV_REQUIRES ...)` to avoid transitive include pollution.
- Match the project's active IDF major version (v5/v6 modern drivers such as `driver/gptimer.h`, `driver/i2c_master.h`, `driver/spi_master.h`, `driver/rmt_tx.h`, `esp_adc/adc_oneshot.h`, `esp_tinyusb`) instead of mixing deprecated legacy v4 drivers unless required by an older pinned IDF.

### 2. IRAM, DRAM, Flash Cache & DMA rules (critical on ESP32-S3/C3)
- **Flash-cache disabled safety**: Any ISR registered with `ESP_INTR_FLAG_IRAM` (or code executing during flash/NVS writes) MUST reside in `IRAM_ATTR`, and all constant lookup tables/strings it touches MUST reside in `DRAM_ATTR`. Never call flash-resident functions (`printf`, `ESP_LOGI`, `malloc`, non-IRAM HAL/driver helpers) from an IRAM ISR.
- **RMT RX during flash writes**: Enabling `CONFIG_RMT_RECV_FUNC_IN_IRAM=y` alone is insufficient during flash-cache disable; also enable `CONFIG_RMT_RX_ISR_CACHE_SAFE=y` (and enforce both with compile-time `#if` guards) so RMT interrupts are not deferred.
- **DMA & cache alignment**: Allocate DMA descriptors and buffers with `heap_caps_malloc(..., MALLOC_CAP_DMA | MALLOC_CAP_INTERNAL)` (or `heap_caps_aligned_alloc` matching cache-line size + explicit `esp_cache_msync` when using PSRAM DMA). Never pass stack buffers or unaligned flash pointers directly to peripheral DMA engines.
- **IRAM budget**: Check `idf.py size-components` after adding `IRAM_ATTR` or enabling IRAM-safe Wi-Fi/USB/FreeRTOS options so IRAM exhaustion is caught immediately.

### 3. Dual-core SMP (ESP32-S3) & watchdog hygiene
- Pin latency-critical or timing-sensitive execution tasks cleanly away from protocol/radio/USB tasks using `xTaskCreatePinnedToCore` (for example: CPU0 for Wi-Fi/LwIP/USB/control, CPU1 for real-time target I/O or execution).
- Respect Task WDT (`CONFIG_ESP_TASK_WDT`) and Interrupt WDT (`CONFIG_ESP_INT_WDT`): avoid unbounded spin-waits that starve IDLE tasks or hold `portENTER_CRITICAL` spinlocks across slow work.
- Remember ESP-IDF's SMP `portENTER_CRITICAL(&mux)` takes a `portMUX_TYPE` spinlock (`portMUX_INITIALIZER_UNLOCKED`); disabling interrupts on one core alone does NOT exclude the other core.

### 4. Error handling & crash forensics
- Reserve `ESP_ERROR_CHECK()` for fatal boot/init invariants. On runtime I/O, USB disconnects, Wi-Fi drops, or untrusted peer frames, propagate and handle `esp_err_t` gracefully without rebooting the device.
- When diagnosing panics (`Guru Meditation Error`, `LoadProhibited`, `Cache disabled but cached memory region accessed`, `Interrupt wdt timeout`), always decode the full backtrace (`idf.py monitor` / `addr2line` / `esp_coredump`) to exact `file:line` before proposing a fix.

### 5. Dual-USB (`UART Bridge` vs. `USB-Serial/JTAG` vs. `USB-OTG`) Strapping & Boot Recovery
- **USB-UART control-line flush**: Some host USB-CDC/UART drivers only emit `SET_CONTROL_LINE_STATE` when both `RTS` and `DTR` are updated; re-apply `setDTR(port.dtr)` immediately after `setRTS(state)` when pulsing reset lines programmatically.
- **Stuck ROM Download Mode on ESP32-S3 `USB-OTG` firmware**:
  - When an ESP32-S3 app using `USB-OTG` (`GPIO19/20`) resets with `GPIO0` held low, ROM enumerates internal **`USB-Serial/JTAG` (`VID:PID = 303A:1001`)** instead of the application USB stack. (Note: ESP32-C3/C6 have no `USB-OTG` and strap download mode on `GPIO9` with chip-specific register bases — check the target SoC TRM before reading raw addresses.)
  - `esptool --after hard-reset` over `USB-Serial/JTAG` toggles virtual RTS rather than issuing an SoC system reset.
- **Zero-flash diagnostic & recovery (ESP32-S3 addresses)**:
  - Connect read-only over `USB-Serial/JTAG` (`connect_mode='no-reset'`) and read `GPIO_STRAP_REG` (`0x60004038`).
  - Read live `GPIO_IN_REG` (`0x6000403C` bit 0 = `GPIO0`) and `RTC_CNTL_OPTION1_REG` (`0x6000812C` bit 0 = `FORCE_DOWNLOAD_BOOT`).
  - If an external UART bridge's auto-download circuit clamps `GPIO0 = 0`, drive idle `(DTR=False, RTS=False)` (or `(True, True)`) on the UART bridge until `GPIO_IN_REG & 1 == 1`.
  - Clear `FORCE_DOWNLOAD_BOOT` and trigger `watchdog_reset()` (`--after watchdog-reset`).

## Boundary & Stop Conditions

- **Out of boundary**: Generic ESP-IDF guidance cannot substitute for the project's pinned IDF major version headers, `sdkconfig`, or SoC TRM/errata revisions.
- **Forbidden wrong defaults**: Never mix v4/v5/v6 driver APIs from memory, call flash-resident functions from `IRAM_ATTR` ISRs, use `ESP_ERROR_CHECK()` on recoverable runtime I/O, or claim `hard-reset` works on stuck `303A:1001` `USB-Serial/JTAG`.
- **Fail-closed stop**: Emit `[BLOCKED_SPEC_UNANCHORED]` when exact `CONFIG_*`, IDF version, partition table, or crash backtrace is missing, and `[BLOCKED_MISSING_PREREQ]` when target flash/monitor access is absent.
