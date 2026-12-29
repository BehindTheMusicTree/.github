# Contributing to BehindTheMusicTree

## Open an issue

Search for an existing issue and choose the repository responsible for the outcome. Write the title, body and comments in English. Give the issue a precise title, the context someone needs to act, and an observable closure criterion. A work issue's closure criterion is verifiable when its PR merges, through tests, CI or reviewed data. An observation that needs a pipeline run belongs to that environment's open post-pipeline-run checks issue in `infrastructure`. An observation that needs a release, deployment, publication or another later event belongs to a follow-up, or to the tracking parent when it verifies the combined outcome. An issue whose deliverable is itself a release, deployment or production data operation closes on its verified result. Use the bug, feature, tracking, follow-up, coordinated release or post-pipeline-run checks form when it fits (the coordinated release form tracks a release spanning several repositories until production is verified; the post-pipeline-run checks form groups one environment's checks that wait for a pipeline run). Choose a blank issue for ordinary tasks.

One work issue owns an outcome that can be verified and closed in a single decision. File count, repository count, PR count and elapsed days help estimate complexity. Decide whether to split based on which outcomes can be accepted, deferred, assigned or delivered independently.

- Handle a small correction in the current PR when it fits its objective and can be finished there. Open an issue when the work needs separate tracking.
- Keep implementation, tests and documentation together when they are all needed to verify one outcome. Use a short checklist if it helps execution.
- Open one issue per independent outcome. If someone owns the combined outcome, open a tracking parent with its overall success criterion and attach the native sub-issues. Cross-reference issues that only share a theme. A sub-issue should make sense on its own and record any dependency that actually blocks its start.
- If work must wait for a later event, open a follow-up with the original issue or PR, the action, its owner, the event that triggers it, and the result to record.
- If a check must wait for a pipeline run, add it to that environment's open post-pipeline-run checks issue in `infrastructure` instead of a follow-up, and close the work issue at merge. Runs take hours, so one run verifies the checks of every repository at once. Keep one open per environment, titled exactly `Post-pipeline-run checks: staging` and `Post-pipeline-run checks: production`. Find them with `gh issue list -R BehindTheMusicTree/infrastructure --state open --label post-pipeline-run-checks` and pick by title; if two open issues share a title, use the newest. If an environment has none, open it with the post-pipeline-run checks form under that title. A PR with checks in both environments adds to both issues and references both. To carry over unverified items, open the next issue under the same title, move them, then close the previous one with a comment linking the next.
- If the problem is known and the solution needs investigation, state the investigation's deliverable. For example, reproduce the problem and identify its cause. Open implementation issues once the work is identified.

For example, fixing an import that creates duplicates and adding its regression test are one issue. Repairing historical duplicates is a second issue when that work can be scheduled and verified separately. Checking the first production import after deployment goes to the production post-pipeline-run checks issue, because it waits for a pipeline run. A tracking parent is appropriate if someone is responsible for verifying that both current imports and historical data are free of duplicates.

## Type and triage

Set the actual issue type when creating an issue, including from the CLI. A deferred fix can use Bug with `follow-up`. Give every issue a type by the end of triage. Find open untyped issues with advanced search: `gh api -X GET search/issues -f 'q=org:BehindTheMusicTree is:issue is:open no:type' -F advanced_search=true`.

GitHub only enforces required form fields on public repositories; on private repositories, check the issue contains the information needed during triage.

| Label | When to use it |
| --- | --- |
| `needs-triage` | Awaiting the initial maintainer decision. Remove it after the decision. Replace it with `needs-info` if an answer is required. |
| `needs-info` | Waiting for an answer to a specific question. Post the question and remove the label once a sufficient answer arrives. |
| `tracking` | Coordinates sub-issues, or groups the steps and checks of several repositories toward a shared outcome. Keep it on the parent after verifying the outcome and closing the parent. |
| `coordinated-release` | Set with `tracking` by the coordinated release form: a release spanning several repositories, tracked until production is verified. Keep it after closure. |
| `post-pipeline-run-checks` | Set by the post-pipeline-run checks form on each environment's open checklist (staging or production) of checks that wait for a pipeline run. Unlike `tracking`, it coordinates no sub-issues. Keep it after closure so carried-over issues stay findable. |
| `follow-up` | Tracks a concrete action arising from earlier work. Record the result before closing and keep the label after closure. |

A triaged issue can have zero labels.

## Link pull requests

Use `Closes #123` when a PR targeting the default branch fully resolves the issue; for another repository use `Closes owner/repo#123`. Reference a tracking parent or a check that must happen after merge without a closing keyword while its outcome is still pending, and link that check's follow-up or post-pipeline-run checks issues under **Post-deploy verification** in the PR. A closing keyword only acts on a PR targeting the default branch: close an issue resolved by a PR to another branch, such as a hotfix to `main` under Gitflow, by hand after merge. Close a follow-up only after recording the observed result and evidence.
