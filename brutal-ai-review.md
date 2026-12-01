# embeddedGraph — Code Audit

Resolved findings have been removed from the detailed list. The original item numbers are retained for open findings where they exist.

## At a glance

| Area | Findings | Resolved | Open |
|---|---:|---:|---:|
| Correctness | 20 | 20 | 0 |
| API design | 8 | 8 | 0 |
| Missing functionality | 10 | 2 | 8 |
| Code quality | 7 | 5 | 2 |
| Static allocation | 6 | 6 | 0 |
| HSM | 6 | 4 | 2 |
| Events | 8 | 1 | 7 |
| Inference | 9 | 0 | 9 |
| Examples | 6 | 3 | 3 |
| Tests and CI | 5 | 1 partial | 4 |
| **Total** | **85** | **50** | **35** |

Correctness (§1), API design (§2), and static-allocation findings (§5) are resolved. Regression coverage is in `cpp/tests/` and runs through `make test`.

## Open findings

### Missing functionality (§3)

- **3.1 — Cancellation:** default mode returns at timeout but cannot stop the worker; static mode only detects overruns after work completes. RTOS cancellation is absent.
- **3.2 — Freestanding support:** no-exceptions/no-RTTI support is implemented; freestanding support remains open.
- **3.3–3.4 — HSM features:** no orthogonal regions, fork/join, entry/exit points, choice/junction pseudostates, or deferred events.
- **3.5–3.6 — Event features:** no priorities, timers, deferred dispatch, or typed/owned payloads.
- **3.7 — Composition:** no subgraph composition primitive.
- **3.8 — Hardware adapters:** no CAN, SPI, I2C, or UART adapters.
- **3.9 — Logging:** no logging abstraction; examples use `std::cout`.
- **3.10 — Scheduling/supervision:** no watchdog, heartbeat, or deadline-monotonic integration.

### Code quality (§4)

- **4.3:** `DefaultConfig` contains constants unused by `std::*` implementations.
- **4.4:** `max_tokens + 1024` in the llama.cpp adapter is unexplained padding.

### HSM, events, and inference (§6–8)

- **HSM (2 open):** orthogonal regions; fork/join, entry/exit-point, and choice/junction pseudostates.
- **Events (7 open):** beyond FIFO dispatch, the layer lacks priorities, timers, deferred and dead-letter handling, backpressure, typed/owned data, subscriber priorities, post-handler observation, HSM integration, lifecycle controls, scheduling, and coalescing.
- **Inference (9 open):** llama.cpp remains a skeleton. Gaps include chat templates, temperature handling, meaningful confidence, version pinning, heap-free storage, context reuse, streaming, stop strings/grammar constraints, separating errors from output, and a larger prompt-builder capture capacity.

### Examples (§9)

- **3 open coverage gaps:** orthogonal regions, EventGraph+HSM, history, hardware, RTOS, multithreading, subgraphs, heap-free application state, llama.cpp, and a standalone timeout example. Timeout behavior is covered in `cpp/tests/test_with_timeout.cpp`.
- The voice assistant uses keyword classification; the ECU HSM example is intentionally shallow.

### Tests and CI (§10)

- **4 open gaps:** CI and static-analysis configuration, coverage measurement, benchmarks, and fuzzing.
- Existing regression tests cover timeout behavior, HSM/storage fixes, and event-queue recovery in default and static modes; `test_no_heap.cpp` checks framework primitives in static mode.
