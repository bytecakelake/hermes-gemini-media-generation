# Agent guidance

## Project

Hermes plugin providing Gemini image and video backends. Start with [README.md](README.md).

## Build and test

Install the `dev` extra in a virtual environment. Tests need a Hermes source tree (`HERMES_AGENT_DIR`).

```bash
python -m pip install -e ".[dev]"
python -m pytest
```

## Workflow

- Branch from the default branch (`<type>/<topic>`), keep it short-lived, one concern per pull request.
- Changes land through a pull request. Keep it a draft until review is finished; delete the branch after merge.
- Releases: cut `release/X.Y` from the default branch and tag `vX.Y.Z` there. Fix on the default branch first, then `git cherry-pick -x` into a pull request against the release branch.

## Rules

- `python -m pytest -m live` calls the real, billed Gemini API; run it only when asked.
