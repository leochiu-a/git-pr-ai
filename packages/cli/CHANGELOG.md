# git-pr-ai

## 1.19.0

### Minor Changes

- 66d7117: feat(skill): `pr-review` verifies findings, rates PR risk, and builds reviews safely

  The review reads the PR description, `CLAUDE.md` / `AGENTS.md`, existing comments, and surrounding code, then checks each finding against the head commit and drops anything it cannot confirm. It rates the PR's risk and questions the approach, and on re-review looks only for new findings in the changes since last time while checking that earlier ones are fixed. Comment anchors are checked against the diff before submitting, and the review payload is built with `jq` instead of hand-escaped JSON. It accepts a PR/MR URL or number, skips closed or draft PRs and heads it already reviewed, and uses `suggestion` blocks for small fixes. `git pr-review` now includes the review guidelines in its prompt.

## 1.18.0

### Minor Changes

- 65a6b49: feat(skill): `pr-review` approves the PR/MR when the review has no findings

  On GitHub the review is submitted as `APPROVE` when there are no Critical / Important / Minor findings, otherwise `COMMENT`. On GitLab it runs `glab mr approve` when there are no findings. It never approves your own PR/MR.

- 7b6edf5: feat(cli): show what's new before upgrading

  When a newer `git-pr-ai` is available, the upgrade prompt first lists the changes in every release between the installed version and the latest one (from the GitHub Releases), with a link to the full release notes. If GitHub can't be reached, the list is skipped and the prompt shows as before.

## 1.17.2

### Patch Changes

- 97c128d: refactor(skill): rename the `code-review` skill back to `pr-review`

  The skill directory is now `.claude/skills/pr-review/`, and its reference files are bundled to `dist/references/pr-review/`. The `git pr-review` CLI command and all "code review" wording in the docs are unchanged.

## 1.17.1

### Patch Changes

- f6a383e: fix(open-pr): correctly detect fork workflow when both origin and upstream remotes exist

  Previously, `gh repo view` (without an explicit repo argument) would resolve to the upstream org repo and return `isFork: false`, causing the owner filter in PR lookup to reject the existing PR and failing to create new PRs with the correct `owner:branch` head ref.

  `getRepoContext` now uses a three-step resolution:
  1. Parse `current` from `git remote get-url origin` directly
  2. If an `upstream` remote exists and differs from `origin`, treat as fork workflow
  3. Fall back to `gh repo view <current>` (explicit repo) for GitHub-registered forks without a local upstream remote

  Also fixes `git update-pr-desc` to pass `prDetails.url` instead of `prDetails.number` to `gh pr edit`, so the target repo is always resolved unambiguously.

## 1.17.0

### Minor Changes

- 408b9f2: Add `git fix-pr-comments` command to resolve PR/MR review comments — fix a specific comment by URL or all open comments on the current PR/MR. The command shares a single source of truth with the `fix-pr-comments` skill (renamed from `fix-pr-comment`): both load the same workflow and platform references and the same helper scripts.
- 67e8768: Add `--no-verify` option to `git ai-commit` to skip git commit hooks (passes `--no-verify` to `git commit`)

## 1.16.2

### Patch Changes

- 46e276c: Enhance code review guidelines for clarity and actionable feedback

## 1.16.1

### Patch Changes

- b53c755: refactor: extract code review guidelines into shared guidelines.md
- 125becd: chore: migrate build toolchain to vite-plus
- 324b30d: refactor: update-pr-desc now reads skill reference files as prompt (SSOT)

## 1.16.0

### Minor Changes

- 694f0da: Standardize non-interactive CLI behavior across PR and commit workflows.
  - Add `--non-interactive` and `--ci` support to `git open-pr`, `git create-branch`, and `git ai-commit` for automation-friendly usage.
  - Replace `git open-pr --no-web` usage with the unified non-interactive flags.
  - Refine non-interactive execution for `git pr-review` and `git update-pr-desc` to capture AI output and apply it directly.
  - Remove `--yolo` exposure from `open-pr`, `create-branch`, and `ai-commit`, while keeping shared non-interactive resolution behavior for backward compatibility where needed.

## 1.15.2

### Patch Changes

- c0efeb0: Fix `open-pr --no-web` on GitHub by providing an explicit empty PR body in non-interactive mode.

  Optimize `open-pr` flow by checking for an existing PR before fetching branch/JIRA metadata, so existing PRs open immediately without unnecessary JIRA requests.

## 1.15.1

### Patch Changes

- d0ec9d6: Replace Prettier with Oxfmt for repository formatting.
  - Switch `format` and `format:check` scripts to `oxfmt`.
  - Update `lint-staged` formatting commands to use `oxfmt --write`.
  - Remove Prettier config/dependencies and add `.oxfmtrc.json`.

