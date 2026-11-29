# github-action-yamllint

A composite GitHub Action that lints every YAML file of the caller's checkout with
[yamllint](https://github.com/adrienverge/yamllint), against the caller's `.yamllint`. yamllint and its dependencies
are pinned by version and SHA-256 in [`requirements.txt`](requirements.txt), so a replaced or compromised release on
PyPI fails the hash check instead of running. The **YAML Lint** check of
[github-actions-template](https://github.com/nephosolutions/github-actions-template) and the repositories generated
from it runs it.

## Usage

```yaml
jobs:
  yamllint:
    name: YAML Lint
    runs-on: ubuntu-26.04
    timeout-minutes: 10
    permissions:
      contents: read
    steps:
      - name: Check out code
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Lint YAML
        uses: nephosolutions/github-action-yamllint@<sha> # v1.0.0
```

The action checks the runner, creates a venv of the runner's `/usr/bin/python3` in `$RUNNER_TEMP`, installs
`requirements.txt` into it (`--require-hashes --only-binary :all: --no-deps`) and runs `yamllint --format github .` in
the workspace root. yamllint reads the repository's `.yamllint` (or `.yamllint.yaml`, `.yamllint.yml`), and its
defaults without one. Errors fail the step and appear as annotations on the pull request; warnings appear as
annotations only.

Pin the commit SHA of a release, with its version as a comment. A tag can be moved and a branch moves on its own; a
SHA runs exactly the code that was reviewed and released. Take the SHA of a `vX.Y.Z` tag from the releases, not a
commit in between:

```sh
git ls-remote https://github.com/nephosolutions/github-action-yamllint.git refs/tags/v1.0.0
```

### Keeping the pin current

Dependabot's `github-actions` ecosystem proposes the next release's SHA and rewrites the version comment. Exclude
`nephosolutions/*` from the cooldown, so our own releases arrive without waiting (see this repository's
`.github/dependabot.yml`). A new yamllint version reaches callers this way, as a patch release.

## Interface

What callers depend on. Changing any of it incompatibly (a removed or renamed input or output, a new required input,
more permissions, another runner) is a major release.

| Item | Value |
|------|-------|
| Inputs | none |
| Outputs | none |
| Permissions the caller must grant | `contents: read`, for the checkout before the action. The action itself uses no token. |
| Runner | `ubuntu-26.04`, x86_64. The action fails with an error on another OS or architecture, or when `/usr/bin/python3` isn't 3.14. |
| Reads | the checkout in `$GITHUB_WORKSPACE` and its `.yamllint` |
| Writes | a venv in `$RUNNER_TEMP/github-action-yamllint` |

## Bumping yamllint

**Dependabot** (`pip` in `.github/dependabot.yml`) proposes new versions of the three pins in `requirements.txt` once a
week, in one pull request with the `deps` prefix, after a 7-day cooldown. Merged, it cuts a patch release. It rewrites
each bumped pin's hashes with those of every file of the new version on PyPI (all wheels and the source
distribution), not only the wheel for ubuntu-26.04: pip still installs only a file with one of those hashes, never the
source distribution (`--only-binary :all:`), and the action's runner check keeps the Python version pinned. In its pull
request, check:

- yamllint's [changelog](https://github.com/adrienverge/yamllint/blob/master/CHANGELOG.rst): a new or stricter
  default rule can fail callers' checks that passed before. If one does, mark the pull request's title breaking
  (`deps!:`), which makes the release major.
- yamllint's runtime dependencies (`dependencies` in its `pyproject.toml`): `--no-deps` installs only what
  `requirements.txt` lists, so a new dependency must be added there, with its hash, and a dependency's new version
  must still satisfy yamllint's range.

**By hand:** download the wheels for ubuntu-26.04's Python and take their hashes. pip doesn't widen a
`manylinux_2_X` platform to older compatible tags, so name each tag a PyYAML wheel may carry:

```sh
pip download --dest wheels --no-deps --only-binary :all: \
  --implementation cp --python-version 3.14 \
  --platform manylinux_2_28_x86_64 --platform manylinux_2_17_x86_64 --platform manylinux2014_x86_64 \
  yamllint==X.Y.Z pathspec==X.Y.Z pyyaml==X.Y.Z
pip hash wheels/*
```

Put each version and its wheel's hash into `requirements.txt`, replacing the pin's old hashes, Dependabot's included.
When ubuntu-26.04's runner moves to another Python (or callers move to another runner), `EXPECTED_PYTHON` in
`action.yml` moves, and `requirements.txt` must hold the hash of PyYAML's wheel for the new Python; another runner is a
major release.

## Lifecycle copies

Copied from [github-actions-template](https://github.com/nephosolutions/github-actions-template), their canonical
source: a change to one is made there first and then carried into the copies.

| File | What it does |
|------|--------------|
| `.github/workflows/pull-request.yaml` | Job **Pull Request Check**: the pull request's title is a Conventional Commit (or GitHub's `Revert "…"`), its description has a *Why* and a *What* section and at least 30 characters besides them. Bots are exempt from the description check, not the title check. |
| `.github/workflows/lint.yaml` | Jobs **actionlint** (lints the workflows; of `action.yml` only the inputs they pass, not its scripts) and **YAML Lint** (lints every YAML file against `.yamllint`; here with this repository's own action, `uses: ./`, so the required check tests the code under review). |
| `.github/workflows/release.yaml` | Job **Release Please**: opens the release pull request and tags `vX.Y.Z`, as the repository's own release App. Skipped on template repositories. |
| `.github/dependabot.yml` | Weekly grouped update of the action pins, prefix `deps`, a 7-day cooldown except for `nephosolutions/*`. Here also of `requirements.txt` (`pip`). |
| `.github/CODEOWNERS` | `@nephosolutions/github-actions-maintainers` owns everything. |
| `.github/pull_request_template.md` | The *Why* and *What* sections the Pull Request Check asks for. |
| `.github/actionlint.yaml`, `.yamllint`, `.editorconfig` | Linter and editor settings. |
| `release-please-config.json`, `.release-please-manifest.json` | One package at the root, tags `vX.Y.Z` from 1.0.0, one `CHANGELOG.md`. Changes to `.github/` alone cut no release. |
| `REUSE.toml`, `LICENSES/Apache-2.0.txt` | Copyright and license of the files without an SPDX header (this README, the pull request template, the two JSON files, the `CHANGELOG.md` release-please creates), and the license text where [REUSE](https://reuse.software) looks for it. `LICENSE` holds the same text for GitHub. |

`Pull Request Check`, `actionlint` and `YAML Lint` are the required checks on `main`, set in the organization's
repository settings (managed as code) on every repository generated from
[github-actions-template](https://github.com/nephosolutions/github-actions-template). They are the job names, so
rename a job there first. `.github/workflows/test.yaml` (job **Fails on a YAML error**, not required) checks that the
action fails on a file with a YAML syntax error.

## Release App

The release job (`.github/workflows/release.yaml`) runs release-please as a GitHub App of this repository's own,
never with `GITHUB_TOKEN`:

- **Why an App:** a pull request opened with `GITHUB_TOKEN` doesn't start its checks until a maintainer approves them,
  so the release pull request's required checks would wait. And the tag ruleset below rejects tags from anyone else.
- **Why one per repository:** an App's private key can mint a token for every repository the App is installed on.
  With a shared App, anyone who can change a workflow in one repository could tag a release in another.

What the job needs:

1. **The App:** installed only on this repository, webhook off, with these repository permissions and no access to
   anything else:

   | Permission | Access | Used for |
   |------------|--------|----------|
   | Contents | Read and write | The release commit, tags and releases |
   | Pull requests | Read and write | The release pull request |
   | Issues | Read and write | release-please's labels (`autorelease: pending` / `tagged`) |
   | Metadata | Read-only | Always required |

   Deliberately no **Workflows** permission: with it, a leaked token could add a workflow that grants itself any
   `GITHUB_TOKEN` scope, OIDC included. release-please doesn't need it. The job requests exactly the three permissions
   above for its token, so an App without one of them fails when the token is created.
2. **The client ID** as the repository variable `RELEASE_PLEASE_CLIENT_ID`. It isn't secret.
3. **The private key** as the secret `RELEASE_PLEASE_PRIVATE_KEY` of an environment named `release` that only `main`
   may deploy from, admins included. Never as a repository secret: that reaches workflows on any branch, so anyone
   with push could mint an App token there.
4. **A ruleset covering all tags** (creation, update, deletion) whose only bypass actor besides admins is the App, so
   only merged code releases.

Until all of this is set up, the job fails on every push to `main` with a pointer to this section.

Maintainers in the nephosolutions organization follow its internal runbook for this setup.

## Versions

The repository is released as a whole by [release-please](https://github.com/googleapis/release-please): tags
`vX.Y.Z` from 1.0.0 on, one `CHANGELOG.md`. Pull requests are squash-merged, so the pull request's title is the
commit message release-please reads; the Pull Request Check makes sure it's a Conventional Commit.

| Commit | Release | Use for |
|--------|---------|---------|
| `feat:` | minor | a new optional input or output, new behaviour that passes what passed before |
| `fix:` | patch | a fix |
| `deps:` | patch | updates of what callers run. Dependabot uses this prefix, so callers receive security fixes. |
| `feat!:`, `fix!:` or a `BREAKING CHANGE:` footer | major | an incompatible change of the [Interface](#interface) |
| `ci:`, `docs:`, `chore:`, `refactor:`, `style:`, `test:`, `build:` | none | the rest; not listed in the changelog |

**Dependabot `deps` bumps of the repository's own CI:** `release-please-config.json` excludes `.github` from the
releases, so they cut none. A bump of `requirements.txt` changes what callers run and cuts a patch release.

**No release loops:** a shared workflow never calls another shared workflow, neither in what it ships nor in its CI,
and actions don't use each other in a cycle. Otherwise a release of one would be proposed to the other, whose release
would be proposed back, and so on. A shared workflow may use actions; their releases reach its callers as a patch.

### Reviewing a Dependabot pull request

The diff shows only the new SHA and version comment. Open the compare link in the pull request's description (or
`https://github.com/<owner>/<repo>/compare/<old-sha>...<new-sha>`) and read what changed in the action itself, and its
release notes; for a major update, check what callers must change. Never auto-merge the update of an action or
workflow that receives a secret or `id-token: write`.

## Contributing

- Branch off `main` and open a pull request with a Conventional Commit title and the template's *Why* and *What*.
  `main` takes changes only through a pull request that passes the required checks and has a code owner's approval
  of its last push; a new push dismisses earlier approvals. Pull requests are squash-merged. Admins can bypass the
  rules, but only through a pull request, where the bypass stays visible.
- Pin every action to a full commit SHA with its version as a comment, and run jobs on a fixed runner image
  (`ubuntu-26.04`), not `ubuntu-latest`.
- Give every workflow `permissions: {}` at the top, and each job only what it needs.
- Pass values into `run:` scripts through `env:`, never as `${{ }}` expressions inside the script.
- No job fails as its intended result: a negative test asserts the expected failure inside a job that itself
  succeeds (a step with `continue-on-error: true` and a check of its `outcome`), so every check on a pull request is
  green when the change is right.
- Never `pull_request_target`, and never `workflow_run` with secrets: both run with the base repository's secrets on
  code a pull request can influence.
- Run `actionlint` and `yamllint .` before pushing, the same as CI: errors fail, warnings (line length) only show.
  `.yamllint` exempts `.github/workflows/` from `line-length`: pinned `uses:` lines don't fit 120 characters, and
  actionlint checks those files.
