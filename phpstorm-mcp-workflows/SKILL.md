---
name: phpstorm-mcp-workflows
description: "Use whenever PhpStorm MCP is available for PHP project context, semantic-first navigation, inspections, structural search, refactoring, validation, and on-demand overlays before falling back to low-level or external tooling."
---

# PhpStorm MCP Workflows

Use this skill when PhpStorm MCP should be the source of truth for PHP project context, code structure, inspections, search, refactoring, and validation on PHP work.

## Reality Check

- Prefer the tools actually exposed in the current session over any memorized inventory. Exposure varies by IDE version, enabled plugins, and allow-lists such as `idea_mcp_allowed_tools`.
- If a tool named here is unavailable, choose the next smallest safe tool and state the fallback explicitly.
- Keep the base workflow framework-agnostic. Load overlays only when the task or project proves they are needed.

## Decision Order

1. Richest PhpStorm answer first: framework-aware tools, `get_inspections`, `search_symbol`, `get_symbol_info`, `analyze_calls`, `search_structural`, safe refactorings.
2. After the target is narrowed: PhpStorm readers and searchers (`read_file` with `offset`/`limit`, `search_file`, `search_text`, `search_regex`).
3. External shell or filesystem tooling only when PhpStorm MCP lacks the capability or is materially less effective.

Before reading files or running text search to discover PHP structure, ask whether a semantic or framework-aware tool can narrow the scope first.

## Core Defaults

- Bootstrap project context once per project per session before non-trivial edits; reuse the result instead of repeating it.
- Use `analyze_calls` (`INCOMING_CALLS` / `OUTGOING_CALLS`) for caller and callee questions instead of usage, text, or regex search; get the FQN from `search_symbol` first.
- Use `search_text` for non-code references only: strings, config keys, templates, docs.
- Prefer `search_structural` over regex when the target is a PHP code shape.
- Use `get_inspections` before guessing; use `apply_quick_fix` only with an exact `quickFixes[].name` from it.
- Use `rename_refactoring` for identifiers, never `apply_patch`.
- Use `apply_patch` for bounded textual edits after semantic narrowing.
- Inspect representative hits before bulk edits, even when the pattern looks obvious.
- After semantic refactors, audit strings, templates, route names, service IDs, config keys, and docs with `search_text`.
- Use `search_ide_actions` and `invoke_ide_action` only when no dedicated tool exists and the action is likely to complete without a modal dialog.
- For high-volume batches, use MCP for bootstrap, representative sampling, inspections, and disputed cases rather than every identical occurrence.
- Reformat only after logic is stable.

## Core Workflows

### Bootstrap a PHP project

1. Prefer `scripts/phpstorm-project-bootstrap.php --project-path <path>` (one MCP session for all calls below).
2. Otherwise: `get_php_project_config` -> `get_composer_dependencies` -> `get_project_modules` and `get_repositories` -> `get_run_configurations`.
3. If needed, `list_directory_tree` or `search_file` for entrypoints and config files.
4. If Composer packages or layout identify a framework, load the matching file under `references/frameworks/`.

If you do not know the PHP version, interpreter, or test entrypoint yet, you are not ready to refactor confidently.

### Investigate a symbol, code path, or type

1. `search_symbol` (retry with `include_external=true` for vendor or SDK symbols)
2. `get_symbol_info` at the position for declaration, signature, and inferred type
3. `analyze_calls` for who calls it or what it calls
4. `read_file` around the narrowed declaration and key call sites
5. For data-flow questions no tool answers, `search_ide_actions` for `SliceBackward` / `SliceForward`; `invoke_ide_action` needs a reliable editor caret, otherwise treat these as manual-only

### Fix an inspection-driven issue

1. `get_inspections`
2. `apply_quick_fix` if a precise quick fix exists, otherwise the smallest manual edit
3. Re-run `get_inspections`, then follow the validation ladder

### Safe rename or bounded refactor

1. Inspect the declaration and callers with `search_symbol` and `analyze_calls`
2. `rename_refactoring`, or the IDE action recipes in `references/playbook.md` for change signature, safe delete, extract, or inline
3. Validation ladder for cross-file refactors, including the `search_text` audit

### Syntax-aware cleanup or migration

1. `search_structural` (`get_structural_patterns` for known-working PHP patterns), or `search_regex` if absent
2. Inspect representative hits with `read_file`
3. Smallest safe edit: quick fix, refactoring, then `apply_patch`
4. Validation ladder; escalate to `references/capabilities/custom-inspections.md` only when repetition is high

## Validation Ladder

Use the narrowest validation that can still catch the likely failure mode.

- Static-only edit: `get_inspections`
- Single-file semantic edit: `get_inspections` -> `build_project` on the file
- Several touched files: `lint_files` -> `build_project` on touched files -> `search_text` audit for cross-file refactors
- Behavior change: the above, then `execute_run_configuration`. With no suitable configuration, take a run point from `get_run_configurations(filePath)` and run it with `execute_run_configuration(filePath, line)`, or use the project test command.

`build_project` alone never validates a behavior change.

## Helper Scripts

Scripts under `scripts/` batch stable MCP sequences into one request cycle. They read the endpoint from `config/mcp.php`; never hard-code the PhpStorm stream URL.

- `scripts/configure-mcp.sh <mcp-url>` creates `config/mcp.php` (`--force` overwrites); `config/mcp.php.dist` stays a placeholder template.
- `scripts/mcp-tool.php --list-tools` prints the live toolset; `--tool <name> --args-json '{...}'` makes a one-off call.
- `scripts/phpstorm-project-bootstrap.php --project-path <path>` runs the bootstrap sequence.
- `scripts/phpstorm-batch-inspections.php --project-path <path> --files-json <file>` runs `get_inspections` over a file list when quick-fix metadata is needed; otherwise prefer `lint_files`.
- When a repeated MCP sequence costs multiple agent cycles, add a PHP 7.4-compatible script under `scripts/`; keep it dry-run/reporting by default when it can mutate files.

Any non-zero exit is a hard stop for that workflow branch: report the original stderr, give the smallest corrective action, and resume only after it is fixed. If `config/mcp.php` is missing or has unresolved placeholders, tell the user to run `scripts/configure-mcp.sh <mcp-url>`.

## Escalation Paths

Load additional references only when the task calls for them.

- Framework-specific discovery: `references/frameworks/`
- Database-assisted tasks: `references/capabilities/database.md`
- Runtime-only debugging: `references/capabilities/debugging.md`
- Large migration or repeated structural fixes: `references/capabilities/custom-inspections.md`
- Tool-by-tool choice, IDE action recipes, anti-patterns: `references/playbook.md`
- Version drift and removed-tool replacements: `references/toolset-2026-2.md`

## Guardrails

- Never start PHP code investigation with text search, regex, or file reads if a semantic or framework-aware path can answer it first.
- Never bypass equivalent PhpStorm MCP readers or searchers with external shell tooling without a clear efficiency reason.
- Never assume semantic refactoring covers strings, comments, templates, or config text.
- Never run mutating SQL through MCP unless the user intent and the target connection are both safe.
- Do not assume `invoke_ide_action` can drive modal dialogs end-to-end.
- Do not load framework or capability overlays speculatively.
