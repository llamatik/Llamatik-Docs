---
title: "Guides"
weight: 20
---

Practical guides for the most important Llamatik workflows.

## v2.0 SDK guides

- [SDK Overview](sdk-overview/) — module structure, Chat, Models, RAG, Assistant facade
- [Agent Framework](agent-framework/) — `Agent { }` DSL, memory, streaming, tools, workflows
- [Agent Platform](agent-platform/) — `AgentRuntime`, permissions, profiles, audit, built-in tools, the observe loop, desktop calendar
- [Agent web search](agent-web-search/) — opt-in web search and page reading, DuckDuckGo, Brave, your own SearXNG, sources, consent

## The Llamatik app

- [Choosing and downloading models](choosing-and-downloading-models/) — the first download chosen for the device, agent ratings, split models, resumable downloads
- [Open models from Hugging Face](hugging-face-links/) — `llamatik://open_from_hf` links, the import screen, platform support
- [Share this device](share-this-device/) — use this device as a server for your other devices, with live speed

## Llamatik Server

- [Llamatik Server](../llamatik-server/) — self-hosted HTTP backend that exposes the complete core API over HTTP
- [Connecting to a server](connecting-to-a-server/) — use a server from the app: discovery, streaming, status dot, fallback, unencrypted-traffic warning

## Core (`:core`) guides

- Text generation
- Embeddings
- Streaming
- Generation parameters
- Schema-constrained JSON
- KV cache and sessions
- Concurrent sessions
- Stable Diffusion image generation — including progress reporting and ControlNet
- [Video generation](video-generation/) — `txt2video`, `supportsVideoGeneration`, frame parsing, gallery save, upscaling
- Whisper speech-to-text
- Multimodal vision (VLM)
- Multi-Token Prediction (MTP)
- [LoRA adapters](lora-adapters/) — load, stack and hot-swap fine-tuned adapters, exporting from Unsloth
- Building from source (GPU backends)
