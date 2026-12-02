# Changelog

All notable changes to the `preview` action will be documented in this file.

## [Unreleased]

## [1.3.0] - 2026-12-02

### Changed

- **The action waits up to 10 minutes for the preview to deploy.** CI
  starts on the push, minutes before Vercel or Netlify finish, and the
  deployments, checks and statuses resolvers looked once, so a pull
  request's build was usually recorded with no URL. They now keep looking
  until `preview-timeout-seconds`, whose default rises from 60 to 600, and
  log progress about once a minute. **Raise the job's `timeout-minutes` to
  at least 15** (the example now does), or set a lower
  `preview-timeout-seconds`: a job cancelled while waiting records nothing.
  A resolver that can't read the repository (a 401, 404, or a 403 that
  isn't a rate limit) stops at once, and an invalid regex fails the step.
- **A pull request's build gets its URL with `run-exploration: false`.**
  It is tested on a mention whatever `run-exploration` says, so the URL is
  resolved, or taken from `exploration-url`, for it too.

### Fixed

- **Only a finished deployment's URL is used.** A deployment counts when
  its latest status is `success`, or `inactive` after a success (GitHub
  marks a PR's deployment inactive once another PR deploys to the same
  `Preview` environment), and the newest one wins. Its `environment_url`
  is used, never `target_url`, which is a log. Checks and commit statuses
  count only once they succeed.
- **The default deployment environment pattern no longer matches
  `Production`.** It matches `pr` only where it isn't part of a word, so
  `pr-12` and `pr12` still match.
- **A non-numeric `preview-timeout-seconds` or
  `preview-poll-interval-seconds` falls back to the default** with a
  warning, instead of polling GitHub without pause.
- **`preview-url-source: none` on a pull request warns** that the build
  can't be tested without a URL.

## [1.2.0] - 2026-11-27

### Added

- **Test a pull request's first build automatically with `pr-tests`.**
  `first_revision` tests each pull request's first build without an
  `@antidoteapp` mention, unless it is a draft; later pushes wait for a
  mention. `mention`, the default, waits for one every time. The examples now
  run on `ready_for_review` too, so a draft is tested once it is marked ready.

### Changed

- **An `apk-path` build waits for a mention.** The APK is recorded as the pull
  request's build and tested when someone mentions `@antidoteapp`, as a web
  preview is, or automatically with `pr-tests: first_revision`. Before, every
  upload started a test.

## [1.1.0] - 2026-11-21

### Added

- **Test a pull request's Android build with `apk-path`.** Point it at one
  `.apk`, or at a directory holding exactly one. The action runs
  `npx --yes @getantidote/cli@3 upload-build` with the pull request's number,
  head, branch, title and run link; Antidote tests the APK on the product's
  primary device and posts the results on the pull request, as for a web
  preview.
  `run-id` names the agentic pull request test, and the new `build-warnings`
  output lists what to know about the APK. A push with no pull request fails
  the step, and so do the preview URL inputs (`exploration-url`,
  `wait-for-target-seconds`, `request-headers`, `request-secrets`,
  `vercel-automation-bypass-secret`). Without `apk-path` an Android product is
  still refused by the Platform before anything is recorded.
- **Sign in with the managed identity.** With neither `api-key` nor
  `service-identity`, a job granted `permissions: id-token: write` signs in as
  the managed identity of your organisation's linked Antidote GitHub App
  installation: nothing to store and no id to name.

### Changed

- **`github-token` defaults to the job's token.** The preview URL is found on
  a pull request without passing one; before, a run that set neither it nor
  `exploration-url` failed. The action no longer reads a `GITHUB_TOKEN`
  variable from the job's environment.

## [1.0.0] - 2026-11-17

This is `1.0.0`: the action now records the build through the antidote CLI.

- **Runs `antidote record-preview`.** The action reads GitHub's context as
  before (the pull request, its head, the preview URL), then runs
  `npx --yes @getantidote/cli@3 record-preview` and copies its result into the
  outputs, as Antidote's GitLab component does. The server records the build and
  starts the test, so GitHub and GitLab get the same fixes at once.
