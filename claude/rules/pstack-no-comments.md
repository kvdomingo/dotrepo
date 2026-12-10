# pstack `/no-comments` and `comment-sicko`: extra keep-list (local override)

Kenneth's override, 2026-12-10, after `/no-comments` deleted legitimate comments in
app-service#197 (`apps/cube-engine/model/01_ecom_products_canonical.yml`). This
overrides the upstream `comment-sicko` keep-list and the "when unsure, the comment dies"
rule.

When running `/no-comments`, pass this whole file (absolute path
`~/.claude/rules/pstack-no-comments.md`) in the `comment-sicko` brief. That overrides
the skill's "do not restate its rules". In step 2, treat deleting any of the following
as an exception-protected deletion: reject it and restore the comment.

## Also keep

- **Planned or disabled work written as a block**: commented-out definitions, metrics,
  config or specs that record intended future work or a deliberately disabled feature,
  for example a "FUTURE EXPANSION" block listing measures to add once data lands.
- **Section headers that organize long declarative files** (YAML, SQL, Terraform, cube
  or dbt models, config), for example `# --- Concern Targeting Measures ---`. Keep the
  file's existing grouping style.
- **Domain or business meaning that code cannot express**: units, data semantics, why a
  threshold or formula is what it is, source-data quirks, product rules.
- **TODO/FIXME that names concrete work** or links a ticket (ClickUp `CU-…`, GitHub
  issue).
- **Docstrings and module-level documentation**, not only public API contracts.

## Still delete

- Narration that restates the next line of code.
- Commented-out code with no stated purpose (dead corpses).
- Change logs, author notes, "fixed X" or "added for Y" history.
- Decorative banners with no grouping role, for example in short files.

## Doubt

If a comment might fall under "Also keep", keep it and list it under skips. Do not
delete it. `MUST KILL` flags for workaround code in our own code are unchanged.