- 500f4a8: Standardize `git create-branch` diff mode flag to `--diff`.
  - Make `--diff` the primary option for diff-based branch naming in `git create-branch`.
  - Keep `--git-diff` as a legacy alias for backward compatibility.
  - Update command examples and usage docs to prefer `--diff`.

- b678440: Fix GitHub fork workflow PR discovery for shared PR commands.
  - Resolve current-branch PR by searching upstream first (then current repo) when working in a fork.
  - Use explicit repository context when resolving PR details from URL/number to avoid wrong-repo lookups.
  - Update `git update-pr-desc` GitHub instructions to use `gh pr edit <number> --repo <owner>/<repo> --body-file description.md`.

## 1.15.0

### Minor Changes

- 2cf4ec4: Update `git ai-commit` to support a JIRA-only commit flow, require explicit commit type selection, and refresh prompts/docs around JIRA context and staging behavior.

## 1.14.0

### Minor Changes

- 975614e: Update ai-commit JIRA mode to enforce `{type}: [TICKET] <jira-title>` formatting and handle more AI output formats.

## 1.13.4

### Patch Changes

- 756642a: Support `git create-branch --jira` accepting full JIRA URLs via shared normalization helper.

## 1.13.3

### Patch Changes

- 9accd7b: Verify GitLab CLI authentication with `glab api user` to ensure the token can access the API.

## 1.13.2

### Patch Changes

- 6e90e2c: Surface GitLab merge request metadata (repo path and diff SHAs) from `getPRDetails` and wire prompts to use it instead of extra CLI JSON calls.

## 1.13.1

### Patch Changes

- 71b7b66: Allow GitLab provider APIs such as PR review to accept a merge request number or URL, matching the GitHub implementation.
- 25f8e5f: Add TypeScript type checking to CI/CD pipeline to catch type errors early and improve code quality

## 1.13.0

### Minor Changes

- 14b23c2: Add configurable Git provider support so `git pr-ai config` can pin GitHub or GitLab and provider detection honors the new setting.

## 1.12.1

### Patch Changes

- 99e2849: fix: validate MR exists before fetching details in GitLab provider

## 1.12.0

### Minor Changes

- cbb6098: Add Codex CLI as a supported AI agent alongside refreshed documentation that centralizes provider info and updates official Gemini/Cursor/Codex links.
- 2273c1e: Add per-command model configuration support. Users can now specify different AI models for each command in the configuration file, allowing fine-grained control over performance vs. cost trade-offs.

  Example configuration:

  ```json
  {
    "agent": "claude",
    "model": {
      "createBranch": { "claude": "haiku" },
      "prReview": { "claude": "sonnet" }
    }
  }
  ```

  This feature enables:
  - Command-specific model selection (e.g., use fast models for branch naming, powerful models for PR reviews)
  - Multi-agent model preparation (configure models for different agents without switching)
  - Backward compatibility (existing configs continue to work without changes)

- 7dbdf8b: Improve the `git pr-ai config` flow with agent-specific model selection:
  - choose the command via select prompt, pick which agent's model to configure, and enter the exact model name
  - warn users that incorrect model names block command execution
  - reuse a shared constant for command/model choices so future commands stay in sync

## 1.11.0

### Minor Changes

- 9f2acf4: feat: add branch name selection with multiple AI-generated options
  - Generate 3 branch name options instead of single suggestion
  - Support both JIRA, custom prompt, and git diff based generation
  - Allow users to select from multiple naming alternatives
  - Maintain backward compatibility with legacy single branch name format

- 9cc2834: feat: add ai-commit command

## 1.10.0

### Minor Changes

- e20bf5d: feat: add cursor agent support

## 1.9.14

### Patch Changes

- 9c937b6: fix: resolve Gemini CLI prompt argument error in create-branch command

  Fixed "Not enough arguments following: p" error when using Gemini agent with create-branch command. The issue was caused by using `gemini -p` flag without providing the required argument value. Changed to use stdin input directly, which is natively supported by Gemini CLI and consistent with Claude CLI usage.

## 1.9.13

### Patch Changes

- 2f67077: fix: ai output format

## 1.9.12

### Patch Changes

- 236e67d: fix: post note format in gitlab

## 1.9.11

### Patch Changes

- 259fc83: refactor: use npm check updates for versions

## 1.9.10

### Patch Changes

- 19090f3: feat: structured pr reviews with comments

## 1.9.9

### Patch Changes

- 0c6c23f: refactor: remove unused createLanguageSystemPrompt function

## 1.9.8

### Patch Changes

