# What to expect at each Hammock level

Levels are cumulative: a project at a level passes every skill at that level and below. Run `ensure-hammock-readiness` to check or reach a level; nothing is changed without your approval.

## Essential: docs and metadata

Only files that describe the project change. No CI, no bots, no code.

- `README.md`, `LICENSE`, `CONTRIBUTING.md` and `AGENTS.md` exist, are accurate, and their commands work.
- Issue forms (bug report, feature request), an issue template config and a pull request template are in `.github/`.
- Behavior: nothing runs differently. New contributors and coding agents can build, test and submit a change from the docs alone.

## Recommended: tooling and CI

Adds automation. Each piece below is a workflow or config file in the repo.

**Order:** `ensure-zizmor` is applied first. Every workflow generated afterwards is scanned locally with zizmor as it is written, and safe autofixes are applied, so the project never gets a workflow that zizmor rejects.

### zizmor
`.github/workflows/zizmor.yml` scans your workflows for security problems (unpinned actions, injection, excess permissions) on pushes and pull requests. All `uses:` lines are pinned to a commit SHA with a version comment.

### Tests
Each main language has a fast, hermetic test battery (no network) that exercises every direct dependency. It runs in CI on every pull request and is the gate for automerge.

### Renovate
Renovate opens dependency update PRs for manifests, GitHub Actions, container images and `# renovate:`-annotated versions.

- New versions wait 7 days before a PR is opened. Vulnerability fixes and Go toolchain releases do not wait.
- Updates, majors included, **automerge once the test battery passes**, provided the battery is a required status check. If it is not, automerge is turned off and you are told.
- PR titles use semantic commits (`chore(deps): ...`), so they feed the release notes.
- Dependabot only raises alerts; it does not open PRs.
- Merged branches are deleted automatically. You must install the Renovate GitHub app once on the repo.

### Commit and PR format (commitlint)
Pull request commits are checked in CI against Conventional Commits (`feat: ...`, `fix(scope): ...`). A failing title is fixed by editing it; the check reruns.

### Release notes (git-cliff)
On every push to the default branch, a workflow computes the next SemVer version and replaces a **draft** GitHub release with grouped notes. The draft is machine-owned: never edit it. Publishing the draft by hand cuts the release.

### Automated releases
Releases happen unattended, on a schedule rather than on every merge:

- **Scheduled:** a cron (monthly, off the hour, e.g. `17 4 1 * *` UTC) selects the default-branch commit.
- **Manual:** dispatching the release workflow does the same for urgent cuts.
- A tag is created only if there are releasable commits since the last tag **and** all required tests are green on exactly that commit. Otherwise the run ends without a tag.
- Publishing runs from the tag, and a failed delivery is retried for that one tag without creating duplicates.
- Pushing a tag by hand is not the trigger; the scheduled or dispatched workflow is.

### Go repos only
A golangci-lint v2 config plus a CI job run on every push and pull request, with its version kept current by Renovate.

## Advanced: may change project code

- Go repos: `.golangci.yml` is based on the [maratori golden config](https://github.com/maratori/golangci-lint-config), with every deviation marked `# custom: <reason>`. Expect new lint findings in existing code.
- A Makefile gets `lint` and `lint-fix` tasks pinned to the same golangci-lint version as CI; Renovate updates both together.
