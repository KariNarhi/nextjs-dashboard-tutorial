# Plan Execution Protocol

Applies when told to execute a plan file in `plans/*.md`. Follow these rules exactly. If the plan's own Execution Protocol section differs, these rules win.

## Rules

1. **One step at a time.** Find the first heading that starts with `## [ ] Step`. Ignore steps marked `[x]` and all later steps until the current step passes.
2. **No exploration.** Read only the plan file and the current step's Target File. Every path, import and code block you need is in the step. Do not search the codebase.
3. **Single-file scope.** Edit only the current step's Target File, plus the plan file for state tracking. A step with `Type: Command` and `Target File: none` runs its one command and edits no file.
4. **Exact edits.** Apply FIND / REPLACE blocks verbatim. If a FIND text is not in the Target File, do not guess: go to rule 7, circuit breaker.
5. **Fix steps.** A reviewer may add steps titled `Fix step K: ...` at the end of the plan. Each has a `**Fix Note:**` line that says what is wrong and what is correct. Read it first, then run the step like any other step. Never reopen or edit step K or any other `[x]` step.
6. **Verification.** After the edit or command, run the step's Verification Command exactly. Compare the result with its Expected Result.
7. **State tracking and loop.**
   - **Pass:** Do this before anything else: in the plan file, replace `## [ ] Step N:` with `## [x] Step N:`. Delete any `**BLOCKED:**` note under that step. A step is not done until its heading shows `[x]`. Continue with the next `## [ ] Step`.
   - **Fail:** Fix only the Target File and run the Verification Command again, at most 2 times.
   - **Circuit breaker:** If it still fails, stop immediately and do not start the next step. Under the failed step in the plan file, add `**BLOCKED:** <one-line summary>`, followed by at most 20 lines of command output. Then ask the user for help.
   - **Resume:** When the user says to continue, retry the first `## [ ] Step` from rule 1, including a blocked step.
8. **Completion.** Before replying, check that every finished step heading shows `[x]`, and mark any you missed. When no `## [ ] Step` heading remains, reply "Plan complete", list the completed work in at most 3 bullet points, and stop. Do not delete the plan file: the reviewer does that.
