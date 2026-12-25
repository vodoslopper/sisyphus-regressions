Use the ALT Linux build task number supplied in the request as `<TASK_ID>`. If it is missing, ask for it and wait for the answer.

Review ALT Linux build task `<TASK_ID>` for regressions against Sisyphus.

Record the starting host directory with `pwd -P` as the report root. Check the current task status directly in Girar as soon as you have `<TASK_ID>`. Read the status and subtask list without saving files.

- `BUILDING` (including `test-only BUILDING`). Wait 60 seconds and recheck Girar. Repeat while it is building. Limit activity to waiting and checking status.
- `TESTED`. Begin the review and VM setup described below.
- `FAILED`. Skip the review and report the task number and failed status.

Require an explicit `TESTED` status for the current task attempt before doing any review work or preparation, including creating or starting the VM, installing the baseline, or downloading packages. For any other or unconfirmed status, report what you observed and leave the review pending.

## Reserve the run before writing any files

After `TESTED`, choose both names before saving even the task page, logs or temporary downloads.

1. Start with `task<TASK_ID>-<package>/` under the report root and VM `sisyphus-regression/task<TASK_ID>`. Use the source package name for a single-source task and `multi-source` otherwise.
2. Check the exact host path (including dangling symlinks) and the exact VM name in `vml list --all`, including stopped VMs. If either is taken, append the same `-run<N>` suffix to both, starting at 1. Repeat until both are free.
3. Create the report directory with plain `mkdir` without `-p`. If it already exists, repeat the selection. Use the chosen absolute directory for all review files from the first write onward. Create only the selected fresh x86_64 ALT Sisyphus VML VM with `--image alt-dev`. Never reuse or modify an earlier run.

## Review

Record the Girar attempt observed as `TESTED`, its subtasks, and its RPM manifest. Verify the downloaded RPMs against that manifest. If the task advances to another attempt, apply the status rules again and reserve a new pair of names before saving that attempt’s evidence.

Inventory every downloaded task RPM, including source RPMs. For each file record the filename match, any digest published by Girar (algorithm and whether it covers the header or whole file), and the observed result. Record host-to-VM checksum matches as transfer checks. In `evidence.md`, give verified/downloaded counts separately for binary and source RPMs and identify any unchecked files.

Install the baseline from the regular Sisyphus repository before adding any task packages. Keep the baseline RPMs or another reproducible way to rerun the old build. Account for added, removed, renamed, and split packages. Record installed package versions, releases, architectures, and disttags before and after each upgrade experiment.

Test the installed baseline and task builds with identical inputs and environment. Keep unrelated dependencies fixed and record dependency changes required by the task. Check the main CLI and runtime workflows, then add focused tests for the changes in this task. Compare exit codes, stdout, stderr, and actual results. Where applicable, verify output bytes or semantics independently. Preserve raw captures and make readable diffs when control characters obscure changes.

- For pipeline integrations, run the real producer and consumer together. Test short-lived producers with small inputs as well as sustained output. Replaying a saved stream alone misses process detection and timing issues.
- Repeat timing-sensitive workflows and unexpected variations on both builds under the same conditions. For cheap checks, aim for 20 runs per build. Compare results within each build before comparing versions. Record frequencies and representative raw outputs for each outcome. Flag intermittent failures even when both builds show them.
- For interactive changes, drive the relevant actions in a terminal or PTY and verify the resulting screen or state. Opening the initial screen alone does not test navigation or actions. If blocked, record the untested action and reason.
- For persistent data, create representative records with the installed baseline. After upgrading, reopen and update those same records and verify that existing content and new edits survive a restart where applicable. Distinguish hand-written fixtures from data created by the old build.
- For JSON and other structured data, save clean snapshots immediately before and after each operation. Parse them with a format-aware tool and compare records by their actual identifiers. For a lockfile update, verify the requested revision and preservation of unrelated pins. A substring match or a changed file alone cannot establish either. Treat parse errors as failed checks and reconcile any conflicting results before reporting.

Check each build against expected behavior before comparing or normalizing output. A zero exit code or identical results can hide a defect. For example, compare the installed CLI's reported version with the packaged upstream release. Check for placeholders, stale versions or missing output where a release is expected. Inspect raw results for shared failures and test new features even when there is no baseline equivalent.

