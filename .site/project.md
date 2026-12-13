---
schemaVersion: 1
slug: alter-system-prompt
title: "alter-system-prompt"
tagline: "A Claude Code mod for patching system prompts and tool descriptions via JSON rules."
why: "Sometimes you want surgical tweaks to a coding agent's default instructions or tool descriptions without forking the whole CLI. alter-system-prompt applies declarative find-and-replace rules from a local JSON file."
kind: tool
tags: ["claude-code", "cli", "ai-agents"]
launched: 2026-11-10
links:
  repo: https://github.com/seanperkins/alter-system-prompt
facts:
  platform: ["macOS", "Linux"]
  tech: ["JavaScript", "Claude Code"]
  builtWith: "JavaScript, written with Claude Code"
---

- Rewrites Claude Code's system prompt and tool descriptions using versionable find-and-replace rules in a JSON file.
- Keeps customizations modular, inspectable, and easy to toggle or revert across CLI updates.
