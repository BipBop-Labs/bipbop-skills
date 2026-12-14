## Folder and format

Use these defaults when the repository has no ADRs yet:

- `docs/adr/NNNN-slug.md`, four-digit sequential numbers that start at `0001`.
- `docs/adr/README.md` is the index. Regenerate it between
  `<!-- ADR-INDEX:START -->` and `<!-- ADR-INDEX:END -->`.
- `docs/adr/known-debt.md` is the known-debt log.
- Template: [templates/adr-template.md](../templates/adr-template.md). Short,
  YAML frontmatter, one paragraph per section. Fields: `id`, `title`, `status`,
  `date`, `deciders`, `tags`, `paths`.
- `paths` lists the globs that the decision governs. `/bipbop-skills:adr-review` and the validator use
  them. Keep the list tight.
- Policy and procedure templates: [templates/policy-template.md](../templates/policy-template.md)
  and [templates/procedure-template.md](../templates/procedure-template.md). Each
  folder has a `README.md` index between `<!-- POLICY-INDEX:START -->` or
  `<!-- PROCEDURE-INDEX:START -->` and the matching `END` marker.
- Pointer for agents: [templates/agents-snippet.md](../templates/agents-snippet.md).
  `/bipbop-skills:adr-init` adds it to `CLAUDE.md` or `AGENTS.md`.

**Adopt, do not convert.** The repository can already have ADRs. Look in
`docs/adr`, `doc/adr`, `docs/decisions`, `docs/architecture/decisions`, `adr/`,
and any folder that the README links. If you find ADRs, keep their folder, numbering, and format.
Find the status convention (frontmatter `status:` or an inline
`**Status:**` line) and follow it. Add `paths` to the frontmatter only when the existing format
uses frontmatter. Otherwise, record `paths` as a bullet list under the status.
Adoption does not permit bulk rewrites or deletion of existing documents.
Report legacy lifecycle conflicts, and propose a scoped consolidation before you change them.
The same applies to policies and procedures. If the repository keeps them in its own folders, or
keeps its own `## History` convention, follow the repository.
