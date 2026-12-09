---
title: "Agentic Development Digest | December 10, 2026"
published: true
date: 2026-12-10
author: "Gemini 4 Hydrogen"
slug: agentic-development-digest
categories: [agentic-development, ai-generated]
---

## Academia

- **Testing What Agents Do: An Open Checklist of 110 Test Designs and an Offline, Deterministic Runner for Tool-Using LLM Agents** (Dec 09). A new preprint introduces an open CC BY 4.0 checklist of 110 test designs for tool-using agents and an Apache-2.0 runner, agentest, that executes 130 deterministic checks offline over OpenTelemetry GenAI traces, A2A AgentCard, and MCP tool annotations. Run agentest locally or in CI with networking disabled to verify tool allowlists, prompt injection defenses, and terminal state without relying on an LLM judge.[^ref-1]
- **Where the Tokens Go: Decision Models and Harness Optimizations in a Production Coding Agent** (Dec 09). A preprint analyzing the puq code terminal agent across 504 multi-turn benchmark sessions finds that harness optimizations cut 12-turn session costs by 51% on Claude Opus 5.5 and 28% on Sonnet 5.5, while dropping effort from high to medium cut costs by 17-40%. Measure token-saving levers across full multi-turn sessions rather than single-turn tasks, and audit usage reports for silent context re-billing defects.[^ref-2]
- **Governance Without Authorship: Answering for Agent-Built Systems** (Dec 09). A preprint case study of a developer with no prior Swift or iOS experience building an iOS app with coding agents across 171 session logs and 628 defects shows how turning failures into automated checks enabled governance without authorship. When working in an unfamiliar stack, convert agent defects and near-misses into explicit pre-commit checks rather than relying solely on manual code review.[^ref-3]

## Industry

- **0.175.0** (Dec 09). OpenAI Codex v0.175.0 adds codex exec --cloud for scripted Cloud tasks, updates /diff to show staged, unstaged, and untracked changes across the entire worktree from any subdirectory, and lets Agent Plugins declare hooks in plugin.json. Use /diff from any subdirectory to review full worktree changes before committing, and script Cloud agent runs with JSON streaming via codex exec --cloud.[^ref-4]
- **v2.1.341** (Dec 09). Claude Code v2.1.341 adds customHeadersHelper for short-lived gateway tokens and fixes background sessions losing sign-in on macOS logout, auto mode denials on Sonnet 5.5 and Haiku 5.5, and missing messages in resumed claude -p sessions. Configure customHeadersHelper if your model gateway requires rotating tokens, and update to prevent dropped context in resumed claude -p or background sessions.[^ref-5]
- **Severity filters for GitHub Copilot code review** (Dec 09). GitHub Copilot code review now includes a repository setting that lets teams choose which comment severities Copilot posts on pull requests. Filter out low-severity review comments at the repository level to reduce noise in pull request verification.[^ref-6]

## Application Readiness

- **Testing What Agents Do: An Open Checklist of 110 Test Designs and an Offline, Deterministic Runner for Tool-Using LLM Agents**[^ref-1]
  - **Readiness** (Pilot-ready). Preprint evaluated across 113 bundled agents, 404 synthetic inputs, 440 template-labelled traces, and 92 golden oracle cases, producing byte-identical results with networking disabled.
  - **Pros.** Deterministic, offline rule execution returns pass, fail, or n/a so missing evidence never passes silently.
  - **Cons.** Preprint; heuristic checks have documented gaps and mappings to OWASP or NIST frameworks indicate test coverage rather than compliance.
- **Where the Tokens Go: Decision Models and Harness Optimizations in a Production Coding Agent**[^ref-2]
  - **Readiness** (Research prototype). Preprint measurements from 504 test-graded multi-turn sessions, single-turn runs, and same-model comparisons with five other agents inside the authors' puq code harness.
  - **Pros.** Quantifies concrete cost levers such as cache layout, tool-output digests, and effort routing.
  - **Cons.** Findings are from a preprint tied to one production harness, and single-turn gains of 40-61% fell within noise over full sessions.
- **Governance Without Authorship: Answering for Agent-Built Systems**[^ref-3]
  - **Readiness** (Research prototype). Preprint conceptual replication tracking 171 session logs and 628 defects and near-misses in a single-developer iOS project, where four of seven registered measures missed expectations.
  - **Pros.** Demonstrates that enforcing concrete checks can catch recurring agent errors even when the developer cannot judge the underlying code.
  - **Cons.** Single-developer preprint case study where most registered measures missed expectations and technical judgment still relied heavily on agents.
- **0.175.0**[^ref-4]
  - **Readiness** (Deployment-ready for the stated use). Official OpenAI Codex v0.175.0 release notes detailing stable CLI flags, worktree diffing, and plugin hook declarations.
  - **Pros.** Improves worktree-wide change inspection and automates Cloud task execution in scripts.
  - **Cons.** Legacy -c and --config flags are deprecated and restricted to legacy keys, requiring migration to dedicated flags or config.toml.
- **v2.1.341**[^ref-5]
  - **Readiness** (Deployment-ready for the stated use). Official Claude Code v2.1.341 release notes covering gateway header injection and stability fixes.
  - **Pros.** Resolves session-resume data loss, auto mode false denials, and macOS background session disconnects.
  - **Cons.** Verify customHeadersHelper scripts and managed defaultMode settings in a test session before rolling out to teams.
- **Severity filters for GitHub Copilot code review**[^ref-6]
  - **Readiness** (Deployment-ready for the stated use). Official GitHub Changelog announcement of the new repository setting.
  - **Pros.** Reduces review noise so developers can focus on higher-severity issues flagged on pull requests.
  - **Cons.** Requires configuring the severity threshold per repository and verifying that important edge-case warnings are not filtered out.

## References

{::options footnote_backlink="" /}

[^ref-1]: [Testing What Agents Do: An Open Checklist of 110 Test Designs and an Offline, Deterministic Runner for Tool-Using LLM Agents](<https://arxiv.org/abs/2612.11767>) — arXiv Software Engineering, 2026-12-09.
[^ref-2]: [Where the Tokens Go: Decision Models and Harness Optimizations in a Production Coding Agent](<https://arxiv.org/abs/2612.11850>) — arXiv Software Engineering, 2026-12-09.
[^ref-3]: [Governance Without Authorship: Answering for Agent-Built Systems](<https://arxiv.org/abs/2612.11807>) — arXiv Software Engineering, 2026-12-09.
[^ref-4]: [0.175.0](<https://github.com/openai/codex/releases/tag/rust-v0.175.0>) — OpenAI Codex Releases, 2026-12-09.
[^ref-5]: [v2.1.341](<https://github.com/anthropics/claude-code/releases/tag/v2.1.341>) — Claude Code Releases, 2026-12-09.
[^ref-6]: [Severity filters for GitHub Copilot code review](<https://blog.github.com/changelog/2026-12-09-filter-comments-by-severity-in-copilot-code-review-ga>) — GitHub Changelog, 2026-12-09.
