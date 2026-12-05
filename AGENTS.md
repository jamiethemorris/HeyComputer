# HeyComputer

<!-- parallel-work v1 -->
## Parallel work

- Other agent sessions may be working in this repository at the same time. Do not assume uncommitted changes are yours. Leave changes you did not make alone and mention them.
- For anything beyond a trivial single-file fix, work in your own git worktree on a new branch named for the task: `git worktree add ~/Worktrees/<repo>/<task> -b <task>`. Do not switch branches in the main folder.
- Commit only files you edited, staged by name. Never use `git add -A` or `git add .`.
- When the work is finished and verified, tell the user the branch is ready and ask whether to merge it into the main branch. Do not merge, push, or remove the worktree without a yes.
- After an approved merge, remove the worktree and delete the branch.
<!-- /parallel-work -->

<!-- shared-agent-conventions v2 -->
## Scope and maintainability

- Make the smallest maintainable change that satisfies the request. No unrelated refactors, speculative frameworks, unnecessary dependencies or directory reorganizations. Report optional improvements separately.
- Inspect existing code before adding another implementation. Reuse genuinely shared domain rules without coupling workflows that have different ownership or safety requirements.
- Prefer readable statements and small named steps, especially around state parsing, processing and file operations. Avoid hard-to-review multi-action one-liners.
- Review changes for duplicated logic, unused additions, avoidable dependencies and unrelated edits, not just compilation success.
- Remove superseded code only after checking callers, build references, tests and compatibility requirements. Old folders and absent UI callers alone do not prove code is dead.
- Follow the established layout. Explain any necessary new source, test, documentation or evidence tree before creating a competing location.

## Ownership, compatibility and approvals

- Git does not reliably identify the author of uncommitted edits. Treat pre-existing or unexpected changes as someone else's; do not overwrite, revert or commit them. Investigate overlaps and ask if intent remains unclear. Follow the parallel-work rules. Do not use broad stash, reset, clean or checkout/restore operations to make a shared checkout clean or remove unfamiliar changes. Preserve others' work and staging. Do not rewrite published or other contributors' commits without explicit authorization.
- Before committing, check the staged file list and change summary against the task. In an isolated task worktree, inspect unexpected changes and files with pre-existing or overlapping edits; do not reread the entire diff solely to establish ownership. In a shared checkout, inspect the exact changes being committed and exclude unrelated staged work. Reuse an already-reviewed diff if it has not changed.
- Create task worktrees from an explicitly verified intended integration branch. If that branch changes in ways relevant to the task, account for those changes before requesting a merge. After an approved merge, run focused integration checks appropriate to the combined change and report anything not verified; do not automatically rerun full suites for unrelated changes.
- Preserve existing behavior, supported saved formats, public interfaces and product identities unless the request explicitly changes them. Validate persisted field types and ranges before conversion; document migration exceptions and test malformed and supported older values.
- Where settings/UI exist, preserve authoritative values that the user did not explicitly edit. Display rounding, refreshes and unrelated control changes must not silently replace saved settings. Cover restore → unrelated edit → save when changing this wiring.
- Implementation permission is not permission to push, publish, deploy, overwrite working installations, restart live services, operate live apps/devices or spend credits. Obtain explicit authorization unless already included in the request. Never weaken safety checks to make verification pass. Do not weaken tests, delete failing cases or change expected results merely to obtain a pass. Change an expectation only when correcting a demonstrated test defect or implementing an agreed behavior change, and explain why.

## Project structure and authoritative inputs

- Identify the implementation being changed and its corresponding build/test lane. Keep a short project map and actual setup/build/test commands here or in linked project documentation, including prerequisites, protected areas and concrete compatibility requirements.
- Edit authoritative source and generators, not generated outputs or build caches. Identify upstream ownership when adding generated files. Verify required source, resources and test inputs are tracked or available through declared dependencies, not merely present locally.
- Distinguish current guidance from historical evidence, legacy implementations and local-only material. Do not delete or publish ignored files merely because they are ignored. Keep credentials, private data and user assets out of source/test publication.

## Verification and completion

- Portable tests must use self-contained synthetic fixtures and declared dependencies. Label local-only, manual and live-system lanes separately. Use disposable build/fixture locations, not user data; configure fresh builds when relocation invalidates caches.
- Give automated tests finite timeouts through per-test limits or a documented suite default. Preserve existing assertion detection and other verification safeguards.
- Exercise changed behavior with focused regressions and appropriate builds/tests. Use independent review for consequential changes, scoped to the change and affected behavior. Independent review may use the same model. Prefer a different model for high-risk changes or unresolved uncertainty when a suitable approved route is available. Do not expand review scope or repeat reviews solely to obtain model diversity. Separate concrete acceptance-blocking defects from optional improvements; re-review affected corrections rather than restarting an unrestricted audit. Static inspection, historical receipts and written tests are not fresh runtime results; explain unavailable verification plainly.
- Identify the exact checkout/build tested and, where applicable, the installed/host-loaded copy. A successful worktree build does not establish that the live application is running it.
- Keep current instructions and user-facing recovery advice aligned with behavior. Preserve labeled historical evidence rather than rewriting it. Do not promote software verification into hardware, hosted interaction or release acceptance.
- Use the project's Kanban board as the sole task tracker, not a parallel TODO list. Kanban owns tracking, not execution routing: use session-bound delegation for suitable subtasks, and Kanban dispatch for explicitly authorized independent or unattended work. If required reasoning effort cannot be represented by Kanban dispatch, use a supported delegation path or disclose the limitation before proceeding; do not silently approximate it. Finish with changes, exact verification, limitations, unresolved issues and branch/merge status, including any remaining uncommitted work with its path, branch and verification state. Stop when the agreed requirements are met.

## Improving project guidance

- When work reveals an important, non-obvious project constraint or recurring failure mode, check whether AGENTS.md or linked documentation already covers it. If not, suggest a concise addition and explain the concrete problem it would prevent. Ask before introducing a new standing requirement. Do not turn temporary workarounds, isolated bugs, task status or speculative preferences into rules. Keep detailed procedures in project documentation and link to them. The test is whether knowing this beforehand would materially change how the next agent should work.
<!-- /shared-agent-conventions -->
