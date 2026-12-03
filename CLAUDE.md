# CLAUDE.md

Instructions for AI coding agents working in this repository.

## Git workflow (applies to every change)

1. **One PR per change.** Every change goes through its own pull request and is merged only after CI passes. If CI fails, keep fixing it on the same branch until it is green.
2. **Merge order.** When several PRs are open, merge them in a deliberate order (dependencies first), rebasing each onto the updated default branch before merging.
3. **Conventional Commits.** Commit messages and PR titles use `feat:`, `fix:`, `docs:`, `test:`, `ci:`, `build:`, `refactor:`, `chore:` … (release notes and version bumps are built from them).
4. **No direct commits to the default branch.** It only changes by merging or rebasing PRs.
5. **Claude merges, rebases and fixes its own PRs.** No need to ask. After pushing, open the PR via REST (`gh api repos/dwightmulcahy/TapListBuilder/pulls -f title=… -f head=… -f base=main -f body=…`; GraphQL/`gh pr create` is blocked in Claude sessions). If CI fails, fix it on the same branch; if the PR falls behind or conflicts with `main`, rebase it and force-push the branch (`--force-with-lease`). Once every check run passes (`gh api repos/dwightmulcahy/TapListBuilder/commits/<sha>/check-runs`), merge it as a **squash** whose commit message is a Conventional Commit (normally the PR title plus its number, e.g. `feat: add X (#12)`): `gh api -X PUT repos/dwightmulcahy/TapListBuilder/pulls/<n>/merge -f merge_method=squash -f commit_title="feat: add X (#12)"`. Never a merge commit or a plain rebase-merge. A check stuck as in progress after its workflow run finished can be cleared by re-running that run. Never merge with failing or pending checks.
