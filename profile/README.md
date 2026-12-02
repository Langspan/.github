<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://langspan.dev/assets/brand/langspan-lockup-dark.svg">
  <img alt="LangSpan" src="https://langspan.dev/assets/brand/langspan-lockup-light.svg" width="288" height="80">
</picture>

# The shipping layer for AI coding agents.

**Your agents write code faster. Get working software to customers sooner.**

AI agents can finish their tasks without completing one working feature.
LangSpan coordinates their work, catches conflicting edits early, and checks
the combined changes before they land. It works with multiple tools or one
Claude Code session using subagents.

[![Latest stable release](https://img.shields.io/github/v/release/Langspan/LangSpan.dev?style=flat-square&labelColor=151513&display_name=tag&sort=date&color=A34A34)](https://github.com/Langspan/LangSpan.dev/releases/latest) [![Rust checks on main](https://github.com/Langspan/LangSpan.dev/actions/workflows/check.yml/badge.svg?branch=main&event=push)](https://github.com/Langspan/LangSpan.dev/actions/workflows/check.yml) [![Core license](https://img.shields.io/github/license/Langspan/LangSpan.dev?style=flat-square&labelColor=151513&color=3F3E44)](https://github.com/Langspan/LangSpan.dev/blob/main/LICENSE) [![Supported release platforms: macOS and Linux](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-3F3E44?style=flat-square&labelColor=151513)](https://langspan.dev/#start) [![Project website](https://img.shields.io/badge/website-langspan.dev-3F3E44?style=flat-square&labelColor=151513)](https://langspan.dev/)

For example, one agent edits a function while another is still working against its old version. LangSpan brings the change to the second agent before the results are integrated.

```text
Command blocked by PreToolUse hook: LangSpan coordination conflict.
```

The refusal below is from a [recorded Codex session](https://github.com/Langspan/LangSpan.dev/blob/main/docs/evidence/codex-real-host/README.md#2-a-conflicting-edit). LangSpan uses your existing Git and CI workflow. It is not a deployment platform.

**[Get LangSpan](https://github.com/Langspan/LangSpan.dev/releases/latest)** · [Try the product](https://langspan.dev/) · [Explore LangSpan Live](https://langspan.dev/#dashboard)

<a href="https://langspan.dev/#edit-coordination">
  <picture>
    <source media="(max-width: 600px)" srcset="https://langspan.dev/assets/product/langspan-overview-compact.svg">
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="https://langspan.dev/assets/product/langspan-card-dark-still.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="https://langspan.dev/assets/product/langspan-card-light-still.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://langspan.dev/assets/product/langspan-card-dark.svg">
    <img src="https://langspan.dev/assets/product/langspan-card-light.svg" alt="LangSpan: in a shared checkout Agent A holds src/auth/session.ts, Agent B’s overlapping request is refused, and B independently chooses tests/session.test.ts." width="1300">
  </picture>
</a>

*One part of the shipping workflow: avoiding overlapping edits. [Integration checks and quickstart](https://github.com/Langspan/LangSpan.dev).*

Open source under Apache-2.0. Local by default; opt-in awareness across machines. People set direction and review the combined result.
