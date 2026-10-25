# Runtime Debugging Capability Overlay

Load this file only for runtime-only bugs that inspections, semantic search, and tests cannot explain.

## When to Load This File

Use this overlay only after one of these is true:

- the issue depends on runtime state, request flow, or environment-dependent values
- static inspection and ordinary validation did not explain the defect
- the current MCP session exposes `xdebug_*` tools and the reproduction path is narrow enough to control

If a cheaper static path still exists, stay on the base workflow.

## Preferred Debugging Order

1. Exhaust inspections, semantic navigation, `analyze_calls`, and run configurations first.
2. Pick the narrowest entry point: an existing run configuration from `get_run_configurations`, or a run point (test method, script) from `get_run_configurations(filePath)`.
3. Set the fewest breakpoints with `xdebug_set_breakpoint` (`filePath` + `line`); check the returned `lineText` to confirm placement.
4. Start with `xdebug_start_debugger_session` using either `configurationName` or `filePath` + `line`, never both.
5. `xdebug_control_session(action=WAIT_FOR_PAUSE)` until the session pauses.
6. Read state: `xdebug_get_stack`, then `xdebug_get_frame_values` with a `frameIndex` from that stack, `xdebug_get_value_by_path` for nested values, `xdebug_evaluate_expression` for computed checks.
7. Move only as far as needed: `xdebug_run_to_line`, or `xdebug_control_session` with `STEP_OVER`, `STEP_INTO`, `STEP_OUT`, `RESUME` (follow `RESUME` with `WAIT_FOR_PAUSE`).
8. `xdebug_control_session(action=STOP)` and remove agent breakpoints with `xdebug_remove_breakpoint`.
9. Apply the actual fix through normal editing, inspections, and validation workflows.

## PHP-Specific Notes

- Logpoint output and breakpoint-condition errors (`DRAIN_EVENTS`, `tracepointOutputsTail`, `breakpointErrorsTail`) are reported only by JVM debuggers. For PHP use suspending breakpoints and frame inspection; do not rely on logpoints.
- Launch overrides (`programArguments`, `workingDirectory`, `envs`) work only when `get_run_configurations` reports `supportsDynamicLaunchOverrides=true`.
- Web-request debugging needs an existing PHP Web Page or PHP Remote Debug run configuration; otherwise ask the user to trigger the request while the session listens.
- Frame indices and session IDs go stale after any step, resume, or stop; refresh them with `xdebug_get_stack` or `xdebug_get_debugger_status`.

## Guardrails

- Do not use debugger state changes (`xdebug_set_variable`) as the fix.
- Do not start with Xdebug when `get_inspections`, `search_symbol`, `analyze_calls`, or tests can answer the question more cheaply.
- Do not debug a broad request path when a test or single script reproduces the issue.
- Return to the normal validation ladder after the runtime cause is understood.
