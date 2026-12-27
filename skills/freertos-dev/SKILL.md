---
name: freertos-dev
description: "Engineering guide for FreeRTOS real-time firmware (both vanilla FreeRTOS and ESP-IDF SMP FreeRTOS): ISR-safe APIs, task notifications vs queues/mutexes/semaphores, SMP critical sections, stack/heap determinism, tick wrap-around, and software timers. Use when writing or debugging FreeRTOS tasks, ISRs, synchronization, or scheduling."
---

# FreeRTOS Real-Time Engineering Guide

Applies to both **vanilla FreeRTOS** (Cortex-M, RISC-V, Xtensa) and **ESP-IDF SMP FreeRTOS**. Always note platform differences explicitly.

## Reference sources

- **Upstream kernel source (`deepwiki` MCP -> `FreeRTOS/FreeRTOS-Kernel`, or `espressif/esp-idf` for ESP-IDF SMP extensions)**
- **Local symbol/build inspection (`fw_context` / `serena` MCP)**
- **Concurrency & timing verification**: Pair with `protocol-model-checking` for multi-core/lock-free handoff and `smt-proof-z3` for tick/deadline wrap-around arithmetic.

## Non-negotiable RTOS rules

### 1. Strict ISR vs Task context separation
- Inside any ISR, call **only** `*FromISR` FreeRTOS APIs (`xTaskNotifyFromISR`, `xQueueSendFromISR`, `xSemaphoreGiveFromISR`, `xStreamBufferSendFromISR`).
- Always initialize `BaseType_t xHigherPriorityTaskWoken = pdFALSE;`, pass `&xHigherPriorityTaskWoken`, and call `portYIELD_FROM_ISR(xHigherPriorityTaskWoken)` (or `portYIELD_FROM_ISR()` with the ESP-IDF macro form) before exiting the ISR.
- Never call blocking APIs (`vTaskDelay`, `xSemaphoreTake`, `xQueueReceive`), mutexes (`xSemaphoreCreateMutex` cannot be given from ISR), or heap allocators (`pvPortMalloc` / `malloc`) inside an ISR.
- **Cortex-M NVIC trap**: Any interrupt calling a FreeRTOS `FromISR` API MUST have a numerical priority `>= configMAX_SYSCALL_INTERRUPT_PRIORITY` (lower logical urgency). Higher-urgency ISRs bypass FreeRTOS interrupt masking and will corrupt kernel lists.

### 2. Choose the lightest correct synchronization primitive
- **Direct Task Notifications (`xTaskNotify` / `xTaskNotifyIndexed` / `ulTaskNotifyTake`)**: Prefer over binary semaphores for 1-to-1 ISR-to-task or task-to-task wakeups — faster and zero extra RAM allocation.
- **Queues / RingBuffers / StreamBuffers**: Pass **slot indices or small fixed-size descriptors** rather than copying large buffers by value through a queue.
- **Mutex vs Binary Semaphore**: Use **Mutex** (with priority inheritance) for mutual exclusion owned and released by the same task; use **Binary Semaphore / Task Notification** for event signaling across tasks/ISRs.
- **Critical sections**: Keep `taskENTER_CRITICAL` (vanilla) / `portENTER_CRITICAL(&mux)` (ESP-IDF SMP) to microseconds. Never call any blocking RTOS API inside a critical section, and never hold a spinlock while touching flash/slow I/O.
- **Minimal critical section for pools/slots**: When allocating or freeing slots in a shared pool, flip only the bitmap/index inside the critical section; perform `memset` or slow object initialization after exiting the critical section.
- **Drain sync primitives on reset**: Before resetting or recycling a shared pool, ring, or channel, drain any leftover binary/counting semaphore tokens or task notification counts so the next consumer does not suffer a spurious wakeup.

### 3. Stack, heap, and cross-platform gotchas
- **Stack unit trap**:
  - **Vanilla FreeRTOS**: `xTaskCreate(..., usStackDepth, ...)` specifies stack depth in **words** (`StackType_t`, 4 bytes on 32-bit MCUs).
  - **ESP-IDF FreeRTOS**: `xTaskCreate` / `xTaskCreatePinnedToCore` specifies stack depth in **bytes**!
  Always verify which FreeRTOS port is active before sizing stacks.
- Prefer static creation (`xTaskCreateStatic`, `xQueueCreateStatic`) for mission-critical tasks and fixed pools when deterministic RAM layout matters.
- Check stack headroom with `uxTaskGetStackHighWaterMark()` and enable stack overflow checking (`configCHECK_FOR_STACK_OVERFLOW = 2`) during bring-up and stress testing.

### 4. Timing, wrap-around, and software timers
- Use wrap-safe unsigned subtraction for timeouts and deadlines: `(TickType_t)(xTaskGetTickCount() - start_tick) >= timeout_ticks`, or `vTaskSetTimeOutState` / `xTaskCheckForTimeOut` for multi-step waits, and `vTaskDelayUntil` for drift-free periodic loops.
- Keep **Software Timer (`xTimerCreate`)** callbacks short and strictly non-blocking — all timer callbacks share the single Timer Service (`Tmr Svc`) task, so blocking in one callback stalls every software timer in the system.
- Account for `pdMS_TO_TICKS(ms)` rounding to `0` when `ms < portTICK_PERIOD_MS` (for example, `ms = 1` at `100 Hz` tick rate rounds to `0` ticks unless guarded!).

## Boundary & Stop Conditions

- **Out of boundary**: Does not cover bare-metal/Zephyr/POSIX kernel APIs or prove lock-free memory ordering without `protocol-model-checking` / `TSan`.
- **Forbidden wrong defaults**: Never confuse vanilla FreeRTOS word-sized `usStackDepth` with ESP-IDF byte-sized stacks, call non-`FromISR` APIs inside ISRs, or assume `pdMS_TO_TICKS(ms) > 0` without checking `portTICK_PERIOD_MS`.
- **Fail-closed stop**: Emit `[BLOCKED_SPEC_UNANCHORED]` when active FreeRTOS port (vanilla vs. SMP), tick rate, or `configMAX_SYSCALL_INTERRUPT_PRIORITY` is unconfirmed before editing ISR/stack code.
