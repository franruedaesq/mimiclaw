# MimiClaw Capabilities and Architecture

## Overview
MimiClaw is a highly optimized, bare-metal C/FreeRTOS firmware designed to turn a $5 ESP32-S3 chip into a personal AI assistant. It operates without a heavy OS (no Linux, no Node.js) and connects directly to Telegram and WebSocket clients.

## Core Capabilities

### 1. AI Agent Loop (ReAct Pattern)
- **Functionality:** MimiClaw implements an autonomous agent loop capable of reasoning and using tools. When it receives a message, the LLM decides whether to answer directly or call a tool to gather more information.
- **Provider Agnostic:** It supports switching between Anthropic (Claude) and OpenAI (GPT) APIs at runtime without recompiling.
- **Loop Architecture:** The agent can iterate up to 10 times per request (e.g., LLM decides to search the web -> executes search -> reads results -> synthesizes final answer).

### 2. External Tool Integration
- **Functionality:** The LLM can interact with the outside world through predefined C-functions registered as tools.
- **Current Tools:**
  - `web_search`: Uses Tavily or Brave APIs to pull current information from the internet.
  - `get_current_time`: Fetches the current date and time via HTTP.
  - `cron_add`, `cron_list`, `cron_remove`: Allows the AI to schedule its own future tasks.

### 3. Long-Term and Short-Term Memory
- **Functionality:** All state is saved to the local 12MB SPIFFS flash partition as plain text files, ensuring the AI "remembers" between reboots.
- **File Structure:**
  - `SOUL.md`: Defines the bot's core personality.
  - `USER.md`: Stores information about the user (preferences, name, etc.).
  - `MEMORY.md`: Long-term persistent facts the bot decides to save.
  - `YYYY-MM-DD.md`: Daily rolling logs of events.
  - `tg_<chat_id>.jsonl`: Per-chat short-term conversation history.

### 4. Autonomous Scheduling (Cron) & Heartbeat
- **Cron Service:** The AI can use the `cron_add` tool to schedule recurring (e.g., "every 3600 seconds") or one-shot tasks. These are saved to `cron.json` and survive reboots. When a cron job fires, a prompt is injected into the agent loop.
- **Heartbeat System:** A background task periodically checks `HEARTBEAT.md` for unfinished checklist items (e.g., `- [ ] Check the weather`). If found, it prompts the AI to act on them autonomously, making the assistant proactive rather than just reactive.

### 5. Multi-Channel Communication
- **Telegram Integration:** Built-in long-polling client that directly talks to the Telegram Bot API over HTTPS.
- **WebSocket Gateway:** Hosts a local WebSocket server (port 18789) allowing LAN clients (like web dashboards or other ESP32s) to chat with the agent.
- **Serial CLI:** A robust REPL console over USB/UART for debugging, modifying NVS configuration (WiFi, API keys), and reading/writing memory files without recompiling.

### 6. Hardware Optimization & Concurrency
- **Dual-Core Design:** Network I/O (Telegram polling, WebSockets) is pinned to Core 0, while heavy AI logic (JSON parsing, Context building) runs on Core 1.
- **OTA Updates:** Supports Over-The-Air firmware updates directly from the network.
- **Proxy Support:** Can route HTTPS traffic through an HTTP CONNECT tunnel, useful for restrictive networks.

## How it Works (Data Flow)

1. A message arrives via Telegram or WebSocket (Core 0).
2. It's pushed to a FreeRTOS Inbound Queue.
3. The Agent Loop (Core 1) pops the message.
4. It reads SPIFFS to load `SOUL.md`, `MEMORY.md`, and recent chat history.
5. It formats a massive JSON payload and sends it to Anthropic/OpenAI via HTTPS.
6. The response is parsed. If the LLM requests a tool (e.g., `web_search`), the ESP32 executes the HTTPS search request, appends the result to the context, and calls the LLM again.
7. Once a final text answer is generated, it is pushed to the Outbound Queue.
8. Core 0 routes the response back to the original channel (Telegram/WebSocket).