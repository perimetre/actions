# actions

Reusable GitHub Actions workflows for Périmètre projects. Call one as a job in a project's workflow:

```yaml
jobs:
  example:
    uses: perimetre/actions/.github/workflows/<file>.yml@v1
```

`v1` moves to each new 1.x release, so projects get fixes and new features without changing anything. A breaking change is released as `v2`, and each project moves when it's ready. To stay on one release, use its full tag, such as `@v1.0.0`.

This README says what each workflow is for and what it needs. The inputs, and a usage example where there is one, are in the workflow file itself; the file is the reference when the two disagree.

## Deploying

### [`deploy-wordpress.yml`](.github/workflows/deploy-wordpress.yml) and [`deploy-wordpress-headless.yml`](.github/workflows/deploy-wordpress-headless.yml)

Deploy a WordPress site's own code to a Cloudways application with rsync over SSH, in place of Cloudways' Git deployment. The site lists what it owns: directories (theme, custom plugins, MU-plugin directories) are mirrored with deletions, single files are copied without them. WordPress core, third-party plugins, uploads and server configuration are never touched.

| | Standard | Headless |
| --- | --- | --- |
| Default source | `apps/wp/wp-content` | `apps/cms/wp-content` |
| Cache purge | the caller's `cache_purge_command`, if any | object cache and WPGraphQL Smart Cache |

Both can install Composer dependencies on the server's PHP version (`php_version`, default 8.4), preview with `dry_run`, and post the result to Slack.

Needs, in the GitHub environment named by the `environment` input: variables `SSH_HOST` and `SSH_USER` and secret `SSH_PASSWORD`, from a Cloudways application credential with shell access. The caller passes `secrets: inherit` and grants `actions: read`. For Slack, the caller passes `slack_channel_id`, and the organization secret `SLACK_BOT_TOKEN` posts; without the input, nothing is posted. Sentry release reporting stays in the caller's workflow.

One deploy runs per Cloudways server at a time: the deploy job's concurrency group is named after the `server` input, or the `environment` input without it. GitHub keeps one waiting job per group, and a newer one replaces it, even for another site on the same server. A repository whose push deploys to several servers at once (one codebase, several sites) passes a different `server` to each call, or one of them gets cancelled. Groups are per repository, so deploys from two repositories on one server do not queue.

## Notifying Slack

### [`slack-deployment-notifications.yml`](.github/workflows/slack-deployment-notifications.yml)

Posts ✅ Deployed or 🟥 Build Failed, with the commit and the failed step, after a deploy job that runs in GitHub Actions. Run it as a job with `needs: <deploy job>` and `if: always()`. Cancelled and skipped deploys post nothing.

Needs `SLACK_BOT_TOKEN` (scope `chat:write`, bot invited to the channel) and `SLACK_CHANNEL_ID`. The caller grants `actions: read` so the message can name the failed step.

### [`continuous-deployment.yml`](.github/workflows/continuous-deployment.yml)

For Cloudflare Workers deployed by Workers Builds: polls Cloudflare's API until the Worker's deployment for the pushed commit shows up, then posts it to Slack. A timeout or an error is posted too.

Needs secrets `CLOUDFLARE_API_TOKEN` (Workers Scripts: Read), `CLOUDFLARE_ACCOUNT_ID` and `SLACK_BOT_TOKEN`, and variables `CLOUDFLARE_WORKER_NAME` and `SLACK_CHANNEL_ID`.

### [`slack-pr-notifications.yml`](.github/workflows/slack-pr-notifications.yml)

Posts pull request activity to Slack: a PR opened, a review requested, a human comment, a review submitted. Messages appear under the GitHub user's Slack name and avatar when they can be matched, and @mentions become Slack mentions. Trigger the caller on `pull_request` (`opened`, `review_requested`), `issue_comment` and `pull_request_review`. The user matching is in [`.github/scripts/slack-user-lookup.js`](.github/scripts/slack-user-lookup.js).

Needs `SLACK_BOT_TOKEN` (scopes `chat:write.customize`, `users:read`, `users:read.email`) and `SLACK_CHANNEL_ID`. Optional `SLACK_USER_MAPPING`, a JSON map of GitHub username to Slack member ID, for people the matching misses.

## Checking pull requests

These fail the check when something expected is missing from a change. The first two read the pull request's diff, so call them from a `pull_request` workflow.

| Workflow | Fails when |
| --- | --- |
| [`check-file-changed.yml`](.github/workflows/check-file-changed.yml) | the file at `filePath` was not added or changed, e.g. a changelog |
| [`check-directory-files-changed.yml`](.github/workflows/check-directory-files-changed.yml) | no file under `directoryPath` was added or changed, apart from `ignoreFiles`, e.g. `.changeset` |
| [`check-package-version.yml`](.github/workflows/check-package-version.yml) | `package.json`'s version is not higher than in the parent commit |

## Changing this repository

- A merge to master reaches no project until it is released. Before merging, test the change from a project with `@<your-branch>`. Workflows here that call each other, or check out this repository, use `v1`: a branch test runs those parts at the released version.
- To release, tag the merge commit on master with the next version, such as `v1.1.0`, and publish a GitHub Release for that tag with notes on what changed for callers. Then force-move the major tag (`v1`) to the same commit. Fixes bump the patch number, new inputs or workflows the minor one. A change that breaks an existing caller, such as removing or renaming an input or changing what a default does, starts a new major version: in that release, also change the internal `@v1` and `ref: v1` references to the new major tag.
- `deploy-wordpress.yml` and `deploy-wordpress-headless.yml` are twins kept as separate files on purpose. A change to the checks, the Composer step, the transfer or the notify job goes in both.
- Pass inputs to scripts through `env:`, never as `${{ }}` inside a script, so a value can't inject code.