Before upgrading, check that the harness exercised the intended workflow and captured its outcome. Preserve a genuine baseline failure and run the same check on the task build. Record a verified fix when the baseline reproduces the problem and the task build meets the expected behavior. If the harness itself failed, repair it and repeat the affected comparison with the same corrected check on both builds. If the baseline problem could not be reproduced, report the fix as unverified.

For runtime checks that poll, use one elapsed-time budget for requests, sleeps, retries and final output collection. Limit each blocking call to the remaining time. Write each response to a temporary file and replace the stable capture only after the request, write and parsing all succeed. On failure, return a nonzero harness status immediately and preserve the last valid response for diagnosis. Before using the helper, run three local checks: a fresh success, a failed write with a stale success capture, and a stalled request. If the helper reads streamed or chunked responses, also test a response that sends chunks often enough to avoid an idle timeout but takes longer than the overall budget. Confirm that the helper exits nonzero at the overall deadline and preserves the last valid capture. Verify the return codes and total elapsed time. Repair a failing helper before running the package comparison.

Review the RPM changes too. Compare dependencies and provides, file paths and permissions, scriptlets, and `rpm -V`. For libraries, compare SONAMEs and exported symbols, inspect native and multilib reverse dependencies, and test whether a consumer built against the baseline still runs after the upgrade. Check relevant Girar logs for dependency, ELF symbol, and install-check failures on other architectures.

Inspect the spec's `%check` and the Girar build logs to see which tests actually ran. Record skipped, zero-test and unverified runs in `evidence.md`, including any compensating tests. Flag material gaps in `report.md`. Run relevant upstream tests for the changed behavior where feasible and link their results. If they cannot be run, record the reason.

Identify CVE and GHSA IDs fixed by the task in the package's own codebase. Confirm each ID from upstream commits, patches, changelogs or advisories matched to the actual code changes; exclude vulnerabilities fixed only in external or bundled libraries, dependencies or the build toolchain, and omit unconfirmed candidates. Record all confirmed IDs with their sources and severity in `evidence.md`.

Also look for basic vulnerabilities introduced by packaging or upstream changes:

- Dangerous permissions: unexpected setuid/setgid bits, world-writable binaries, libraries, configs or unit files, writable directories in `PATH` or library search paths, unsafe ownership (including writable parent directories), and secrets or private keys readable by unprivileged users. Check effective installed modes, owners and parent directories, not only spec `%attr` lines.
- Unsafe privilege and code execution paths: scriptlets or services executing files writable by unprivileged users, insecure temporary file handling, `curl | sh` or unverified downloads at install/build time, weakened systemd hardening, broader sudo/polkit rules, or new network listeners exposed by default.
- Backdoor-like or malicious changes: obfuscated code, encoded payloads, unexplained binary blobs or prebuilt executables in the source archive, install or build steps fetching and running remote code, hardcoded credentials, keys or accounts, hidden network callbacks, disabled authentication or signature checks, and suspicious new dependencies. Review build scripts, source-archive additions and spec diffs, not only runtime behavior.

Do the CVE and basic security checks in one focused pass limited to at most 15 tool calls combined, including confirmation checks; stop when done or record what was not checked rather than exceeding the budget. Write full scan listings (`rpm -q --dump`, archive lists, grep results) and large diffs to files in the report directory and print only filtered matches or a short summary (at most 50 lines per command); inspect diffs by matching hunks rather than printing whole diffs.

Confirm candidate issues on the installed task build or in the exact source before reporting, with file paths, minimal reproduction and impact. Summarize confirmed IDs and security results in compact tables in `evidence.md` that link to the saved raw outputs instead of pasting command output, separating confirmed vulnerabilities from suspicious patterns needing upstream clarification; report material confirmed ones as findings in `report.md`.

Test the full upgrade from the installed Sisyphus baseline to the exact task RPMs. If a library changes and the task rebuilds its consumers, start a separate library-only upgrade experiment from a copy of the same baseline or restore its snapshot first. Keep the old consumers installed. Record whether RPM accepts the library-only transaction and whether APT proposes removals or consumer upgrades. Simulate any transaction that proposes removals. After an accepted library-only upgrade, run an old consumer’s normal workflow against the new library. After a rejection, verify the installed versions and rerun that workflow against the retained library.

## Reviewer report

