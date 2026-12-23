---
name: ha-change-control
description: Read before you create a branch, commit, push or open a pull request in this repository, and when the user asks which git identity a commit will get.
---

# Change control

## Identity first

This is a private hobby project in a public repository. It is also checked out on machines that are set up for work. Before the first commit or push in a session, check both:

```bash
git config user.email
gh auth status
```

Stop and tell the user when either shows a work identity. Do not commit with it and do not change the git configuration yourself. Only commit or push when the user asks for it.

## Branches and pull requests

- `main` is the configuration that should run in the house. Work on a branch and merge through a pull request.
- Keep a pull request to one subject. A long-lived branch means Renovate and the weekly beta check test a configuration that is no longer in use.
- CI must be green: `Code style` and `Home Assistant config check`. Follow `ha-validate` before pushing.
- The pull request description says what changes in the house, and what was checked on the live instance.

## Commits

- English, imperative subject without a trailing period: `Restore the aquarium package`.
- The body explains what changes for the residents and why, and what was deliberately left out.
- One subject per commit. Formatting-only changes get their own commit.

## Never commit

- `secrets.yaml`, `.storage/`, tokens, addresses, coordinates or hostnames: the repository is public.
- `custom_components/`, `themes/`, `www/` and `node_modules/`.
- `.claude/settings.local.json`.

## Dependencies

Renovate updates GitHub Actions, the dev container and Prettier, and merges minor and patch updates automatically when CI is green. Actions are pinned to a version tag, not to a commit digest: a full version or only the major when that is enough.
