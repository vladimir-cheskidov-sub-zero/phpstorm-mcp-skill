# PhpStorm MCP Toolset Notes for 2026.2

Observational reference for capability drift. The normative workflow lives in `../SKILL.md`. Prefer the tools exposed in the current session over this file; `scripts/mcp-tool.php --list-tools` prints the live inventory.

## Review Metadata

- Tested IDE: PhpStorm 2026.2.3, build `PS-262.10968.76`
- MCP Server and Debugger MCP Toolset: bundled plugins, version `262.10968.76`
- Session capture date: 2026-10-24
- Observed tool count: 69

Exposure varies by IDE build, enabled plugins, project setup, and allow-lists such as `idea_mcp_allowed_tools`. Database, Laravel, and Xdebug families are optional capabilities.

## Observed Inventory

- Project context: `get_php_project_config`, `get_composer_dependencies`, `get_project_dependencies`, `get_project_modules`, `get_repositories`, `get_run_configurations`, `git_status`
- Files: `read_file`, `search_file`, `list_directory_tree`, `create_new_file`, `open_file_in_editor`, `get_all_open_file_paths`, `reformat_file`
- Search: `search_symbol`, `get_symbol_info`, `analyze_calls`, `search_text`, `search_regex`, `search_structural`, `get_structural_patterns`
- Inspect and edit: `get_inspections`, `get_file_problems`, `lint_files`, `apply_quick_fix`, `rename_refactoring`, `apply_patch`, `search_ide_actions`, `invoke_ide_action`
- Validate and run: `build_project`, `execute_run_configuration`, `execute_terminal_command`
- Custom inspections: `generate_inspection_kts_api`, `generate_inspection_kts_examples`, `generate_psi_tree`, `run_inspection_kts`
- Database: `list_database_connections`, `create_database_connection`, `edit_database_connection`, `test_database_connection`, `list_database_schemas`, `introspect_schema`, `list_schema_object_kinds`, `list_schema_objects`, `get_database_object_description`, `preview_table_data`, `execute_sql_query`, `fetch_query_result`, `cancel_sql_query`, `list_recent_sql_queries`
- Laravel Idea: `laravel_idea_get_routes`, `laravel_idea_get_eloquent_model`, `laravel_idea_get_view_meta`, `laravel_idea_get_blade_component`, `laravel_idea_generate_helper_code`
- Xdebug: `xdebug_get_debugger_status`, `xdebug_start_debugger_session`, `xdebug_control_session`, `xdebug_set_breakpoint`, `xdebug_list_breakpoints`, `xdebug_remove_breakpoint`, `xdebug_run_to_line`, `xdebug_get_threads`, `xdebug_get_stack`, `xdebug_get_frame_values`, `xdebug_get_value_by_path`, `xdebug_evaluate_expression`, `xdebug_set_variable`
- Meta: `execute_tool` invokes any listed tool by name from a command string; useful when a client hides some tools

## Delta Versus 2026.1.4 (`261.23567.174`, 74 tools)

Added:

- `analyze_calls`: IDE call hierarchy (incoming or outgoing) by FQN; replaces caret-driven IDE actions for caller/callee questions
- `lint_files`: inspections for many files in one call, without quick-fix metadata
- `git_status`, `introspect_schema`, `fetch_query_result`, `create_database_connection`, `edit_database_connection`, `execute_tool`
- `get_run_configurations(filePath)` returns run points; `execute_run_configuration` accepts `filePath` + `line` for a temporary run

Removed (use the replacement):

- `replace_text_in_file` -> `apply_patch`
- `get_file_text_by_path` -> `read_file`
- `find_files_by_glob`, `find_files_by_name_keyword` -> `search_file`
- `search_in_files_by_text`, `search_in_files_by_regex` -> `search_text`, `search_regex` with `paths` globs

Replaced: the whole Xdebug family moved to the Debugger MCP Toolset API (`xdebug_start_server`, `xdebug_request`, `xdebug_single_file`, `xdebug_status`, `xdebug_stack`, `xdebug_context`, `xdebug_eval`, `xdebug_property_*`, `xdebug_step_*`, `xdebug_run`, and related tools no longer exist). See `capabilities/debugging.md`.
