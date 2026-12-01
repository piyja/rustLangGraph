# embeddedGraph

A zero third-party dependency C++20 library for stateful, graph based applications on embedded and edge systems. The core works without AI: nodes update application state and edges route execution. Optional inference adapters add AI calls to the same graph.

## What’s included

- `embg::Graph<S>`: node pipelines, conditional routing, cycles, step observation, interrupts, and a max-step bound.
- `embg::hsm::HSM<S>`: hierarchical states, entry/exit actions, event propagation, shallow history, and LCA-based transitions.
- `embg::event::EventGraph<S>`: FIFO event queue with pub/sub handlers and fan-out.
- Embedded helpers: confidence routing, degraded-mode graph selection, and a timeout wrapper.
- Inference interface with a `StubEngine`; optional llama.cpp integration.
- Fixed-capacity storage for the core in `EMBG_STATIC_ALLOC` mode.

## Quick start

Requires a C++20 compiler (GCC 10+ or Clang 12+).

```bash
cd cpp
make          # build the nine examples
make run      # build and run them
make test     # run regression tests in supported modes
make STATIC=1 # build using fixed-capacity core storage
```

`make check` builds both modes and compares example output. Static mode uses fixed-capacity storage for framework types; application state and external libraries must also avoid heap allocation if the whole program needs to be heap-free. Tune capacities in `cpp/include/embg/config.hpp`.

Minimal graph:

```cpp
embg::Graph<State> graph;
graph.add_node("read", [](State& s) { s.value = read_sensor(); })
     .add_node("act", [](State& s) { s.output = s.value > s.limit; })
     .add_edge("read", "act")
     .set_entry("read");
graph.run(state);
```

See the headers in `cpp/include/embg/` for the public APIs. Define `EMBG_WITH_LLAMACPP` and link llama.cpp to enable the optional adapter; it is not available in static allocation mode.

## Examples and demo

The nine examples in `cpp/examples/` cover graph pipelines, agent loops, confidence routing, degraded operation, HSMs, inference, event processing, and a keyword-based voice assistant. The assistant is a demonstration, not production speech recognition.

A browser based voice assistant demo with a C++ HTTP server is in [`cpp/examples/voice-assistant/`](cpp/examples/voice-assistant/). See its [README](cpp/examples/voice-assistant/README.md) for run instructions.

## Known limits

This is an evolving framework, not a safety-certified or bare-metal-ready implementation. Static mode does not guarantee an end-to-end heap-free application. Default-mode timeout returns at the deadline but cannot cancel the worker; static mode detects overruns after the work completes. The llama.cpp adapter is a basic integration skeleton. Event priorities/timers, typed event payloads, orthogonal HSM regions, and subgraph composition are not implemented.

The full open-item audit is in [`brutal-ai-review.md`](brutal-ai-review.md).

## License

MIT
