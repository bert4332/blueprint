# Repository Agent Instructions

## Aliases

### `deploy`

When the user asks to run `deploy`, perform this workflow for `https://github.com/bert4332/blueprint.git`:

1. Check the working tree with `git status --short --branch`.
2. Stage all intended changes with `git add -A`.
3. Commit with a concise, descriptive message.
4. Push the branch to `origin`.
5. Create a pull request against `main` with GitHub CLI:
   `gh pr create --base main --head <branch> --fill`
6. Merge the pull request with GitHub CLI:
   `gh pr merge --merge --delete-branch`

Before running the alias, confirm there are actual changes to commit. If the current branch is `main`, create and switch to a short feature branch before committing so the pull request can be opened cleanly.
