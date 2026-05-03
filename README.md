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
- [CodexBarOmarchy](https://github.com/0xthierry/CodexBarOmarchy) — a terminal-first AI provider usage dashboard for Omarchy, focused on Codex, Claude, and Gemini.
- [dev](https://github.com/0xthierry/dev) — my reproducible dev setup: shell, editor, agent configs, and pi extensions under `configs/agents/pi/extensions`.

## pi extensions

i'm building my own pi extensions, inspired by existing tools, because i believe developers should own this part of their workflow. i keep a strong focus on testability so the setup does not break while i'm using it.

- **create-image** — `/create-image` for prompt-to-image generation inside pi. it supports `nano-banana` through Gemini Web and `chatgpt-web` through an authenticated ChatGPT web session/subscription, saving outputs back into the current project. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/create-image)
- **desktop-notification** — an `agent_end` hook that emits OSC 777 desktop notifications when a turn finishes, with sanitized and truncated assistant output. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/desktop-notification)
- **web-access** — `web_search`, `fetch_content`, and `get_search_content` tools for research-heavy agent work. search uses Exa, Brave Search / LLM Context, Tavily, and Codex CLI as a fallback; fetch handles GitHub repos/files, YouTube via Gemini Web, Medium cookies, direct Readability/Jina, and stored long-content retrieval. [see it](https://github.com/0xthierry/dev/tree/main/configs/agents/pi/extensions/web-access)

## interests

- coding agents and harness engineering
- distributed systems and systems programming
- microVMs, Firecracker, isolation, and sandboxes
- software engineering under the hood
- 3D printing
- breaking things, then building them back better
