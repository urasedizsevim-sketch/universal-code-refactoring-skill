# Universal Code Refactoring Skill

A lightweight, **language-agnostic and model-agnostic** refactoring skill designed for any LLM (Claude, ChatGPT, Gemini, Ollama, IDE agents). It transforms legacy, messy, or hard-to-read code into clean, modern, and maintainable software following Clean Code principles — **strictly preserving original behavior**.

![Standard](https://img.shields.io/badge/Agent%20Skills-Standard-blue?style=flat-square)
![Compatibility](https://img.shields.io/badge/LLMs-Universal-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-orange?style=flat-square)

---

## Features

- **Universal Compatibility:** Works seamlessly across Claude Projects/Skills, ChatGPT Custom GPTs, Gemini Gems, local models (Ollama, LM Studio), and IDE agents (`opencode`).
- **Behavior Preservation:** Restructures code safely in small, verifiable steps without altering public APIs or runtime logic.
- **Structured Workflow:** Enforces a strict 5-step execution pipeline: **Understand → Diagnose Smells → Plan → Refactor → Verify**.
- **Modular Architecture:** Self-contained `SKILL.md` core paired with optional `references/` (code smell catalogs, checklists) and `examples/` for deeper context.
- **Zero Bloat (YAGNI):** Avoids unnecessary dependencies, over-engineering, or premature abstractions.

---

## Architecture & Tech Stack

- **Standard:** Agent Skills Specification (`universal-code-refactoring`)
- **Supported Languages:** Language-Agnostic (Python, JS/TS, Java, C#, Go, Rust, PHP, etc.)
- **Core Files:**
  - `SKILL.md` — Standalone system instructions & YAML frontmatter
  - `references/` — Clean code checklists, smell catalogs & output templates
  - `examples/` — Before/after refactoring benchmarks (JS & Python)

---

## Usage

Once loaded as a System Prompt, Custom Instruction, or Skill folder, trigger it with any code snippet:

| Prompt | Workflow Output | Description |
| :--- | :--- | :--- |
| `Refactor this code: <code>` | Summary, Smells, Plan, Refactored Code, Rationale & Behavior Check | Analyzes code smells and outputs clean, refactored code with verification notes. |

---

## Custom Development & Inquiries

Looking for custom Python automation, Discord bots, or clean backend solutions?  
Feel free to reach out for inquiries.

- **Discord:** `uras0402_95891`
- **Website:** [urasedizsevim.org](https://urasedizsevim.org)
