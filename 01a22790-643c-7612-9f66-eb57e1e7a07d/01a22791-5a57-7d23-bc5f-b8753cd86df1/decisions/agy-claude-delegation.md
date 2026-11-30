---
kind: decision
abstract: Antigravity orchestrates Claude Code CLI (v2.1.332) via claude_delegate.py with two-sided deterministic hooks, v2.1.302+ flag pinning, automatic nonhuman hygiene, and ephemeral ai-memory gating.
entities:
- antigravity
- claude-cli
- nonhuman
- ai-memory
- hooks
tags:
- delegation
- security
- hooks
pinned: true
tier: semantic
type: Decision
generated:
  by: process:ai-memory/3.6.5
  at: 2026-11-30T19:47:11Z
---
# Antigravity -> Claude Code CLI Delegation Architecture

**Status:** accepted

## Context
Claude Code v2.1.302+ changed headless `claude -p` defaults (implicit runs can revert to manual mode and silently deny edits; `subagent_type: "fork"` enabled by default). Unvetted third-party MCP bridges and hook packs carry high prompt-injection risk and often default to `--dangerously-skip-permissions`.

## Decision
1. **Topology:** Antigravity (`agy`) is always the orchestrator and local Claude CLI (`/fzi/ids/ir517/.local/bin/claude`, verified v2.1.332) is the delegated worker. Reverse-direction `claude -> agy` calls are prohibited and blocked in `~/.claude/hooks/pre_tool_guard.py`.
2. **Delegation Wrapper:** Use `~/.gemini/config/skills/claude-cli-review/scripts/claude_delegate.py` (pins `CLAUDE_CODE_FORK_SUBAGENT=0`, `--permission-mode`, `--permission-prompts none`, `--max-budget-usd`, `--no-session-persistence`, auto-appends `nonhuman` agent-to-agent hygiene, checks `.permission_denials`, and sets `CLAUDE_DELEGATE_EPHEMERAL=1` so ephemeral sub-runs do not pollute `ai-memory` handoffs).
3. **Two-Sided Deterministic Guardrails:**
   - Orchestrator (`~/.gemini/config/hooks/pre_command_global.py`): enforces `--model`, explicit `--permission-mode` on `-p`, heredoc/`--` with `--tools`, and `force_ask` on `opus`, `--bare`, `--safe-mode`, and permission bypasses.
   - Worker (`~/.claude/settings.json` + `~/.claude/hooks/pre_tool_guard.py`): stdlib-only fail-closed exit code `2` guard blocking destructive compound Bash, Bash secret bypasses, config/`.git` tampering, and reverse `agy` calls; paired with `permissions.deny` (`Agent(fork)` + secret reads) and `CLAUDE_CODE_FORK_SUBAGENT="0"`.

## Consequences
- Zero third-party hook/MCP supply-chain exposure; no `claude mcp serve` tool-schema/RAM overhead in Antigravity.
- Interactive Claude sessions still log normally to `ai-memory` while ephemeral `claude_delegate.py` reviews stay clean unless `--persist-session` is passed.