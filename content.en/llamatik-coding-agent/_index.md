---
title: "Llamatik Coding Agent"
weight: 55
bookCollapseSection: true
---

# Llamatik Coding Agent

The **Llamatik Coding Agent** is the agent behind [Llamatik Code](../llamatik-code/), extracted so it runs anywhere: in your terminal, in any editor that speaks the [Agent Client Protocol](https://agentclientprotocol.com) (ACP), or embedded in your own JVM app. It is plain JDK code with no IDE dependency.

- **Local by default** — runs a GGUF model in-process, or talks to a [Llamatik Server](../llamatik-server/) (for example the Llamatik app with [Share this device](../guides/share-this-device/))
- **Safe by default** — every edit is shown as a diff and every command is asked about before it runs
- **Terminal agent** — `llamatik`, interactive or one-shot, scriptable
- **ACP agent** — `llamatik-acp` for Zed, JetBrains AI Assistant, Neovim and other ACP clients
- **Libraries** — `com.llamatik:agent-core` and `com.llamatik:agent-backends` on Maven Central

## Modules

| Module | What it is | Distributed as |
|---|---|---|
| `agent-core` | The agent: loop, prompts, tools, host abstractions. No IDE dependency. | `com.llamatik:agent-core` |
| `backends` | Local llama.cpp engine, Llamatik server client (resumable streaming), network discovery. | `com.llamatik:agent-backends` |
| `cli` | `llamatik`: terminal agent. | distribution archive |
| `acp` | `llamatik-acp`: ACP agent over stdio. | distribution archive |

## Quick links

- **[Getting started](getting-started/)** — build, choose a model, run your first task
- **[Terminal agent](terminal-agent/)** — approvals, slash commands, checks, scripting, sandbox, roles
- **[Configuration](configuration/)** — settings files, inference and agent options, tuning to your machine
- **[ACP editors](acp-editors/)** — use the agent from Zed, JetBrains, Neovim and others
- **[Libraries](libraries/)** — embed `agent-core` and `agent-backends`; release process

> Source: https://github.com/llamatik/Llamatik-Coding-Agent/
