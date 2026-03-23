# Integrating MimiClaw into SandOS

## Introduction

This document explores the possibility and architecture of integrating MimiClaw as a WebAssembly (Wasm) application within the [SandOS](https://github.com/franruedaesq/SandOS) framework.

SandOS is a fault-tolerant, low-latency, WebAssembly-sandboxed operating system for robotics built on the ESP32-S3 with the Embassy async framework. It uses a dual-core approach: Core 0 runs a Wasm VM (wasmi) acting as the "Brain," and Core 1 handles hard real-time hardware loops (the "Muscle").

## Why Integrate MimiClaw into SandOS?

MimiClaw's primary function is as a personal AI assistant running locally on an ESP32-S3, processing Telegram messages, running a ReAct agent loop, and executing tools.

Integrating it into SandOS brings several key benefits:

1.  **Hardware Agnosticism via Wasm Sandbox:** SandOS enforces a strict Host-Guest ABI. If MimiClaw runs as a Wasm guest, it becomes blind to the underlying hardware. It doesn't need to know how to toggle pins or drive a display directly; it simply calls ABI functions. This makes MimiClaw highly portable.
2.  **Fault Tolerance:** SandOS isolates the Wasm VM on Core 0. If the AI logic in MimiClaw crashes or enters an infinite loop while processing complex LLM responses or JSON, the real-time robotics loop on Core 1 remains completely unaffected.
3.  **Unified Ecosystem:** SandOS is written in Rust. Compiling MimiClaw to Wasm (e.g., via `wasm32-unknown-unknown` from Rust, or even compiling the existing C code to Wasm if feasible, though Rust is preferable for SandOS integration) allows it to plug seamlessly into the SandOS architecture.

## Proposed Architecture

To make MimiClaw run within SandOS, we would need to adapt its current architecture:

1.  **Compilation Target:** The core logic of MimiClaw (the ReAct agent loop, conversation history management, tool orchestration) must be compiled to WebAssembly (`wasm32-unknown-unknown`).

2.  **Host-Guest ABI Mapping:**
    *   **Network I/O:** MimiClaw currently uses ESP-IDF's Wi-Fi and HTTP client to communicate with Telegram and LLM providers. In SandOS, these network calls must be routed through the Host-Guest ABI. The Wasm guest (MimiClaw) would need to call host functions to send/receive HTTP requests or WebSocket frames. The Rust host on Core 0 would perform the actual network I/O and return the results to the Wasm sandbox.
    *   **Memory (Storage):** MimiClaw relies heavily on SPIFFS and NVS to store `MEMORY.md`, `cron.json`, and conversation history. This requires new ABI calls in SandOS to allow the Wasm guest to read, write, and append to files on the host's flash storage.
    *   **Cron/Scheduling:** The built-in cron scheduler in MimiClaw could run within the Wasm guest, but it would need ABI calls to get the current timestamp (`host_get_time()`) from the host.

3.  **The LLM Pipeline in SandOS:** SandOS Phase 2 introduces an "LLM pipeline (mic → ESP-NOW → PC → intent → ESP32)". MimiClaw could serve as the processing engine *on* the ESP32-S3 for this pipeline.
    *   Audio is captured via SandOS (`host_start_audio_capture()`).
    *   Instead of sending it to a PC, the audio could be processed locally (if a local small model is used) or sent directly to an API (Anthropic/OpenAI) by MimiClaw running in the Wasm sandbox via network ABI calls.
    *   MimiClaw receives the text intent, runs its agent loop, and uses SandOS ABI calls (like `host_draw_eye()` or `host_write_text()`) to react physically.

## Challenges

1.  **Network ABI Complexity:** Exposing full asynchronous HTTP and WebSocket client capabilities through a Host-Guest ABI into a Wasm sandbox is non-trivial and requires careful design to avoid blocking the wasmi interpreter.
2.  **Memory Constraints:** SandOS runs the `wasmi` interpreter on Core 0. The interpreter itself has memory overhead. Running a complex application like MimiClaw (which buffers large JSON strings and conversation histories) inside `wasmi` on an ESP32-S3 (even with 8MB PSRAM) might stretch memory limits tightly.
3.  **Porting Effort:** If MimiClaw is kept in C, compiling it to Wasm and linking it against a custom SandOS ABI is difficult. A rewrite of MimiClaw's core logic into Rust (targeting `wasm32-unknown-unknown`) is the most viable path for this integration, aligning perfectly with the proposal to port MimiClaw to Rust.

## Conclusion

Integrating MimiClaw as a Wasm app within SandOS is an exciting prospect. It aligns with the SandOS vision of a fault-tolerant, sandboxed "Brain" on Core 0. However, it requires significant work: defining new network and storage ABIs in SandOS and porting MimiClaw's core logic to compile to WebAssembly, ideally by rewriting it in Rust first.
