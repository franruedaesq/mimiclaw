# Proposal: Porting MimiClaw to Rust

## Introduction

MimiClaw is currently an impressive AI assistant running entirely in C on the ESP32-S3. This document outlines a proposal to port the project to Rust. The transition aims to improve developer experience, memory safety, and maintainability while preserving the lightweight, low-power characteristics that make MimiClaw exceptional.

## Goals

- **Maintain Feature Parity:** The Rust version must support all existing features: Telegram integration, agent loop (ReAct pattern), Anthropic/OpenAI integrations, tool use, memory storage, cron tasks, and OTA updates.
- **Ensure Memory Safety:** Eliminate buffer overflows, dangling pointers, and other memory-related vulnerabilities inherent in C.
- **Improve Concurrency:** Leverage Rust's `async/await` and robust concurrency primitives to handle dual-core operations (network I/O vs AI processing) more elegantly.
- **Preserve Footprint:** Keep the binary size and memory usage within the constraints of an ESP32-S3 with 16MB Flash and 8MB PSRAM.

## Architecture & Implementation Strategy

### 1. Framework Selection
We will use the `esp-idf-sys` and `esp-idf-svc` crates. This approach allows us to reuse the existing ESP-IDF ecosystem (Wi-Fi, NVS, SPIFFS, OTA) while writing the application logic in idiomatic Rust. It provides a smoother transition compared to a bare-metal (`no_std`) rewrite, as we can slowly replace C components with Rust.

### 2. Phased Rewrite
A complete rewrite from scratch is risky. We propose a phased approach using FFI (Foreign Function Interface):
- **Phase 1 (Foundation):** Set up the Rust build environment within the existing ESP-IDF project (using CMake/Corrosion).
- **Phase 2 (Leaf Nodes):** Rewrite isolated modules in Rust (e.g., cron scheduler, string manipulation, JSON parsing) and call them from C.
- **Phase 3 (Core Logic):** Port the ReAct agent loop, memory management, and tool execution to Rust.
- **Phase 4 (Network & Entry Point):** Port the Telegram API integration, WebSocket gateway, HTTP client, and finally the `app_main` entry point.

### 3. State Management
Rust's ownership model will enforce strict rules on how memory (like the `MEMORY.md` contents or conversation history) is accessed across tasks. We will use `Arc<Mutex<T>>` or message-passing channels to share state safely between the network core and the AI processing core.

## Conclusion

Porting MimiClaw to Rust is a significant undertaking, but it offers substantial long-term benefits in stability and developer productivity. By leveraging the `esp-idf` Rust bindings and taking a phased approach, we can mitigate risks and ensure continuous delivery of features.
