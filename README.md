# Documentation and ADRs

A standalone Kimi skill plugin for architecture decision records, API documentation, changelogs, prose preservation, and documentation-drift reviews. It grounds factual claims in inspected source files, tests, user-supplied context, and read-only Git evidence.

## Included

- `skills/documentation-and-adrs/SKILL.md`: the complete Kimi workflow
- `locales/zh-CN.json`: fully translated Simplified Chinese interface copy
- `ATTRIBUTION.md`: exact upstream commit and porting changes
- `LICENSE`: the complete upstream MIT license

No MCP server, executable helper, hook, setup script, external skill, or dependency installation is required.

## Install as a skill

Copy the `skills/documentation-and-adrs/` directory to one of these locations:

- Kimi user skills: `~/.kimi-code/skills/documentation-and-adrs/`
- Portable user skills: `~/.agents/skills/documentation-and-adrs/`
- Current project: `.kimi-code/skills/documentation-and-adrs/`
- Portable current project: `.agents/skills/documentation-and-adrs/`

Ensure `SKILL.md` is directly inside the installed `documentation-and-adrs/` directory. If the runtime provides `${KIMI_SKILL_DIR}`, use it as the installed skill directory and resolve any bundled files relative to it.

After installation, invoke it explicitly with `/skill:documentation-and-adrs` or ask Kimi to create an ADR, document an API, update a changelog, or audit documentation drift.

## Example requests

- Create an ADR for this architecture decision using repository evidence and our existing ADR format.
- Check whether this API documentation matches the current implementation and list unsupported claims.
- Update the changelog from this diff without rewriting earlier entries.

## Safety and limits

Git history inspection is read-only. The skill does not automatically commit, push, stage, rewrite history, or change branches. Missing or indeterminate history is reported as such. Documentation edits still require the normal permissions of the workspace in which the skill is used.

See [ATTRIBUTION.md](ATTRIBUTION.md) for provenance and [LICENSE](LICENSE) for licensing.
