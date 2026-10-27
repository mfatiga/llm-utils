# Coding-agent guidelines

Language-independent templates emphasizing explicit assumptions, simple implementations, surgical changes, and verifiable results.

## Templates

| File | Description |
| --- | --- |
| [AGENTS.karpathy.md](AGENTS.karpathy.md) | The four Karpathy-inspired core guideline sections copied from the upstream `CLAUDE.md`, without local project rules. |
| [AGENTS.karpathy-extended.md](AGENTS.karpathy-extended.md) | Core guidelines plus documentation-maintenance and explicit commit-permission rules. |
| [AGENTS.karpathy-practical.md](AGENTS.karpathy-practical.md) | Adaptation for day-to-day coding workflows, with clarification and editing improvements, explicit verification safeguards, scoped documentation updates, and concise reporting. |

All three templates include brief multi-step planning guidance. The extended and practical variants also require explicit permission for each commit request; the core template does not specify commit permissions.

## Choosing a template

Use `AGENTS.karpathy.md` for the core principles alone, or `AGENTS.karpathy-extended.md` to add documentation and commit rules without changing those principles.

Use `AGENTS.karpathy-practical.md` for more explicit guidance on day-to-day coding workflows:

- Ask about ambiguity that materially affects behavior, safety, or compatibility; otherwise follow project conventions.
- Prefer targeted edits and avoid simplifying unrelated existing code.
- Preserve verification exit statuses through logging, cleanup, and pipelines.
- Make verification scripts fail on mismatches rather than merely print them.
- Use focused checks during iteration and a full suite when appropriate.
- Report observed results accurately and concisely.
- Update affected documentation and verify examples directly from its contents.

## Usage

Choose one template and copy it as `AGENTS.md` into a project without an existing instruction file. If instructions already exist, merge the relevant guidelines rather than replacing project-specific rules. For tools using another instruction filename, such as `CLAUDE.md`, use that filename instead.

Keep the attribution below with redistributed copies, or provide equivalent source attribution alongside them.

## Attribution

The core guidelines are copied from the [CLAUDE.md in multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md), with project-rule extensions and a practical coding-workflow adaptation provided here.

The upstream project derives its guidelines from [Andrej Karpathy's observations on LLM coding pitfalls](https://x.com/karpathy/status/2015883857489522876). Credit belongs to the upstream authors and contributors for the guideline text and to Karpathy for its inspiration. These templates are not official Karpathy-authored or endorsed instruction files.

The [upstream README](https://github.com/multica-ai/andrej-karpathy-skills#license) declares MIT licensing. This attribution does not assign a repository-wide license to this collection.

## References

- [Upstream repository](https://github.com/multica-ai/andrej-karpathy-skills)
- [Upstream CLAUDE.md](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md)
- [Karpathy's observations](https://x.com/karpathy/status/2015883857489522876)
