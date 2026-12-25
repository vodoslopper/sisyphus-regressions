# Sisyphus regression review prompt

Review prompt and local reports for ALT Linux Sisyphus build tasks.

- `prompt.md` — agent-agnostic instructions for reviewing a Girar task against the Sisyphus baseline. Any coding agent with shell access can follow it. The reviewer waits for `TESTED` status, creates a fresh VML VM from `alt-dev`, tests baseline and task RPMs side by side, checks packaging, CVE/GHSA fixes and basic security issues, and writes `report.md` and `evidence.md`.
- `task<TASK_ID>-<package>[-runN]/` — generated per-run reports, logs, captures and RPM inventories. These directories are git-ignored; git tracks only the prompt and repository metadata.

## Usage

Give `prompt.md` to a coding agent and supply an ALT Linux build task number (either inline in the first message or in reply when it asks).

Example with Goose:

```
goose run -s -i prompt.md
```

It will ask for the task number when prompted.
