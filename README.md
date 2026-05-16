# AXON

> Because apparently the healthiest solution for personal organization was to build a hybrid agent with persistent memory, local automation, and the potential to slowly evolve into a semi-omniscient operational entity living inside your Obsidian vault.
> Humanity invented notebooks. You chose distributed cognitive engineering. Beautiful.

---

# Overview

**AXON** is a modular operational assistant designed for persistent memory, local automation, and controllable AI orchestration.

The system is built around:

* an interchangeable **LLM backend** for reasoning and planning
* **Obsidian** as persistent memory
* **Python** as the orchestration layer
* **Local tools** for controlled execution

The architecture is intentionally **model-agnostic**, allowing integration with providers such as:

* Anthropic
* OpenAI
* Ollama
* OpenRouter
* local models
* or any compatible API endpoint

Because attaching your entire infrastructure to a single AI provider is basically technological emotional dependency.

The goal is not to create a “conscious AI.”
At least not officially.

The actual objective is to build a system capable of:

* maintaining persistent context
* retrieving relevant information
* planning actions
* automating workflows
* logging everything
* operating predictably and observably

All without surrendering your digital existence to a subscription dashboard glowing with startup gradients and investor optimism.

---

# Architecture

```text
                 ┌─────────────────┐
                 │   LLM Backend   │
                 │ Reasoning Layer │
                 └────────┬────────┘
                          │
                   Prompt + Context
                          │
                 ┌────────▼────────┐
                 │     Python      │
                 │  Orchestrator   │
                 └────────┬────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
        ▼                 ▼                 ▼
 ┌────────────┐   ┌──────────────┐   ┌────────────┐
 │  Obsidian  │   │ Local Tools  │   │    Logs    │
 │   Memory   │   │  Execution   │   │Observability│
 └────────────┘   └──────────────┘   └────────────┘
```

---

# Core Principles

## Source of Truth

The Obsidian vault is the system’s single source of truth.

---

## Controlled Actions

The model may decide *what* should happen, but execution is always mediated through controlled local tools.

---

## Observability

Everything must be logged:

* prompts
* responses
* actions
* errors
* token usage

Because debugging autonomous systems without logs is basically ritualistic digital archaeology.

---

## Safety

Sensitive or destructive actions require confirmation before execution.

---

# Tech Stack

| Component    | Role                      |
| ------------ | ------------------------- |
| Python       | Core orchestration        |
| LLM Provider | Reasoning and planning    |
| Obsidian     | Persistent knowledge base |
| Markdown     | Memory structure          |
| Local Tools  | Controlled execution      |
| JSON         | Structured communication  |

---

# Memory Structure

The Obsidian vault acts as the system’s persistent memory layer.

Example structure:

```text
vault/
│
├── identity.md
├── rules.md
├── context.md
│
├── tasks/
│   └── current.md
│
├── logs/
│   └── actions.md
│
└── knowledge/
```

---

# Development Roadmap

## Phase 0 — Foundation

Core operational loop:

* vault reading
* prompt construction
* LLM interaction
* structured responses
* writing back to Obsidian
* token tracking
* logging

---

## Phase 1 — Functional Context Retrieval

Avoid sending the entire vault to the model:

* keyword search
* relevance filtering
* context limits
* lightweight ranking

---

## Phase 2 — Agent Tools

Transform the assistant into an operational agent:

* note creation
* note editing
* task automation
* controlled actions
* confirmation system

---

## Phase 3 — Controlled Decision Loops

Introduce sequential behavior:

```text
read → think → act → log
```

Includes:

* task state tracking
* execution history
* loop protection

Because infinite autonomous loops stop being funny the moment your assistant develops opinions about your filesystem.

---

## Phase 4 — Semantic Memory

Upgrade retrieval capabilities:

* embeddings
* vector search
* similarity retrieval
* semantic memory

---

## Phase 5 — Advanced Interfaces

After the foundation becomes stable:

* voice interaction
* dashboards
* shortcuts
* external automations

---

# Current Status

The project is currently focused on building the foundational architecture before moving into advanced memory systems and autonomous behavior.

Current priorities:

* response schema definition
* vault structure
* logging standards
* context retrieval strategy
* minimal agent workflow

---

# Philosophy

AXON is not about replacing human thinking.

It is about reducing operational friction between:

```text
thinking → organizing → deciding → executing
```

Which, historically speaking, is exactly where most humans dissolve into browser tabs and existential fatigue.

---

# License

MIT License.

Because suffering should remain open source.
