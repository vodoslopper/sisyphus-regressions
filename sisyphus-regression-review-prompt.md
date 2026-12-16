Ask the user: “What is the ALT Linux build task number?” Wait for the answer and use it as `<TASK_ID>` below.

Review ALT Linux build task `<TASK_ID>` for regressions against Sisyphus.

Check the current task status directly in Girar as soon as you have `<TASK_ID>`.

- `BUILDING` (including `test-only BUILDING`). Wait 60 seconds and recheck Girar. Repeat while it is building. Limit activity to waiting and checking status.
- `TESTED`. Begin the review and VM setup described below.
- `FAILED`. Skip the review and report the task number and failed status.

Require an explicit `TESTED` status for the current task attempt before doing any review work or preparation, including creating or starting the VM, installing the baseline, or downloading packages. For any other or unconfirmed status, report what you observed and leave the review pending.

Identify the latest tested task iteration, its subtasks and RPMs, and the exact versions and disttags currently in Sisyphus. Use a fresh x86_64 ALT Sisyphus VML VM under the `sisyphus-regression` parent, named `sisyphus-regression/task<TASK_ID>`. Install the baseline from the regular Sisyphus repository before adding any task packages. Keep the baseline RPMs or another reproducible way to rerun the old build.

Test the installed baseline and task builds with identical inputs, environment, and dependencies. Check the main CLI and runtime workflows, then add focused tests for the changes in this task. Compare exit codes, stdout, stderr, and actual results. Where applicable, verify output bytes or semantics independently and test data created by the old version with the new version. Preserve raw captures and make readable diffs when control characters obscure changes.

Review the RPM changes too. Compare dependencies and provides, file paths and permissions, scriptlets, and `rpm -V`. For libraries, compare SONAMEs and exported symbols, inspect native and multilib reverse dependencies, and test whether a consumer built against the baseline still runs after the upgrade. Check relevant Girar logs for dependency, ELF symbol, and install-check failures on other architectures.

Test the full upgrade from the Sisyphus packages to the exact task RPMs. If a task changes a library and rebuilds its consumers, also try upgrading only the library with the old consumers installed. Record whether RPM rejects it, whether APT proposes removing packages or upgrading consumers, and whether the old consumer still works after a rejected transaction. Simulate any transaction that proposes removals and verify the full task upgrade separately.

For each finding, give the smallest reproduction and the observed baseline and task results. Distinguish confirmed regressions, expected compatibility changes, failures shared by both builds, and untested cases. If you find no regressions, state the scope of that conclusion.

Save the report, test commands, and logs under `~/reports/task<TASK_ID>-<package>/`. Stop and retain the VM after testing. In the final answer, link the report and summarize the findings, tested package versions, and coverage limits.