- **BREAKING CHANGE:** the runner needs Node 22.4 or newer with `npx` (the
  CLI's minimum). Unless the runner's Node is that new, add
  `actions/setup-node@v4` with `node-version: 22` before the action. Windows
  runners are not supported: the step fails before calling the CLI.
- **BREAKING CHANGE:** `repository` + `pr-number` need `github-token`. The
  action reads the pull request's head commit and branch from GitHub, and
  fails the step when it cannot, instead of recording the workflow's own
  commit and branch as the pull request's.
- **BREAKING CHANGE:** a run with no pull request is accepted only on `push`.
  On any other event (`workflow_run`, `deployment_status`, `schedule`, ...)
  GITHUB_SHA names the workflow's commit, so the step fails before any call;
  name the pull request with `repository` and `pr-number`.
- **`exploration-url` is used only when a run starts.** With
  `run-exploration: false` the build is recorded without it.
- **Sign in with a service identity.** New `service-identity` input (with
  optional `oidc-audience`): the job's GitHub OIDC token is exchanged for an
  Antidote session, so no secret is stored. The job needs
  `permissions: id-token: write`. `api-key` still works and is no longer
  required; set one of the two.
- **BREAKING CHANGE:** `run-id` now names the agentic execution the build
  started (an agentic pull request test on a pull request), and `run-status`
  is `triggered` or `skipped`. `exploration-batch-id` is always empty.
- **The preview URL source is recorded as found.** A URL found by the
  deployments, checks, statuses or comments resolver is stored with that
  source, not as `override`.
- **Deprecated, still accepted:** `vercel-automation-bypass-secret` is sent as
  the secret `vercel_automation_bypass` with the header
  `x-vercel-protection-bypass`, with a warning, and ignored when
  `request-headers` or `request-secrets` is set. `auth-url` and
  `github-installation-id` are ignored, with a warning.
- **Android products** are still refused before anything is recorded; the
  Platform refuses them now.

- **`request-headers` and `request-secrets` inputs.** A preview behind
  Vercel Deployment Protection, a Cloudflare Access policy or basic auth can
  now be explored with any header it needs, for example
  `x-vercel-protection-bypass: {{secret.vercel_bypass}}` with
  `vercel_bypass=...` in `request-secrets`. Every secret value is masked in the
  job log. Both are saved on the build the action records and sent only to the
  origin the run explores. A secret line with no value fails the step with a
  note that GitHub may not have passed the secret to this run (a fork's pull
  request, Dependabot).

- **Named for Antidote.** The action is `Antidote Preview`, and its messages
  and docs say Antidote. You still reference it as `duku-ai/actions/preview`.
- **`api-url` defaults to `https://platform.getantidote.com`.**
  `https://platform.duku.ai`, the former default, still works.

## [0.5.0] - 2026-10-07

- **`credential-set` input.** Log the exploration in as one of the product's
  credential sets, by name or ID. An unknown set fails the step rather than
  falling back to the default login. Leaving it empty behaves as before.

## [0.4.1] - 2026-09-24

- **Runs on Node 24.** GitHub removed Node 20 from Actions runners, which were
  force-running this action on Node 24 with a deprecation warning naming it.
  The action now declares `node24`, so the warning is gone. No input or
  behaviour change.

## [0.4.0] - 2026-09-17

_0.3.0 was never published: `preview` jumps 0.2.0 → 0.4.0 so both actions share
one version line._

- **Optional inputs degrade on an older Platform.** An input the Platform does
  not have is dropped with a warning naming the upgrade, instead of failing the
  step — `wait-for-target-seconds` is the first one covered, so on an older
  Platform the run dispatches without waiting rather than not at all. A cold
  preview can still red-flag that run; upgrade the Platform to get the wait.
  Anything the Platform refuses that is not declared optional still fails the
  step loudly.

- **Every request identifies the action and its version.** Requests now carry a
  `user-agent` of `duku-actions/{action}/{version}`. It lets Duku see which
  action versions are still in use — which is what decides when a compatibility
  fallback can be retired — without asking anyone. No new inputs, no behaviour
  change, nothing about your repository is sent.

- **The upsert mode is chosen up front, not learned from a refusal.** Before
  recording the build the action asks the Platform which features your product's
  organisation has. A definite "no axis here" answer goes straight to the
  legacy upsert — one request instead of an attempt plus a retry, and the
  warning names which of the two causes it is. The probe can never fail the
  step: an inconclusive answer just means the axis fields are attempted and the
  fallbacks below still apply. Cost is one extra small request per run.

- **Legacy compatibility mode when the axis is off for your organisation.** The
  app-version fields are also an entitlement, so a Platform new enough to
  understand them can still refuse them for your org. The action now recognises
  that refusal, warns naming `version-axis` and the fix (ask Duku to enable it),
  and records the build the pre-0.4.0 way rather than failing the step — the
  same fallback as the too-old Platform below, with a different cause. A
  `FORBIDDEN` that names no reason still fails the step.

- **Legacy compatibility mode on an older Platform.** The app-version fields
  described below (`commitSha`, `lineage`, environments) only exist on a
  Platform that has the axis deployed, and a pinned action version can outrun
  it. Rather than failing the step, the action now
  notices the refusal, warns, and records the build the pre-0.4.0 way — one
  Target per PR (`github:repo={repo}:pr={n}`), no commit SHA, no release
  history. Everything else in the run is unchanged. One consequence to expect
  on the Platform upgrade: that per-PR Target is a different row from the
  per-commit Targets minted afterwards, so a PR that ran in both modes shows a
  seam rather than one continuous history. The fallback fires only when *every*
  field the Platform refused is one of those app-version fields — anything else
  still fails the step.
- **`run-exploration` is the canonical run switch; `start-run` is a deprecated
  alias.** An explicitly set `run-exploration` wins when both are given (with a
  warning when they disagree); otherwise `start-run` applies as before, so an
  existing workflow is unchanged apart from the deprecation warning. This aligns
  the switch with the `environment` action's `run-exploration` / `run-tests`
  pair — `run-tests` stays `environment`-only, since preview builds are
  ephemeral per-PR endpoints rather than releases tests run against.
- **`release-label` input.** Records a human-readable release name (`1.4.2`)
  alongside the commit SHA and uses it as the build version, mirroring the
  `environment` action.
- **`wait-for-target-seconds` (opt-in).** Lets the platform wait for the
  resolved URL to actually serve before it dispatches a run. The preview-URL
  resolvers only prove a URL was *published* — a preview env that loses the
  race with its own deploy is still cold when the run fires, which failed the
  whole batch and red-flagged the PR check. Omit the input and nothing changes:
  the field is left off the mutation and the server dispatches immediately.
  Applies to both the PR and non-PR dispatch paths. The platform caps the
  window; if it shortens your request, the step logs a warning saying so.

- **App-version axis: per-commit build identity.** The action now stamps every
  build with the commit it came from, so observations can be told apart by
  release.
  - The build key is now **per-commit** (`…:pr={n}:sha={full}`), not per-PR —
    one Target per build instead of one mutable Target per PR. Target names gain
    the short SHA so a PR's many builds don't collapse into identical labels.
  - `commitSha` is sent **only from a verified source** (a `pull_request` head,
    a `push` `GITHUB_SHA`, or an octokit PR-head fetch on the explicit
    `repository`/`pr-number` path). On `workflow_run` / `deployment_status` the
    `GITHUB_SHA` describes the *workflow's* ref, not the build, so it is never
    trusted — the Platform mints an honest metadata-only version instead.
  - `lineage` is the head branch ref (fork refs qualified `{head_repo}:{ref}`);
    `parentCommitSha` orders the release DAG. The PR number is display metadata,
    never identity. It comes from the same verified sources `commitSha` does —
    the octokit PR-head fetch on the override path, and `GITHUB_REF_NAME` only
    on `push` — so a `workflow_run` build is no longer filed under the
    workflow's own ref.
  - Each PR's preview endpoint is its own **environment** (named `pr-{n}`,
    fork-qualified).
  - **Upgrade note:** action versions before this release keep PR-scoped build
    keys, so their Targets freeze `version`/`environment` at first-commit values
    (they were silently overwritten every push before, too). Upgrade to get
    per-build history.

