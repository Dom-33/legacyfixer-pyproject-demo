# LegacyFixer pyproject demo

This repository is used to test the unsupported-manifest path for LegacyFixer.

It intentionally has a `pyproject.toml` file and no `requirements.txt`.

Expected behavior:

- LegacyFixer receives the repository webhook
- no pull request is created
- the scan completes without crashing
- the result explains that no supported requirements.txt manifest was found

LegacyFixer unsupported-manifest trigger.
