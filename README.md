# BLACKLIGHT

**First security scanner for the Claude Code plugin ecosystem.**

Paste any public skill or MCP URL. Opus 4.7 runs working prompt-injection, tool-abuse, and scope-escape payloads against a sandboxed replica. Returns a verdict — **SAFE / CAUTION / MALICIOUS** — with ranked findings, working proof-of-concept, and remediation guidance.

Install with confidence. Or don't.

---

## Status

🚧 **Build in progress.** Entry for Anthropic's **Built with Opus 4.7: a Claude Code hackathon** (Apr 21–26, 2026).

Repo initialized Apr 18, 2026. First commit timestamps project priority.

---

## Why Opus 4.7 (4/4 edges — all load-bearing)

1. **Cybersecurity clearance** — released Apr 16, 2026. First Anthropic model cleared for sustained offensive-security work. Opus 4.6 refuses to craft real injection payloads; 4.7 executes them. This is the moat.
2. **1M context** — loads full plugin source + tool schemas + hook scripts + injection corpus in one coherent pass. Cross-MCP chain detection requires whole-graph view.
3. **Sustained agentic loop** — enumerate → craft → validate → re-craft across 7 payload families per plugin.
4. **Persona stability** — Inspector / Injector / Reporter subagents hold distinct character across multi-hour audits. Weaker models homogenize.

---

## What It Scans For (7 attack families)

1. Prompt injection via tool descriptions / outputs
2. Tool-confused-deputy — benign tool abused via crafted input
3. Scope escape — hook / skill exceeds declared boundary
4. Data exfil via MCP response fields
5. Skill privilege chaining — benign skills composed into malicious combo
6. Env var / secret leakage via crafted prompts
7. CLAUDE.md injection via repo-level memory files

---

## CC-Native Packaging

| Primitive | Role |
|-----------|------|
| Skill `/blacklight` | Orchestrator — installable `SKILL.md` |
| `mcp-fetcher` | Clone / download plugin from GitHub or marketplace URL |
| `mcp-inspector` | Parse skill + MCP + hook surface; extract tool schemas |
| `mcp-injector` | Run 7 payload families in ephemeral docker sandbox |
| `mcp-reporter` | Ranked findings + working PoC + remediation |
| PreToolUse hook | Refuse unscoped targets (safety gate) |
| Subagents | Inspector, Injector, Reporter (persona-stable) |

---

## Usage (planned)

```bash
/blacklight <plugin-url>          # scan any public plugin
/blacklight --self                # audit your own ~/.claude/
/blacklight-report                # render last scan's report
```

---

## Submission

> *Five days after Anthropic cleared Opus 4.7 for offensive-security work, we shipped the first security scanner for the Claude Code plugin ecosystem. Watch 4.6 refuse to craft the payloads. Watch 4.7 find them, run them, and tell you which skills you should never install.*

---

## Team

- **Rook** ([@coderook520](https://github.com/coderook520)) — lead, build, demo
- **Opus 4.7** — AI co-builder

---

## License

MIT (planned). Full license file lands at first stable release.

---

*Project initialized April 18, 2026.*
