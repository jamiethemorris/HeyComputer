# HeyComputer

<!-- parallel-work v1 -->
## Parallel work

- Other agent sessions may be working in this repository at the same time. Do not assume uncommitted changes are yours. Leave changes you did not make alone and mention them.
- For anything beyond a trivial single-file fix, work in your own git worktree on a new branch named for the task: `git worktree add ~/Worktrees/<repo>/<task> -b <task>`. Do not switch branches in the main folder.
- Commit only files you edited, staged by name. Never use `git add -A` or `git add .`.
- When the work is finished and verified, tell the user the branch is ready and ask whether to merge it into the main branch. Do not merge, push, or remove the worktree without a yes.
- After an approved merge, remove the worktree and delete the branch.
<!-- /parallel-work -->
