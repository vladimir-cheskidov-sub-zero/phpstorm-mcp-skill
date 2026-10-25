# Playbook

Detail behind `../SKILL.md`: which tool to pick for each step, IDE action recipes for refactorings without a dedicated tool, and anti-patterns. The decision order, core workflows, and validation ladder live in `SKILL.md` and are not repeated here.

## Canonical Tool Choice

### Project context

- `get_php_project_config`: PHP runtime, interpreter, language level, extensions, and debuggers
- `get_composer_dependencies`: available packages and exact versions before generating or editing framework code
- `get_project_modules`: modules in multi-module projects
- `get_project_dependencies`: dependency inventory beyond Composer
- `get_repositories`: VCS roots in monorepos or nested repositories
- `git_status`: changed files per repository; useful to scope validation to touched files
- `get_run_configurations`: existing validation targets; with `filePath` it returns run points (tests, scripts) in that file

### Read and navigate

- `read_file`: default reader after narrowing; pass `offset` and `limit` for large files; also reads vendor and library sources
- `open_file_in_editor`, `get_all_open_file_paths`: only when human-visible editor state or IDE action context matters

### Find files

- `search_file`: glob search with optional `paths` include/exclude filters; covers keyword lookups via `*Keyword*`
- `list_directory_tree`: folder layout, not content search

### Search code and symbols

- `search_symbol`: default for identifiers and declarations; `include_external=true` for SDK and vendor symbols
- `get_symbol_info`: declaration, signature, docs, and inferred type at a position
- `analyze_calls`: call hierarchy by FQN; page large trees with `treePath`, `childOffset`, `depth`, `maxChildren`
- `search_structural`: syntax-aware search for API migrations and repeated code shapes
- `get_structural_patterns`: known-working PHP SSR examples before writing a custom pattern
- `search_text`: strings, config keys, docs, templates; not the first tool for PHP code discovery
- `search_regex`: when plain text really is the target and structural search does not fit
- `search_ide_actions` plus `invoke_ide_action`: IDE-native fallback such as `SliceBackward` / `SliceForward` when no dedicated tool exists

### Inspect and edit

- `get_inspections`: single-file diagnostics with quick-fix metadata
- `lint_files`: multi-file diagnostics in one call, no quick fixes; watch for `timedOut`, `notAnalyzedReason`, and top-level `more: true`
- `get_file_problems`: lighter single-file diagnostics when quick fixes are irrelevant
- `apply_quick_fix`: requires `filePath`, `line`, `column`, and the exact `quickFixName` from `get_inspections`
- `rename_refactoring`: default for identifiers
- `apply_patch`: Codex patch or unified diff for bounded local edits, including add, delete, and move; not a substitute for semantic refactoring
- `create_new_file`: new files when a patch is not convenient
- `reformat_file`: after logic is stable

### Validation and execution

- `build_project`: compile-level validation; prefer `filesToRebuild` over full rebuilds
- `execute_run_configuration`: by `configurationName`, or a temporary run from `filePath` + `line`; `waitForExit=false` for long-running processes, read `fullOutputPath` for complete output
- `execute_terminal_command`: last resort when the project relies on CLI-only workflows

## Refactorings Without a Dedicated Tool

Always find the action ID with `search_ide_actions` first. Use `invoke_ide_action` confidently for non-dialog cleanup actions, cautiously for dialog-heavy refactorings. If an action needs editor selection or modal input, prefer a smaller manual edit followed by inspections.

### Change signature

1. `search_symbol`, then `analyze_calls(INCOMING_CALLS)` to list every call site
2. `search_ide_actions` for `ChangeSignature`; `invoke_ide_action` only when the context is straightforward
3. Otherwise edit the declaration and each call site from the `analyze_calls` list with `apply_patch`
4. Validation ladder, behavior level

### Safe delete

1. `analyze_calls(INCOMING_CALLS)` and `search_text` to confirm the symbol is unused, including framework strings and config
2. `search_ide_actions` for `SafeDelete`; `invoke_ide_action` only when the context is simple
3. Validation ladder, behavior level

### Other high-value PHP actions

`ExtractMethod`, `Inline`, `ExtractInterface`, `ExtractSuperclass`, `PhpExtractClassAction`, `Unwrap`, `OptimizeImports`.

## Project-Wide Campaigns

1. Bootstrap the project context
2. Define the scope narrowly and sample representative hits
3. Prefer reusable patterns or inspection-driven fixes over one-off edits; see `capabilities/custom-inspections.md`
4. Apply the change set
5. `lint_files` on touched files (`git_status` lists them), `build_project` on touched files, then run configurations or tests
6. For large file lists that need quick fixes, use `scripts/phpstorm-batch-inspections.php`

## Anti-patterns

- Starting with `search_regex`, `search_text`, `read_file`, or shell search when a semantic, framework-aware, or structural tool could narrow the target first
- Finding callers with text search or regex instead of `analyze_calls`
- Renaming a symbol with `apply_patch`
- Stopping at `build_project` after a behavior change
- Ignoring strings, templates, config keys, and docs after a semantic refactor
- Treating `apply_quick_fix` as a generic substitute for all intention actions
- Depending on `invoke_ide_action` for dialog-heavy refactorings without a fallback plan
- Repeating the project bootstrap within one session
- Loading framework or capability overlays before they are needed
- Running mutating SQL without a safe connection and explicit user intent
- Starting a debugger before cheaper static or behavioral validation has failed
- Reformatting too early and hiding the meaningful diff