- **GitHub check run for PR-triggered explorations.** The Platform now
  manages `Duku Exploration (<product name>)` on the PR head commit —
  created `in_progress` at kickoff, concluded `success`/`failure` with
  the batch, `timed_out` if the batch wedges. See the README's
  [Required check](./README.md#required-check) section to gate merges on
  it, replacing CI jobs that poll `batch(id) { status }`.
  - Server-side change: it activates when the Platform deploys, for
    **every pinned action version** — no action upgrade needed and no
    new workflow-token scopes.
  - Requires an org admin to approve the App's updated permissions
    (Checks: Read & write).

- **`preview-url-source: auto` no longer falls through to PR comments.** It now
  runs only the resolvers keyed on the head commit — Deployments, then Checks,
  then Statuses. A provider bot's PR comment advertises the *branch alias*,
  which moves to the next push, so `auto` could explore (and record) a URL that
  no longer served the commit it was attributing to. Set
  `preview-url-source: comments` to keep the old behaviour explicitly. If
  `preview-comment-author-logins` is configured and `auto` finds nothing, the
  action logs a warning naming that opt-in.
- **The resolved URL and its source are recorded on the build.** The Platform
  stores them on the deployment (`deployment.url` / `deployment.urlSource`), so
  "what was this build served at?" survives the next push — unlike
  `environment.url`, which is the endpoint's current alias. Also exposed as the
  new `preview-url-source` action output (`override` when `exploration-url` was
  supplied).

## [0.2.0] - 2026-06-22

- **Explicit `repository` / `pr-number` inputs.** Non-`pull_request`
  triggers (push / deployment_status / workflow_run / repository_dispatch)
  can now pass the PR explicitly to run the full PR flow and post both PR
  comments, instead of silently skipping the comment.
- The `github-token` is no longer required on the PR path when an
  `exploration-url` is supplied — the token is only used to resolve the
  preview URL from GitHub APIs.

## [0.1.1] - 2026-06-03

- The "running" PR comment now links to the new viewport target route
  (`/p/{subjectId}/t/{targetId}/exploration`) instead of the legacy
  `/dashboard/targets/{targetId}` path.
- The initial "running" PR comment is now posted by the Duku AI GitHub App
  (server-side), matching the author of the terminal-results comment, instead
  of `github-actions[bot]`. The action no longer writes the comment itself; the
  `comment-id` output is always empty on PR events.

## [0.1.0] - 2026-05-22

Initial public release.

- **Async by design.** On a `pull_request` event the action kicks off
  the exploration, posts a single sticky "running" PR comment, and exits
  in seconds. The Platform updates the same comment in place with the
  final results once the exploration terminates — no GitHub Actions
  minutes are consumed for the duration of the exploration.
- Registers a per-PR (or per-SHA on non-PR triggers) build with Duku,
  auto-populating build metadata from the GitHub event.
- Starts an exploration by default. Set `start-run: false` to skip and
  only register the build.
- Resolves the preview URL from GitHub on `pull_request` runs
  (Deployments → Checks → Statuses → PR Comments). The resolver source
  is configurable via `preview-url-source`, with per-resolver regex
  inputs.
- Off-PR triggers (push / schedule / workflow_dispatch) start an
  exploration and exit — no PR comment is posted.
- Optional `vercel-automation-bypass-secret` allows the worker to bypass
  Vercel Deployment Protection on protected preview deployments.
- Example workflow: [`examples/preview-pull-request.yml`](./examples/preview-pull-request.yml).

### Requirements

- The **Duku AI GitHub App** must be installed on the repo for the
  terminal-results comment to be posted: <https://github.com/apps/duku-ai>.
  Without the App only the "running" comment is posted; the action still
  exits cleanly.