- 4c642d2: feat: add version upgrade checker

## 1.9.7

### Patch Changes

- 0a047e0: allow jira url as input

## 1.9.6

### Patch Changes

- acea9fb: fix: check existing pr open only
- e787dd7: refactor: restructure open pr module

## 1.9.5

### Patch Changes

- 77977b3: fix: gitlab mr update command syntax

## 1.9.4

### Patch Changes

- 770217f: feat: include reviewed prs in summary

## 1.9.3

### Patch Changes

- 238ed30: refactor: ai executor
- a2078a0: feat: add yolo mode support

## 1.9.2

### Patch Changes

- 84435bb: feat: add language config support
- 926c7c9: refactor: improve template reading

## 1.9.1

### Patch Changes

- 820e6ab: fix(weekly-summary): filter by current user

## 1.9.0

### Minor Changes

- b34c89e: feat: add git weekly-summary cli

## 1.8.5

### Patch Changes

- 851df85: refactor: import update-pr-desc and pr-review prompts

## 1.8.4

### Patch Changes

- 289168a: refactor: improve pr prompts
- fa91b9c: fix: gitlab command quotes

## 1.8.3

### Patch Changes

- 39a5980: feat: add commitlint branch conversion

## 1.8.2

### Patch Changes

- 498d65f: improve PR description prompt

## 1.8.1

### Patch Changes

- ae5c152: fix: jira pattern support alphanumeric keys
- 06ba77d: feat: improve Jira ticket ID resolution efficiency

## 1.8.0

### Minor Changes

- 41e5d35: Add `git take-issue` cli
- 75ac865: Implement plan-issue Command for AI-Powered Jira Implementation Plans

### Patch Changes

- 6b04067: Fix create-branch fail

## 1.7.2

### Patch Changes

- 17c9f56: ora and AI command conflic

## 1.7.1

### Patch Changes

- a46affb: chore: add step to copy README to cli package in release workflow

## 1.7.0

### Minor Changes

- 228821a: feat: add GitLab CLI support and improve multi-platform compatibility
  - Add support for GitLab CLI commands with new JSON flag format
  - Streamline PR retrieval and update CLI command structure
  - Improve PR description update flow and review prompts
  - Enhance documentation for multi-platform support and AI features

## 1.6.0

### Minor Changes

- 8ebf9dc: - Refactor to pnpm workspace monorepo
  - Add Docusaurus documentation site

## 1.5.1

### Patch Changes

- 3fff024: Enhance user feedback with ora spinners and refined console messages
- bc9717e: Add custom prompt branch generation

## 1.5.0

### Minor Changes

- 527e577: Consolidate config commands
- 048a19b: Add create branch command

### Patch Changes

- 98ad6f5: fix: remove duplicate branch renaming messages in create-branch command

  Remove redundant "Renaming branch" message to avoid duplication with "Generated branch name" message, providing cleaner output when using the --move option.

## 1.4.1

### Patch Changes

- 890c21f: Add --jira option to manually specify JIRA ticket ID in open-pr command
  - Users can now specify JIRA ticket ID manually with `git open-pr --jira PROJ-123`
  - Falls back to automatic extraction from branch name if --jira option is not provided
  - Updated help documentation and README with usage examples

## 1.4.0

### Minor Changes

- 0d5a128: - enhance PR description update process for GitHub CLI
  - update PR review instructions for GitHub CLI usage

- 894e1da: - feat: make JIRA ticket detection optional - tool now works without JIRA tickets
  - feat: add smart PR detection - opens existing PR instead of creating duplicates
  - feat: upgrade open-pr command to use commander for better CLI experience
  - improve: enhanced help text and examples for git-open-pr command

## 1.3.1

### Patch Changes

- f68b7a0: feat: implement git-pr-ai command for AI agent selection and configuration
  - Add new git-pr-ai command with AI agent selection functionality
  - Enhance configuration management with improved path handling
  - Update postinstall script to use zx for better command execution
  - Add commander for improved CLI command handling

- d14fe43: configure oxlint and prettier

## 1.3.0

### Minor Changes

- d4a1b54: Add support for gemini

## 1.2.1

### Patch Changes

- 67d786e: feat(cli): Automatically detect the default branch for PRs

## 1.2.0

### Minor Changes

- 6cabfa8: Introduced a new command git pr-review that utilizes AI to perform comprehensive code reviews on GitHub Pull Requests

## 1.1.0

### Minor Changes

- a64cbfa: Enhances the git update-pr-desc command to accept additional user context as command-line arguments

## 1.0.1

### Patch Changes

- 855ae25: fix workflow

## 1.0.0

### Major Changes

- 855ae25: Initial release
