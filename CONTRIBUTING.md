# How to Contribute

Thanks for wanting to help out with this project. To keep things neat and easy to follow, please use the guidelines below when making changes.

## Branch Naming

Always create a new branch from `main` before you start working. Use these prefixes:

- `feature/` for new things you are adding (e.g. `feature/bus-tracking-page`)
- `fix/` for bug fixes (e.g. `fix/login-issue`)
- `docs/` for updates to README or other docs (e.g. `docs/fix-typos`)
- `test/` for adding or fixing tests

## Commit Messages

We use **Conventional Commits** so the git history is easy to read:

`type: short description of what you changed`

Examples:
- `feat: add student bus tracking`
- `fix: resolve login error on form submit`
- `docs: update contributing steps`

## Submitting a Pull Request (PR)

1. Push your branch and open a PR against `main`.
2. Give it a short, clear title.
3. In the description, explain what you changed and why. If it fixes an open issue, mention the issue number (like `Fixes #4`).
4. Make sure your branch has no merge conflicts with `main`.

## Before Your PR Can Be Accepted

- Your branch name and commit messages follow the rules above.
- Existing features still work and nothing is broken.
- You didn't leave any passwords, API keys, or private info in the code.
- If you changed how something runs or sets up, update the docs too.
- You followed our `CODE_OF_CONDUCT.md`.

## Code Review

Once your PR is up, at least one maintainer will look through it. If something needs fixing, they'll leave comments asking for changes. After everything looks good and checks pass, they'll approve and merge it into `main`.
