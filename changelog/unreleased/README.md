# Unreleased

Changes since v0.1.5. The version number is assigned at release, when this folder is renamed.

- [2026-07-30] Workspace Memory: an agent keeps long-term notes between Sessions under `agent_state/memory/` topic files in two scopes (one per Workspace, plus an Agent-level `memory/agent/` every Session reads) and one shared index, with only the index entering the context and bodies read on demand. A temporary Workspace gets the Agent scope only, and the Web App gains a Memory page — an Agent → scope → topic file tree with an editor — that keeps the index in step with a rename or delete, plus a Memory tab in Agent settings for the switch. Existing agents are unchanged until they adopt the `{{MEMORY}}` placeholder. ([details](2026-07-30-workspace-memory.md))
