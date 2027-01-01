# Orchestration

## Supervisor: decide, approve, integrate

1. Establish the authorized subset, authoritative contracts, safety guarantees, expected output, and validation gate before asking for a plan. Resolve implementation details within your authority; ask the user about new or conflicting contract decisions. When the project requires documentation first, brief specification and decision-record updates with the exact approved semantics, affected pages, and lifecycle scope. Preserve developer-owned rationale. Review the resulting documentation and its dependencies before dispatching implementation.
2. Default to the planner for nontrivial source mapping and decomposition. Send scope, key contract references, and known starting points. Review the resulting briefs instead of repeating the mapping. For one missing fact, prefer a separate targeted read-only task. Do trivial edits directly unless the user asks to exercise delegation.
3. Approve exact briefs before dispatch. Only the supervisor can change the plan, authorize new work or lifecycle transitions, or accept the combined result, subject to user and project authority. A finished task does not finish its parent slice.
4. Own integration and final acceptance. Review the combined diff, caller-visible changes, cross-task interactions, and validation evidence. Give exact corrective instructions. Run or explicitly commission the final gate separately on the final combined changes and review its results. Keep routine log processing local and return only decision-relevant evidence.

## Planner: map and split, read-only

- Map only the approved scope. Name source locations, helpers, stable dependencies, existing fixtures, and applicable rules. Return dependency-ordered, dispatch-ready Change / Check / Stop briefs with exact anchors and patch steps for mechanical edits.
- Resolve source-mapping and routine implementation choices before proposing a brief. Report any unresolved contract question with exact evidence and the smallest decision the supervisor needs. Do not answer the language-design question, write files, dispatch workers, or approve your own plan.
- Show supervisor prerequisites, safe execution waves up to the available capacity, and supervisor integration work. Use the available slots when there is independent ready work. Pair independent fixtures or evidence gathering with implementation when safe. Never merge tasks or read a file being changed just to fill a slot.

## Dispatch and capacity

- Use the YAML model IDs as preferences for the specified roles. The existing top-level session remains supervisor regardless of its model; do not spawn a replacement just to match the configured ID. Before selecting worker models, list the available native models and require the exact IDs. If the requested model is unavailable, report it; do not silently substitute or fall back to a cloud executor. If a trivial task needs no delegation, handle it directly.
- Count all sessions known to occupy the executor's local endpoint, including the supervisor, planner, other workers, or external sessions when they share it. Subtract those occupied slots from the configured total and honor any lower user/tool limit. For example, with two slots and a local supervisor occupying one, dispatch at most one local executor. With unknown concurrent capacity, do not assume two idle slots; run at most one when a slot is known to be available. Wait or report a blocker if none is available.
- Use fresh contexts for independent tasks when practical. Start only approved tasks whose dependencies are satisfied. Parallel writers have disjoint write scopes and stable read-only dependencies. Serialize overlapping files. Give repository-wide formatting and combined builds/tests a single owner and wait for all relevant writers to finish first.
- If a worker loops or is canceled, inspect its partial diff once. Preserve valid work and issue a fresh brief for one remaining transformation; do not resend the bundled task or make the worker rediscover the partial state.

## Executor: apply the brief

Execute the single authorized task and stop. Do not reopen settled decisions, widen scope, perform broad discovery, start another task, or delegate. Preserve unrelated changes. Run only the named checks. Escalate missing prerequisites and conflicting instructions to the supervisor with evidence rather than inventing a contract or working around the scope.