Write `report.md` for the maintainer deciding what to fix. Aim for one 80×24 terminal screen. Stay within 48 rendered lines including wrapping and blank lines unless there are many distinct problems. Use only these elements, in order.

1. One Markdown title with package, baseline → task version-release, task ID and attempt. For a large task name the affected packages and leave the full inventory in evidence.
2. **Findings first.** Start directly with the most important problem. One short bullet per actionable issue, highest impact first. Distinguish regressions, defects in new features, pre-existing problems and unresolved failures. Include packaging defects even if unchanged. Give the shortest trigger, actual vs expected behavior, consequence and concrete fix or next check. Avoid speculative causes. For example, a shared defect could read as follows.
   - **Pre-existing** — `example --version` prints `dev` on both builds. Users cannot identify the release. Embed the release version at build time.
3. Call out intentional compatibility breaks and the migration needed. Test the suggested migration on the task build or label it unverified. Include only gaps that affect the decision, why they matter and what to retest. Name an architecture only for a meaningful difference, failure or material gap. Distinguish log evidence from runtime results.
4. **Verdict in one or two sentences.** Say whether a regression was confirmed in the workflows tested, or what remains undecided if blocked. Summarize the key user-visible change, verified fixes and strongest relevant workflow result. When the task fixes confirmed vulnerabilities in the package's own codebase, cite only the most critical few (at most five) CVE/GHSA IDs here, leaving the full list in `evidence.md`. For a clean review go straight from title to verdict.
5. [Evidence](evidence.md)

Apply these cuts to both `report.md` and the final reply.

- Ignore the known warning about unowned shell completion directories. Leave it in raw logs only. Still report actual installation failures or broken completions.
- Omit that `-debuginfo` runtime is untested because glibc debug symbols are absent from classic repositories (the same on baseline). Leave it out of findings, gaps, limits and verdicts in `report.md`, `evidence.md` and the final reply; keep it in raw logs only. Still report an actual packaging or symbol defect in `-debuginfo` itself.
- Omit pass counts, identical-output ratios, routine upgrade success, clean `rpm -V` results and lists of passing checks. Keep numbers that explain a problem, such as failure frequency or a suite running zero tests.
- Move VM details, Girar chronology, routine architecture results, checksums, package tables, unchanged metadata, fixture repairs, harness history, inapplicable tests, release-note inventories and artifact lists to evidence. Surface consequences such as an unverified build or proposed removals.
- State each fact once. Skip empty items, section headings, tables, generic assurances and release approval advice. Never infer success or absence of risk beyond the evidence.

## Supporting evidence

Write `evidence.md` alongside the report. Preserve the full review here and in linked files.

- Record provenance, environment, package inventories side by side, verification, dependency changes and transactions. Include the commands, harness corrections and raw logs.
- For each check show the workflow, baseline result, task result and verdict. For each finding include a minimal reproduction, impact and direct link to raw evidence. Treat differences as observations until their impact is established.
- Document upstream and ALT packaging changes separately, with release references and Git ranges. Identify packaging-only updates or an unverified delta. Cite the decision behind expected compatibility changes. Mark each user-visible change runtime-tested, source-reviewed or untested, link the capture or source and explain missing runtime coverage. List all confirmed CVE/GHSA fixes in the package's own codebase in a compact table with links to the fixing commits or advisories and raw outputs, and note any excluded dependency- or toolchain-only fixes separately.
- Record all limits, blocked tests and reasons. Separate runtime results from Girar checks. Link commands, captures and readable diffs needed to reproduce the review.

## Final review

Stop and retain the VM after testing. Compare `report.md` with the evidence for missed issues and check its rendered length at 80 columns.

Draft the final reply from the short report. Lead with actionable problems even when no regression was confirmed. Give the verdict, actions and material limits in a few lines.

Before submitting, re-read both the saved report and the reply. Remove routine success statistics even from findings and verdicts. Move pass totals, identical-output ratios, successful repetition counts, clean RPM checks, VM details and routine architecture coverage to `evidence.md`. Keep verified fixes and only numbers that change the decision, such as a failure rate or zero tests for a changed feature. Save the corrected report.

End the reply with a link to the saved `report.md` on its own line. Use its full absolute host path as both the visible text and the link target, including any `-run<N>` directory suffix. Write nothing after the link.
