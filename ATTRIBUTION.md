# Attribution

## Upstream source

- Project: `addyosmani/agent-skills`
- Original author: Addy Osmani
- Original skill: `skills/documentation-and-adrs/SKILL.md`
- Exact source commit: `e997ac5b9a74eab332d5e9793bb38a38c8cfdd74`
- Commit-pinned source: https://github.com/addyosmani/agent-skills/tree/e997ac5b9a74eab332d5e9793bb38a38c8cfdd74/skills/documentation-and-adrs
- Upstream copyright: Copyright (c) 2025 Addy Osmani
- Upstream license: MIT, reproduced in full in `LICENSE`

## Kimi port

Kimi port by WestSen2. The plugin manifest and skill scaffold were generated through the Kimi plugin scaffold, then the upstream workflow was adapted into the bundled `SKILL.md`.

Changes from the pinned source:

- Retained only the portable `name` and `description` skill frontmatter.
- Adapted agent documentation guidance to Kimi and generic project instruction files.
- Added explicit source-evidence, inference-labeling, and verification requirements.
- Added a strict read-only Git boundary and prohibited automatic Git mutations.
- Removed placeholder-comment examples and unresolved markers from the converted instructions.
- Preserved the ADR, API documentation, changelog, prose-review, and drift-review workflows.
- Added this attribution, standalone installation guidance, complete localization, and the full MIT license.

The resulting plugin is self-contained. It includes no hooks, setup scripts, symlinks, MCP servers, or references to unbundled skills.
