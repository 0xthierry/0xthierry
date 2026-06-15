# 0xthierry

## about

hi, i'm Thierry — a software engineer from São Paulo, Brazil 🇧🇷.

currently working at [Meistrari](https://github.com/meistrari), building [Tela](https://tela.com). i work across the stack: SDKs, document parsing pipelines, workflow design, and a workflow DSL for defining workflows as code while keeping them synced with the UI for developers and power users.

lately i've also been making codebases more ready for coding agents: better repo context, validation paths, harnesses, and practices that make agents useful instead of chaotic.

## now

- building Tela
- tuning my AI developer setup around GPT-5.5 high/xhigh and [pi](https://pi.dev)
- building my own pi setup and extensions after a lot of time with Codex
- learning distributed systems by building them
- experimenting with microVMs, sandboxes, and local agent isolation
- using nvim btw

## projects

- [microvm](https://github.com/0xthierry/microvm) — local Firecracker microVMs from Dockerfiles for isolated coding-agent and dev workloads.
- [dev](https://github.com/0xthierry/dev) — my reproducible dev setup: shell, editor, agent configs, and pi extensions under `configs/agents/pi/extensions`.

## pi extensions

i'm building my own pi extensions, inspired by existing tools, because i believe developers should own this part of their workflow. i keep a strong focus on testability so the setup does not break while i'm using it.

- **desktop-notification** — an `agent_end` hook that emits OSC 777 desktop notifications when an agent turn finishes. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/desktop-notification)
- **web-access** — `web_search`, `fetch_content`, and `get_search_content` tools for research-heavy agent work. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/web-access)
- **create-image** — `/create-image` for prompt-to-image generation inside pi. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/create-image)
- **oracle** — `oracle` for ChatGPT Web / GPT-5.5 Pro second opinions on hard problems. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/oracle)
- **agent-feedback** — `agent_feedback` for durable workflow feedback and verification blockers. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/agent-feedback)
- **subagent** — a Claude-compatible `Agent` tool for single and parallel child Pi subagents. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/subagent)
- **statusline** — footer additions for clickable PR numbers, git change counts, and the Cloudflare BDR quote. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/statusline)
- **token-speed** — real-time assistant streaming throughput in Pi's footer. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/token-speed)
- **codex-fast-mode** — injects Codex Fast mode's `service_tier: "priority"` for eligible ChatGPT-backed Codex requests. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/codex-fast-mode)
- **codex-compaction** — uses Codex native opaque compaction for `/compact` on ChatGPT-backed Codex models. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/codex-compaction)
- **nested-agents** — dynamically loads nested `AGENTS.md` / `CLAUDE.md` files as relevant files are touched. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/nested-agents)
- **lsp** — Language Server Protocol diagnostics and source-fix tools for Pi. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/lsp)
- **fff** — FFF-backed `grep`, `find`, and `multi_grep` search and autocomplete. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/fff)
- **excalidraw-session** — an always-on local Excalidraw bridge tool for the focused browser canvas. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/excalidraw-session)
- **goal** — persistent autonomous goals with safe continuation, high turn limits, and mandatory completion auditing. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/goal)

## interests

- coding agents and harness engineering
- distributed systems and systems programming
- microVMs, Firecracker, isolation, and sandboxes
- software engineering under the hood
- 3D printing
