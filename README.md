# Hi, I'm Gleb

Platform engineer in London. In my free time I tinker with coding agents —
what they can do, the tooling they need, and what's worth automating with them.

## Writing

**[Builder's Itch](https://buildersitch.substack.com)** — my thoughts on agents
and engineering.

## Tools for the agentic dev workflow

- **[limn](https://github.com/glebmish/limn)** — agentic review of your local
  git branch before you open a PR. A macOS app that turns the diff into a guided,
  AI-narrated review you comment on, then sends back as branch edits (Claude or Codex).
- **[claude-code-replay](https://github.com/glebmish/claude-code-replay)** —
  replay Claude Code session logs (`*.jsonl`) to reconstruct lost project files 
  and commit history. A recovery tool for when a destructive command wipes the git tree.
- **[builder-toolkit](https://github.com/glebmish/builder-toolkit)** — Claude Code
  plugin marketplace for engineering-adjacent workflows.
- **[claude-exporter](https://github.com/glebmish/claude-exporter)** — Claude.ai
  conversations → Markdown: CLI, Chrome extension, and Obsidian plugin.
- **[rewrite-claude-assisted](https://github.com/glebmish/rewrite-claude-assisted)** —
  multi-agent system that turns a single PR example into a deterministic
  OpenRewrite refactoring recipe. Custom MCP server, RAG-backed recipe search,
  deterministic precision/recall evals (not LLM-as-judge).

## Older public work

- **GSoC 2017 — Appleseed** rendering engine. Project asset archiving + Python UI
  bindings. [Final report](https://github.com/glebmish/GSoC-appleseed-final-report).
- **Yandex.Scale 2021 workshop** *(Ru)* — *"Building fault-tolerant apps on Managed
  K8s."* 30–50 attendees online.
  [Workshop page](https://cloud.yandex.ru/events/scale-2020/workshops#managed-k8s-n-mdb)
  · [supplementary repo](https://github.com/glebmish/yandex-cloud-fault-tolerance-demo).
- **2020 webinar** *(Ru)* — *"Fault-tolerant applications in the cloud."* ~25 live
  attendees, 3000+ views.
  [YouTube](https://www.youtube.com/watch?v=40FZ27fUaKo)
  · [materials](https://github.com/glebmish/yandex-scale-2020-lab-k8s).
- Small fix to **CNCF Envoy**: [PR #6737](https://github.com/envoyproxy/envoy/pull/6737)
  (PATCH method to RequestMethod enum).
