Use the ALT Linux build task number supplied in the request as `<TASK_ID>`. If it is missing, ask for it and wait for the answer.

Review ALT Linux build task `<TASK_ID>` for regressions against Sisyphus.

Check the current task status directly in Girar as soon as you have `<TASK_ID>`.

- `BUILDING` (including `test-only BUILDING`). Wait 60 seconds and recheck Girar. Repeat while it is building. Limit activity to waiting and checking status.
- `TESTED`. Begin the review and VM setup described below.
- `FAILED`. Skip the review and report the task number and failed status.

Require an explicit `TESTED` status for the current task attempt before doing any review work or preparation, including creating or starting the VM, installing the baseline, or downloading packages. For any other or unconfirmed status, report what you observed and leave the review pending.

Record the Girar attempt observed as `TESTED`, its subtasks, and its RPM manifest. Verify the downloaded RPMs against that manifest. If the task advances to another attempt, apply the status rules again and keep each attempt’s evidence separate.

Inventory every downloaded task RPM, including source RPMs. For each file record the filename match, any digest published by Girar (algorithm and whether it covers the header or whole file), and the observed result. Record host-to-VM checksum matches as transfer checks. In the report and final answer, give verified/downloaded counts separately for binary and source RPMs and identify any unchecked files.

Resolve the host path used to load this prompt with `readlink -e --`, then use `dirname --` on the resolved file path to determine the report root. If the prompt's source path is unavailable, ask for it before choosing the report location.

Use a fresh x86_64 ALT Sisyphus VML VM named `sisyphus-regression/task<TASK_ID>`. Save the report, commands, and logs in `task<TASK_ID>-<package>/` directly under the report root. Use the source package name for a single-source task and `multi-source` for a task with several source packages. If either the VM name or the report path already exists, append the same unused `-run<N>` suffix to both.

Install the baseline from the regular Sisyphus repository before adding any task packages. Keep the baseline RPMs or another reproducible way to rerun the old build. Account for added, removed, renamed, and split packages. Record installed package versions, releases, architectures, and disttags before and after each upgrade experiment.

Test the installed baseline and task builds with identical inputs and environment. Keep unrelated dependencies fixed and record dependency changes required by the task. Check the main CLI and runtime workflows, then add focused tests for the changes in this task. Compare exit codes, stdout, stderr, and actual results. Where applicable, verify output bytes or semantics independently and test data created by the old version with the new version. Preserve raw captures and make readable diffs when control characters obscure changes.

Before upgrading, check that the harness exercised the intended workflow and captured its outcome. Preserve a genuine baseline failure and run the same check on the task build. Record a verified fix when the baseline reproduces the problem and the task build meets the expected behavior. If the harness itself failed, repair it and repeat the affected comparison with the same corrected check on both builds. If the baseline problem could not be reproduced, report the fix as unverified.

For runtime checks that poll, use one elapsed-time budget for requests, sleeps, retries and final output collection. Limit each blocking call to the remaining time. Write each response to a temporary file and replace the stable capture only after the request, write and parsing all succeed. On failure, return a nonzero harness status immediately and preserve the last valid response for diagnosis. Before using the helper, run three local checks: a fresh success, a failed write with a stale success capture, and a stalled request. If the helper reads streamed or chunked responses, also test a response that sends chunks often enough to avoid an idle timeout but takes longer than the overall budget. Confirm that the helper exits nonzero at the overall deadline and preserves the last valid capture. Verify the return codes and total elapsed time. Repair a failing helper before running the package comparison.

Review the RPM changes too. Compare dependencies and provides, file paths and permissions, scriptlets, and `rpm -V`. For libraries, compare SONAMEs and exported symbols, inspect native and multilib reverse dependencies, and test whether a consumer built against the baseline still runs after the upgrade. Check relevant Girar logs for dependency, ELF symbol, and install-check failures on other architectures.

Inspect the spec's `%check` and the Girar build logs to see which tests actually ran. If the suite was skipped, ran zero tests, or its execution could not be verified, say so in Coverage limits and artifacts and mention it in Found problems when it materially limits the verdict. Run relevant upstream tests for the changed behavior where feasible and link their results. If they cannot be run, record the reason.

Test the full upgrade from the installed Sisyphus baseline to the exact task RPMs. If a library changes and the task rebuilds its consumers, start a separate library-only upgrade experiment from a copy of the same baseline or restore its snapshot first. Keep the old consumers installed. Record whether RPM accepts the library-only transaction and whether APT proposes removals or consumer upgrades. Simulate any transaction that proposes removals. After an accepted library-only upgrade, run an old consumer’s normal workflow against the new library. After a rejection, verify the installed versions and rerun that workflow against the retained library.

Write a Markdown title identifying the task and attempt. Make `## Found problems` the next nonblank line. Write one paragraph, then `## Upstream changes` and one paragraph. Limit each to 60 words. Count the words in both paragraphs before submitting and move excess detail to the later sections. Put task metadata under `## Packages and environment` and detailed change lists under `## Test results and reproductions`. Use the five section names below as unnumbered level-two headings in the order shown.

1. **Found problems.** Open with a short paragraph summarizing confirmed regressions and their user impact. Identify shared failures and unresolved observations as such. If no regression was confirmed, name the workflows and architectures covered and any gap that limits that conclusion.
2. **Upstream changes.** Lead with the user-visible changes. Keep baseline and task versions in Packages and environment, and put release-note references and Git comparison ranges in Coverage limits and artifacts. Identify ALT packaging changes separately when they explain an observed difference. For a packaging-only update, say so. If the upstream delta could not be verified, state that explicitly.
3. **Packages and environment.** Record the Girar attempt, subtasks, VM, package inventory, and dependency changes. Show baseline and task packages side by side.
4. **Test results and reproductions.** For each check, show the workflow, baseline result, task result, and verdict. For each user-visible upstream change, record its coverage as runtime-tested, source-reviewed, or untested. Link directly to the test capture or source evidence when available and give the reason for any missing runtime coverage. For each finding, include the smallest reproduction, its impact, and a direct link to the raw evidence. Treat output differences as observations until their impact is established. For an expected compatibility change, cite the upstream or packaging decision and explain its effect on existing users.
5. **Coverage limits and artifacts.** List untested or blocked cases and why. Distinguish runtime tests from checks based on Girar logs. Link the commands, captures, and diffs needed to reproduce the review.

Stop and retain the VM after testing. In the final answer, link the report and summarize the findings, tested package versions, and coverage limits.
