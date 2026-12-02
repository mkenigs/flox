# Agent review

GitHub can count an eligible human approval or an approval from `flox-review[bot]` toward its one-review requirement. The approval workflow decides when to submit or withdraw the bot’s review.

## 1. Claude reviews the PR

**One Claude job produces one structured result.** Step 1a supplies `highest_severity`. Step 1b supplies `risk` and `rationale`. After Claude finishes, a deterministic GitHub Actions step posts those values in a file-level review thread using the workflow token. GitHub returns the new root comment’s numeric ID. The step saves that ID as `risk_comment_id`, adds the PR base SHA as `base`, and uploads all five fields in **one file, `assessment.json`**. [Claude review workflow](../.github/workflows/claude-review.yml) · [Thread posting script](../.github/scripts/post_risk_thread.py)

| Step | What Claude does | What reaches the approval workflow |
|---|---|---|
| **1a. Code findings** | Reviews the diff using the base revision’s `AGENTS.md` and applicable skills. Posts individual findings inline, where people can reply with feedback, and posts a PR summary. | `highest_severity` across all findings: `none`, `minor`, `important`, or `critical`. The individual findings live on the PR. |
| **1b. Merge risk** | Uses the Flox and Warp guidance to assess the consequences of merging. The job has the base checked out and can inspect tracked files at the head with `git show`. | `risk` (`low`, `medium`, or `high`) and `rationale`. A PR with zero findings can still be high risk. |

Warp supplies five risk factors (alignment, impact, verification, rollback cost, and error detection), and Flox adds repository-specific guidance. [Flox risk skill](../.agents/skills/assessing-pr-risk/SKILL.md) · [Warp rubric](../.agents/skills/assessing-pr-risk/references/warp-merge-risk/SKILL.md) · [License](../.agents/skills/assessing-pr-risk/references/warp-merge-risk/LICENSE)

## 2. An owner rates the risk

The **Claude Code Review** workflow posts a fresh assessment thread as `github-actions[bot]` for each successful assessment attempt. The thread shows the risk, rationale, highest finding severity, reviewed SHA, and run link. Any listed owner, including the author, can reply with their own risk rating. To endorse, the first line must be exactly `low`. A justification on a following line is optional.

Each owner’s latest reply on the current thread counts. A later reply starting with `medium`, `high`, or an unrecognized first line withdraws that owner's endorsement. A new review attempt creates a fresh thread and needs a new rating. Replies to individual code findings still use `+1` and `-1` for helpfulness feedback.

The approval workflow reads the same owner file for every path. GitHub’s native `CODEOWNERS` also requests reviews from the schema teams for `cli/schemas/`. [Owner file](../.github/flox-bot-codeowners) · [GitHub CODEOWNERS](../.github/CODEOWNERS)

## 3. The approval script decides and acts

The **Flox agent approval** Actions workflow runs on `main` and authenticates as the **`flox-review` GitHub App**. It reads Claude’s assessment from `assessment.json` and owner ratings from the risk assessment thread identified in that file. [Approval workflow](../.github/workflows/agent-approval.yml) · [Approval script](../.github/scripts/agent_approval.py)

For an open PR targeting `main`, bot approval requires every condition below. The decision check title gives the exact reason for the outcome. When the bot withholds approval, the title gives the first unmet condition in this order. Risk and finding severity share one message that shows both values.

```text
    PR is ready for review
AND the head branch is in the same repository
AND no reviewer has an outstanding changes-requested review
AND no changed path is under .github/, .agents/, or .claude/, or named AGENTS.md
AND the author is listed in .github/flox-bot-codeowners
AND a valid, successful assessment covers the current changes
AND (assessment.risk == "low" AND assessment.highest_severity in {"none", "minor"})
AND at least one listed owner’s latest reply to risk_comment_id starts with an exact line of "low"
AND no reviewer has manually dismissed the bot’s approval on this head
```

The script submits an approving GitHub review when eligible and withdraws its approval when eligibility is lost. The `flox-review[bot] decision` check links to the Actions log on `main`. It shows success for bot approval, neutral when the bot withholds approval, and failure if the script encounters an error evaluating the PR or withdrawing an approval. GitHub counts eligible human reviews independently.

## Risk eval and rollout

`CI / Summary` includes the `Flox risk eval` job, which runs the proposed risk assessment on seven historical PRs when the risk policy, review workflow, or eval files change. Claude can inspect each PR’s base and head commits. The job passes only if all seven risk bands match the withheld human labels. [Eval workflow](../.github/workflows/risk-eval.yml) · [Benchmark cases](../.github/risk-eval/cases.json)

The fork uses its own owner file and GitHub-hosted runners and disables unrelated CI. Rollout includes exercising the updated workflows on the fork, configuring the approval App on `flox/flox`, and verifying that GitHub counts its review and permits the app to withdraw it. Existing PRs need a review run using the updated workflow to produce the comment ID. [CI workflow](../.github/workflows/ci.yml) · [Approval tests](../.github/scripts/test_agent_approval.py) · [Eval tests](../.github/scripts/test_risk_eval.py) · [Setup](../CONTRIBUTING.md#testing-agent-review-on-this-fork)
