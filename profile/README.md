<p align="center">
  <a href="https://ownmem.ai">
    <img src="https://ownmem.ai/ownmem-app-icon-512.png" alt="ownmem logo" width="88" height="88" />
  </a>
</p>

<h1 align="center">ownmem</h1>

<p align="center">
  <strong>One zero-knowledge encrypted memory vault for every AI.</strong><br/>
  Use the same Markdown memory across ChatGPT, Claude, Gemini, Claude Code, Codex, Cursor, and Obsidian.
</p>

<p align="center">
  <a href="https://ownmem.ai">Website (ownmem.ai)</a> ·
  <a href="https://ownmem.ai/integrations">Integrations</a> ·
  <a href="https://ownmem.ai/docs">Docs</a> ·
  <a href="https://ownmem.ai/compare">Compare</a> ·
  <a href="https://ownmem.ai/chat">Web Chat</a>
</p>

---

### Quick Start

**Connect coding agents (Claude Code, Codex) with the open-source CLI (`nest mode`):**

```bash
npm install -g @ownmem/cli@latest
ownmem login
ownmem install claude   # or: ownmem install codex
```

**Or connect any MCP client directly:**

```text
https://mcp.ownmem.ai/mcp
```

### Public Repositories

- **[ownmem-ai/cli](https://github.com/ownmem-ai/cli)** — Open-source MIT CLI (`@ownmem/cli`) for local encrypted Markdown sync (`~/ownmem/memories`) and SessionStart/Stop hooks.
- **[ownmem-ai/memory](https://github.com/ownmem-ai/memory)** — Remote MCP server (`ai.ownmem/memory`) listing, client configs, and Claude Code skill.
- **[ownmem-ai/chatgpt-export-to-markdown](https://github.com/ownmem-ai/chatgpt-export-to-markdown)** — Offline zero-dependency converter from ChatGPT `.zip` exports to Obsidian-friendly Markdown.
- **[ownmem-ai/claude-code-memory-example](https://github.com/ownmem-ai/claude-code-memory-example)** — Reproducible A/B benchmark measuring persistent encrypted memory across 36 Claude Code runs.

---

*`ownmem.ai` is a zero-knowledge encrypted AI memory vault (AES-256-GCM + hybrid post-quantum ECDH P-256 + ML-KEM-768) and MCP server. Not affiliated with ownmem.com or the third-party `ownmem` npm package.*
