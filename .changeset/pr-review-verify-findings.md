---
"git-pr-ai": minor
---

feat(skill): `pr-review` verifies findings, rates PR risk, and builds reviews safely

The review reads the PR description, `CLAUDE.md` / `AGENTS.md`, existing comments, and surrounding code, then checks each finding against the head commit and drops anything it cannot confirm. It rates the PR's risk and questions the approach, and on re-review looks only for new findings in the changes since last time while checking that earlier ones are fixed. Comment anchors are checked against the diff before submitting, and the review payload is built with `jq` instead of hand-escaped JSON. It accepts a PR/MR URL or number, skips closed or draft PRs and heads it already reviewed, and uses `suggestion` blocks for small fixes. `git pr-review` now includes the review guidelines in its prompt.
