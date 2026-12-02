# Antidote Preview GitHub Action

Run an Antidote exploration against your preview deployment on every pull
request and get a sticky PR comment with the top errors discovered.

> For long-lived environments (staging, prod canary, customer-specific
> deploys), use the [`environment`](../environment) action instead.
>
> For an Android app, pass the pull request's APK as `apk-path` — see
> [Android pull requests](#android-pull-requests).

## Requirements

The action records the build through the [antidote CLI](https://www.npmjs.com/package/@getantidote/cli)
(`npx --yes @getantidote/cli@3 record-preview`), as Antidote's GitLab component
does. So the runner needs:

- **Node 22.4 or newer, with `npx`**: the CLI's minimum (`engines` in its
  `package.json`). Unless the runner's own Node is that new, add this step
  before the action:

  ```yaml
  - uses: actions/setup-node@v4
    with:
      node-version: 22
  ```

- **Linux or macOS.** The action does not run on Windows runners: it stops
  before calling the CLI and says so.

## Usage

### Basic example

```yaml
permissions:
  contents: read
  deployments: read      # required for preview URL resolution

- uses: duku-ai/actions/preview@preview/v1
  with:
    api-key: ${{ secrets.PLATFORM_API_KEY }}
    product-id: ${{ vars.PLATFORM_PRODUCT_ID }}
```

### Sign in with your GitHub App installation (nothing to store or name)

If the [Antidote Bot GitHub App](https://github.com/apps/antidote-bot) is
installed on the repository and its installation is linked in the dashboard →
Settings → Integrations, the job needs no key and no id. Leave out `api-key`
and `service-identity` and let the job request a token; Antidote works out
which organisation it is from the repository the token names:

```yaml
permissions:
  contents: read
  deployments: read
  id-token: write          # the job's OIDC token, exchanged for an Antidote session

- uses: duku-ai/actions/preview@preview/v1
  with:
    product-id: ${{ vars.PLATFORM_PRODUCT_ID }}
```

The job log says when it signs in this way.

### Sign in with a service identity (no stored secret)

The action can sign in with the job's GitHub OIDC token instead
of an API key. An org admin creates a service identity in the dashboard → Settings →
Service identities, with a trust rule for
`https://token.actions.githubusercontent.com` and your repository; give its id
to the action and let the job request a token:

```yaml
permissions:
  contents: read
  deployments: read
  id-token: write          # the job's OIDC token, exchanged for an Antidote session

- uses: duku-ai/actions/preview@preview/v1
  with:
    service-identity: svc_...
    product-id: ${{ vars.PLATFORM_PRODUCT_ID }}
```

Set `api-key` or `service-identity`, not both; with neither, the job signs in
as your GitHub App installation's managed identity (above).
`oidc-audience` sets the
token's audience when the trust rule expects another one; by default it is the
Platform's origin, which is what a trust rule made in the dashboard expects.

### With a protected preview (request headers and secrets)

A preview behind Vercel Deployment Protection, a Cloudflare Access policy or
basic auth turns away a browser that does not send the right header. Give the
action the headers each run sends (`request-headers`) and the secrets those
headers reference (`request-secrets`).

For Vercel Deployment Protection:

```yaml
- uses: duku-ai/actions/preview@preview/v1
  with:
    api-key: ${{ secrets.PLATFORM_API_KEY }}
    product-id: ${{ vars.PLATFORM_PRODUCT_ID }}
    request-headers: |
      x-vercel-protection-bypass: {{secret.vercel_bypass}}
    request-secrets: |
      vercel_bypass=${{ secrets.VERCEL_AUTOMATION_BYPASS_SECRET }}
```

For a Cloudflare Access service token:

```yaml
    request-headers: |
      cf-access-client-id: {{secret.cf_client_id}}
      cf-access-client-secret: {{secret.cf_client_secret}}
    request-secrets: |
      cf_client_id=${{ secrets.CF_ACCESS_CLIENT_ID }}
      cf_client_secret=${{ secrets.CF_ACCESS_CLIENT_SECRET }}
```

How the two inputs work:

- `request-headers` takes one `Name: value` per line. A value is stored and
  shown in plain text, so every secret part goes in a `{{secret.<name>}}`
  reference. For `authorization`, `x-vercel-protection-bypass`,
  `cf-access-client-id`, `cf-access-client-secret` and `x-api-key` the
  Platform refuses anything but one reference, optionally after `Basic`,
  `Bearer`, `Key` or `Token` (`authorization: Basic {{secret.staging_basic}}`).
- `request-secrets` takes one `name=value` per line; a name is 1 to 64 of
  `a-z`, `0-9` and `_`, and not `__proto__`. The action masks every value in
  the job log. Antidote stores it encrypted on this build and never returns it in
  any read. A line with an empty value fails the step: GitHub leaves
  `${{ secrets.NAME }}` empty when the run cannot read the secret, for example
  on a pull request from a fork or one opened by Dependabot.
- Both are saved on the build the action records for this commit, and each
  run of that build sends the headers only to the origin of the URL it
  explores, so the preview gets them and the third-party sites it loads do not.
- A header may also reference a secret an org admin saved on the product or
  the environment. That secret goes only to the origins saved with it (by
  default the origin of the product's base URL or of the environment's URL);
  on a request to any other origin the header that references it is not sent.
- If the environment has a header or a secret of the same name as one of
  yours, the environment's one is used.

The `vercel-automation-bypass-secret` input is deprecated but still works:
the action sends it as the secret `vercel_automation_bypass` with the header
`x-vercel-protection-bypass: {{secret.vercel_automation_bypass}}`, and warns.
The header goes only to the origin of the URL the run explores, whatever its
host, so a Vercel custom domain works too. When `request-headers` or
`request-secrets` is set the old input is ignored, with a warning: move the
secret into `request-secrets` and remove the old input.

## Android pull requests

An Android product has no preview URL: its build is the APK. Build it in the
pull request's workflow, then point `apk-path` at it — one `.apk` file, or a
directory holding exactly one:

```yaml
- uses: duku-ai/actions/preview@preview/v1
  with:
    api-key: ${{ secrets.PLATFORM_API_KEY }}
    product-id: ${{ vars.ANTIDOTE_ANDROID_PRODUCT_ID }}
    apk-path: app/build/outputs/apk/debug
```

The action runs `antidote upload-build` with the pull request's number, head,
branch, title and run link. The CLI uploads the APK, waits until Antidote has
checked it (at most 15 minutes) and records it as the pull request's build.
Antidote then tests it as it tests a web pull request: on the product's primary
device, with the sticky comment and the check on the pull request. `run-id`
names the agentic pull request test.

- **Pull requests only.** A push with no pull request fails the step: record
  a pushed Android build with the environment action's
  [`apk-path`](../environment#android-builds).
- **No preview URL.** `exploration-url`, `wait-for-target-seconds`,
  `request-headers`, `request-secrets` and `vercel-automation-bypass-secret`
  fail the step with `apk-path`, and the preview URL resolvers are not run.
- **Release name.** The APK's version, `versionName (versionCode)`; an
  explicit `release-label` wins. It is the `target-version` output.
- **Refused builds and warnings** are the environment action's: see
  [Android builds](../environment#android-builds). Each warning is shown on
  the step and set as the `build-warnings` output.

## Behavior

**Async by design.** On `pull_request` events the action waits for the
preview to deploy, resolves its URL from GitHub, records the build, and exits
without waiting for the test. The Platform posts one PR comment per product via the
[Antidote Bot GitHub App](https://github.com/apps/antidote-bot), listing each mission
the test tried with its result, and updates it in place when the test
finishes and on later pushes — install the App on the repo for the comments
to land.

**Check run (merge gating).** On PR paths the Platform also manages a
GitHub **check run** named `Antidote Exploration (<product name>)` on the PR
head commit: created when the test starts, and concluded when it finishes:

- `success` when every mission and flow the test tried worked.
- `neutral` otherwise, including a test that didn't finish within the
  Platform-side deadline (2 hours). `neutral` doesn't block the merge: a
  problem on our side never holds up your PR.

The check output carries the same results as the PR comment. Issues the
comment lists never change the check. The check is written server-side by
the Antidote Bot GitHub App; the action itself never *writes* to the Checks
API (the `checks: read` permission below is only for the preview-URL
resolver). See [Required check](#required-check) to gate merges on it.

**Preview URL resolution.** `preview-url-source: auto` (the default) tries
the three resolvers keyed on the head commit, in order: GitHub
**Deployments**, then **Check Runs**, then commit **Statuses**. It stops at
the first hit and records which resolver won on the build (`preview-url-source`
output, `deployment.urlSource` in the Platform). `auto` deliberately never
reads PR comments — provider bots advertise a *branch alias*, which moves to
the next push, so exploring it can report a different build's behaviour as
this commit's. Pass `preview-url-source: comments` to opt into that anyway.

Set `run-exploration: false` (`start-run` is a deprecated alias) to skip the
exploration and only register the build with Antidote.

On `push`, `schedule`, and `workflow_dispatch` triggers the action starts
an exploration and exits — no sticky comment is posted, because there is
no PR to comment on.

To test a pull request from a **non-`pull_request`** trigger (e.g. a
deploy step that runs downstream of a PR event on `push` /
`deployment_status` / `workflow_run` / `repository_dispatch`), pass the
PR explicitly with `repository` + `pr-number`. The action then runs the
same PR flow as a native `pull_request` event — including the check run,
so a deploy-triggered exploration satisfies the required check too. That
path needs `github-token` (with `pull-requests: read`): the action reads
the pull request's head commit and branch from GitHub when it runs, and
fails the step when it cannot, rather than record the workflow's own
commit as the pull request's.

## Inputs

> **Signing in without a stored secret or an id.** With neither `api-key` nor
> `service-identity`, a job granted `permissions: id-token: write` signs in as
> the managed identity of your organisation's GitHub App installation: install
> the Antidote Bot GitHub App on the repository and link its installation in
> the dashboard → Settings → Integrations.

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `api-key` | No | — | Antidote Platform API key. Generate in the dashboard → Settings → API Keys. |
| `service-identity` | No | — | A service identity's id (`svc_…`) to sign in with the job's GitHub OIDC token. The job needs `permissions: id-token: write`. See [Sign in with a service identity](#sign-in-with-a-service-identity-no-stored-secret). |
| `oidc-audience` | No | _Platform origin_ | The GitHub OIDC token's audience, only with `service-identity`. |
| `product-id` | Yes | — | Antidote product ID (from the dashboard → Products). |
| `run-exploration` | No | `true` | Start an exploration after registering the build. Set to `false` to register the build only. A pull request's build is tested on a mention either way, so its preview URL is still resolved. |
| `start-run` | No | `true` | **Deprecated alias for `run-exploration`.** |
| `release-label` | No | — | Human-readable release name for this build, e.g. `1.4.2`. Recorded alongside the commit SHA and used as the build version. |
| `request-headers` | No | *(empty)* | Headers each run of this build sends to the preview, one `Name: value` per line. Put secret parts in `{{secret.<name>}}` references. See [With a protected preview](#with-a-protected-preview-request-headers-and-secrets). |
| `request-secrets` | No | *(empty)* | Secrets the headers reference, one `name=value` per line. Masked in the job log, stored encrypted, never returned. |
| `vercel-automation-bypass-secret` | No | *(empty)* | **Deprecated.** The Vercel Deployment Protection bypass secret, sent as `x-vercel-protection-bypass` to the origin of the URL the run explores. Ignored when `request-headers` or `request-secrets` is set. |
| `repository` | No | — | `owner/repo` of the pull request to test on a **non-`pull_request`** trigger (set together with `pr-number`, and needs `github-token`). Runs the PR flow. |
| `pr-number` | No | — | PR number to attach to on a non-`pull_request` trigger (set together with `repository`). |
| `apk-path` | No | — | A pull request's Android build: one `.apk` file, or a directory holding exactly one. Runs `antidote upload-build`. See [Android pull requests](#android-pull-requests). |
| `exploration-url` | No | _resolved_ | Override the URL to explore. If unset and on a PR, the preview URL resolvers run; a PR build recorded with no URL can't be tested. Off a PR it falls back to the product's base URL. When set, no `github-token` is required. |
| `preview-url-source` | No | `auto` | Preview URL resolver on `pull_request`. One of `auto`, `deployments`, `checks`, `statuses`, `comments`, `none`. `auto` runs only the sha-keyed resolvers (deployments → checks → statuses) and never reads PR comments. `none` records the build with no URL, so it can't be tested. |
| `preview-timeout-seconds` | No | `600` | How long to wait for the preview to finish deploying. Every resolver keeps looking until then, as CI starts on the push, before the preview is up. Keep the job's `timeout-minutes` above it. |
| `preview-poll-interval-seconds` | No | `5` | How often to look for the preview URL while waiting. |
| `preview-deployment-environment-regex` | No | `preview\|review\|staging\|(?<![a-z])pr(?![a-z])` | Regex matching the GitHub Deployment environment (Deployments resolver). Only a deployment whose latest status is `success`, or `inactive` after a success, counts, through its `environment_url`. |
| `preview-check-name-regex` | No | *(empty)* | Regex matching a Check Run name. If omitted, checks are skipped in `auto`. |
| `preview-status-context-regex` | No | *(empty)* | Regex matching a commit status context. If omitted, statuses are skipped in `auto`. |
| `preview-comment-author-logins` | No | *(empty)* | Comma-separated bot/user logins to scan in PR comments, e.g. `vercel[bot],netlify[bot]`. If omitted, comments are skipped in `auto`. |
| `preview-url-regex` | No | *(empty)* | Regex to extract the preview URL from provider text (Comments resolver). Defaults to a generic `http(s)` heuristic. |
| `wait-for-target-seconds` | No | *(empty)* | Seconds to let the platform wait for the resolved URL to actually **serve** before dispatching. The resolvers above only prove a URL was *published*; a preview that loses the race with its own deploy is still cold when the run fires. Empty dispatches immediately, as before. The platform caps the window and warns in the step log if it shortens your request. |
| `pr-tests` | No | *(empty)* | How pull requests are tested. `mention` (the default) waits for a comment mentioning `@antidoteapp`; `first_revision` also tests each pull request's first build automatically, unless it is a draft, and later pushes wait for a mention. Add `ready_for_review` to the workflow's `pull_request` types so a draft is tested once it is marked ready. |
| `credential-set` | No | *(empty)* | The credential set to log in with, by name or ID, from this product's sets. An unknown set fails the step; it never falls back to the default. Empty uses the product's default login. Ignored when `run-exploration` is false. |
| `github-token` | No | the job's token | Token used to resolve the preview URL from GitHub APIs (Deployments / Checks / Statuses / comments), and to read the pull request's head with `repository` + `pr-number`. Not required on a `pull_request` run when `exploration-url` is supplied. |
| `github-installation-id` | No | — | **Deprecated, ignored.** The Platform finds the Antidote Bot GitHub App installation itself. |
| `auth-url` | No | — | **Deprecated, ignored.** The antidote CLI finds the sign-in endpoint itself. |

## Outputs

| Name | Description |
|------|-------------|
| `target-id` | ID of the build registered with Antidote. |
| `target-name` | Human-readable name of the build. |
| `target-version` | Version assigned to the build. |
| `run-id` | The agentic execution the build started (on a pull request, its agentic pull request test). Empty when nothing was started. |
| `run-status` | `triggered` when an agentic execution started, else `skipped`. The results are posted to the pull request by the Antidote Bot GitHub App. |
| `exploration-batch-id` | **Deprecated:** always empty. |
| `comment-id` | **Deprecated:** always empty. The comment is posted server-side by the Antidote Bot GitHub App. |
| `preview-url-source` | How the preview URL was found: `deployments`, `checks`, `statuses`, `comments`, or `override` when `exploration-url` was set. Empty when no URL was sent. |
| `build-warnings` | `apk-path` only: warnings about the uploaded APK, one per line. |

## Permissions

```yaml
permissions:
  contents: read            # checkout
  pull-requests: read       # only with repository + pr-number
  deployments: read         # Deployments resolver
  checks: read              # Checks resolver (if used)
  statuses: read            # Statuses resolver (if used)
  issues: read              # PR comments resolver (if used)
  id-token: write           # with service-identity, or to sign in as the managed identity
```

The **workflow token needs no additional scopes for the check run** — it
is created and concluded server-side by the Antidote Bot GitHub App, which
needs **Checks: Read & write** on its installation (new), in addition to
the pull-request access the comment flow already uses. If your org
installed the App before this permission existed, GitHub prompts an org
admin to approve the update (Org Settings → GitHub Apps → Antidote Bot →
Review request). Until approval the Platform warns and retries the
check-run writes.

## Repository configuration

Add the following in your repo (Settings → Secrets and variables → Actions):

| Name | Kind | Purpose |
|------|------|---------|
| `PLATFORM_API_KEY` | Secret | Antidote Platform API key; not needed with `service-identity`. |
| `PLATFORM_PRODUCT_ID` | Variable | Antidote product ID (not sensitive). |
| `VERCEL_AUTOMATION_BYPASS_SECRET` | Secret (optional) | Vercel Deployment Protection bypass for protected previews, passed in `request-secrets`. |

## Required check

To block merges until the exploration finishes, mark the check as
required in branch protection. The check run replaces CI jobs that poll
`batch(id) { status }`.

1. Install the [Antidote Bot GitHub App](https://github.com/apps/antidote-bot) on
   the repo and have an org admin **approve the App's Checks permission**
   (see [Permissions](#permissions)). Do this first — a required check
   that the App cannot write blocks every merge.
2. Run the workflow once on any PR and note the exact check name:
   `Antidote Exploration (<product name>)`. (A product with an empty name
   falls back to an internal target id — set the product name first so
   the check name is stable.)
3. Repo Settings → Branches → your protection rule → **Require status
   checks to pass** → add that name.
4. Delete the CI job that polls `batch(id) { status }`.

**Only require the check if the workflow genuinely runs on every PR you
gate.** A PR where no exploration starts leaves the required check as
"Expected — waiting" forever. Watch for: `paths:`/`branches:` filters or
`if:` conditions skipping the job, `run-exploration: false`, draft PRs your
workflow skips, and fork PRs (no secrets on `pull_request` from forks,
so the action cannot authenticate). If a PR wedges, the unblocks are
re-running the workflow, an admin merge, or removing the check from the
protection rule.

Semantics worth knowing:

- **The check name is keyed on your Antidote product**, not the PR or batch,
  so it is stable across PRs.
- **Renaming the product renames the check** — update the branch
  protection rule after a rename, or merges block on a check that will
  never report again.
- **A test that doesn't finish concludes `neutral`** after the deadline, so
  it doesn't block the merge.
- **A force-push while a test is running** leaves the new head's check as
  "Expected — waiting" until the action runs again on the new commit
  (standard required-check semantics).

## Vercel preview URL

If your repo uses the Vercel GitHub integration, `preview-url-source: auto`
(the default) picks up the preview deployment via GitHub Deployments — the
per-commit URL Vercel publishes for that exact build.

The Vercel bot's PR comment is a different thing. Its **Preview** link is the
*branch alias* (`<project>-git-<branch>-<team>.vercel.app`), which Vercel
re-points at every new deployment on the branch. `auto` will never use it: by
the time an exploration navigates it, the alias may already serve the next
push, and the run would attribute another build's behaviour to this commit.
Opt in explicitly if you want it anyway:

```yaml
- uses: duku-ai/actions/preview@preview/v1
  with:
    api-key: ${{ secrets.PLATFORM_API_KEY }}
    product-id: ${{ vars.PLATFORM_PRODUCT_ID }}
    preview-url-source: 'comments'
    preview-comment-author-logins: 'vercel[bot]'
```

## Examples

- [`examples/preview-pull-request.yml`](./examples/preview-pull-request.yml) — minimal `pull_request` workflow
- [`examples/preview-android.yml`](./examples/preview-android.yml) — build a pull request's APK and test it

## Troubleshooting

**Action not found.** Confirm you're pinning a tag that exists, e.g.
`duku-ai/actions/preview@preview/v1.2.0`. The floating major
(`preview/v1`) follows the newest stable `1.x` release.

**API connection fails.** Verify `api-url` is reachable from GitHub
Actions runners, the `api-key` is current (or the service identity's trust
rule matches this repository), and check the action logs for the antidote
CLI's error.

**npx was not found on this runner.** The action runs the antidote CLI with
`npx`. Add `actions/setup-node` before the step on a self-hosted runner.

**Sticky "running" PR comment missing.** Since 0.1.1 the comment is
posted server-side by the Antidote Bot GitHub App, not by the action:

- Verify the [Antidote Bot GitHub App](https://github.com/apps/antidote-bot) is
  installed on the repo.
- Check the action logs confirm the exploration actually started (the
  comment is only posted for a started exploration with PR context).

**Terminal results never appear in the PR comment.** The Platform
updates the comment via the Antidote Bot GitHub App after exploration
finishes:

- Verify the [Antidote Bot GitHub App](https://github.com/apps/antidote-bot) is
  installed on the repo.
- Check exploration status in the dashboard — if it's still running, the
  comment will update once it terminates.

**Required check stuck on "Expected — waiting for status".** GitHub
shows this when the check name is required but no run exists on the head
commit. Causes, roughly in order of likelihood: the workflow didn't run
on this commit (skipped by `paths:`/`branches:`/`if:` filters, a draft
PR, a fork PR without secrets, or a force-push — re-run it);
`run-exploration: false` (no exploration means no check, ever); the App isn't
installed on the repo, or its Checks permission hasn't been approved by
an org admin yet; or the check name in branch protection no longer
matches (product renamed). Timing: the check normally appears within
seconds of the workflow run; if the first create attempt fails, the
Platform retries it a few minutes later.

**Check concluded `neutral`.** A mission or flow the test tried didn't
work, or the test didn't finish within the deadline. It doesn't block the
merge; the check output and the PR comment list each mission's result.
