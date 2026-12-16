# bvandrc-conventions

Coding conventions shared across my projects, synced into each repo for both AI agents and humans.

## What's here

| File | Scope |
| --- | --- |
| [`conventions/all.md`](conventions/all.md) | Practice for every repo: branches, commit messages, labels, formatting, comments, testing, pull request reviews |
| [`conventions/typescript.md`](conventions/typescript.md) | Language-level TypeScript/JavaScript rules |
| [`conventions/react.md`](conventions/react.md) | Component, JSX, folder layout, event listener, and accessibility rules |
| [`conventions/ts-testing-all.md`](conventions/ts-testing-all.md) | TypeScript testing rules shared by every suite: unit vs end-to-end, test IDs, locators, naming, assertions |
| [`conventions/playwright.md`](conventions/playwright.md) | Playwright-specific: test layout, accessibility scans |
| [`conventions/ts-unit-testing.md`](conventions/ts-unit-testing.md) | Vitest-specific: unit test layout, fixtures |
| [`conventions/npm-publishing.md`](conventions/npm-publishing.md) | For packages published to npm: releasing, trusted publishing, `package.json` publish fields, versioning |
| [`conventions/python.md`](conventions/python.md) | For every Python repo: tooling, Ruff and pyright setup, typing, layout, testing, CI |
| [`conventions/pypi-publishing.md`](conventions/pypi-publishing.md) | For packages published to PyPI: releasing, trusted publishing, `pyproject.toml` publish fields, versioning, changelog |
| [`conventions/biome.base.jsonc`](conventions/biome.base.jsonc) | Shared Biome lint and format settings |

- `all.md` stands alone and applies to every repo, whatever the stack.
- `npm-publishing.md` stands alone too, and applies only to repos that publish to npm.
- `python.md` stands alone, and applies to every Python repo.
- `pypi-publishing.md` stands alone too, and applies only to repos that publish to PyPI.
- `typescript.md` is the base for everything else here.
- `react.md` builds on `typescript.md`.
- `ts-testing-all.md` builds on `typescript.md`, and holds the testing rules that don't split by suite/scope (ie E2E vs Unit).
- `playwright.md` and `ts-unit-testing.md` each build on both `typescript.md` and `ts-testing-all.md`.
- `biome.base.jsonc` is the executable half of `typescript.md` — sync the two together.

## How consuming repos use these

Each consuming repo commits a **copy** of these files under its own `conventions/`, kept current by a scheduled GitHub Action that opens a pull request whenever this repo changes.

Where a sync lands depends on the branch it runs from. On the default branch — every scheduled run, and a manual run left on `main` — it opens a pull request. Dispatch it manually from any other branch and it commits straight to that branch instead, so work already in flight can pull in the current conventions without a second pull request to merge.

A repo should sync only the files it needs, and should sync every file that one it's syncing requires — the workflow names them explicitly. Because of that, a file here may reference the ones it builds on, but never the ones that build on it: `react.md` may point at `typescript.md`, while `typescript.md` names no framework file, since it cannot know which of them a given repo has. Concretely, only these are safe to assume from another file's presence:

- Any repo with TypeScript has `typescript.md`.
- Any repo with React has `react.md` (and so `typescript.md`).
- Any repo with a TypeScript test suite, of any kind, has `ts-testing-all.md`.
- Any repo with Playwright has `playwright.md` (and so `ts-testing-all.md`).
- Any repo with Vitest unit tests has `ts-unit-testing.md` (and so `ts-testing-all.md`).
- Any repo that publishes to npm has `npm-publishing.md`.
- Any Python repo has `python.md`.
- Any repo that publishes to PyPI has `pypi-publishing.md`.

This governs edits made here, not what a consuming repo's agent needs to know — it can just look at what its own `conventions/` directory actually holds.

The files are copied rather than referenced because agent instruction files are read at session start, before any dependency is installed — a remote or web session clones the repo and begins immediately, so anything not committed is simply absent. Committing them also means convention changes show up in pull request diffs instead of appearing silently.

**Edit here, never downstream.** A downstream edit is overwritten by the next sync. Change a rule in this repo and let the sync PR carry it out.

## Setting up a new consumer

The sync logic lives here, in [`.github/workflows/sync.yml`](.github/workflows/sync.yml), as a reusable workflow. A consuming repo only declares when to run and which files it wants, so a fix to the sync itself reaches every project without editing them.

Add `.github/workflows/sync-conventions.yml` to the repo:

```yaml
name: Sync Conventions

on:
  schedule:
    - cron: '0 9 * * 1' # Mondays, 09:00 UTC
  workflow_dispatch: # Allows manual triggering

permissions:
  contents: write
  pull-requests: write
  id-token: write # For apply-with-claude

jobs:
  sync:
    uses: bvandrc/bvandrc-conventions/.github/workflows/sync.yml@main
    with:
      files: all.md typescript.md react.md ts-testing-all.md playwright.md ts-unit-testing.md biome.base.jsonc
      apply-with-claude: true
    secrets: inherit
```

Then, in the consuming repo:

1. Set `files` to the subset that repo needs. A backend TypeScript project might use `typescript.md all.md`.
2. Import the same files from its `CLAUDE.md`, one `@conventions/<file>` per line. The `files` input decides what exists on disk; the imports decide what Claude loads, and the two should match.
3. Enable **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests**. It is off by default, and without it the run fails with `GitHub Actions is not permitted to create or approve pull requests` _after_ pushing the branch — so the sync looks half-done.
4. Set up [Claude](#applying-conventions-with-claude), or drop `apply-with-claude`, `id-token`, and `secrets` from the file above to only sync.
5. Run it once via **workflow_dispatch** to seed `conventions/`.

For a repo syncing every markdown file, the `CLAUDE.md` import looks like this:

```markdown
## Code conventions

Conventions live outside this file, synced from https://github.com/bvandrc/bvandrc-conventions — follow all of them:

- @conventions/all.md — practice for every repo: branches, formatting, comments, testing, writing, PR reviews
- @conventions/typescript.md — language-level TypeScript/JavaScript rules
- @conventions/react.md — component, JSX, and accessibility rules
- @conventions/ts-testing-all.md — testing rules shared by every TypeScript suite: unit vs end-to-end, test IDs, locators, naming, assertions
- @conventions/playwright.md — Playwright-specific: test layout and accessibility scans
- @conventions/ts-unit-testing.md — Vitest-specific: unit test layout, fixtures
- @conventions/npm-publishing.md — for a package published to npm: releasing, `package.json` publish fields, versioning
```

A Python repo imports `all.md`, `python.md`, and, if it publishes to PyPI, `pypi-publishing.md`. To apply them with Claude, also set `python-version`, so the job sets up Python, and `runs-on: windows-latest` if the repo's dependencies only install on Windows:

```yaml
with:
  files: all.md python.md pypi-publishing.md
  apply-with-claude: true
  python-version: '3.12'
  runs-on: windows-latest # only if the dependencies need it
secrets: inherit
```

## Biome config

`biome.base.jsonc` rides the same sync as the markdown: it lands in `conventions/` like everything else, and the repo's `biome.jsonc` extends it.

```jsonc
{
  "extends": ["./conventions/biome.base.jsonc"],
  "files": { "includes": ["**", "!!conventions"] }
}
```

The `!!conventions` exclusion keeps Biome from formatting or linting the synced files themselves. They are formatted here before they sync, and every sync overwrites them anyway, so checking them downstream only costs time. `extends` still reads the base: a config file Biome loads is not subject to `files.includes`.

It is distributed by copy rather than as an npm package to match the way convention `.md` files are synced.

**What belongs where.**

- **The base** holds formatter style, Markdown and YAML formatting, and the rules it raises from warning to error. Each setting's reason is a comment beside it in [`biome.base.jsonc`](conventions/biome.base.jsonc).
- **The repo's own `biome.jsonc`** holds everything the shared file cannot know: `files.includes`, test-file `overrides`, and framework rules.

The base deliberately stops short of enforcing every rule the conventions state, as the specifics may vary per repo; its `linter` comment says which. A repo that wants the stricter rules configures them itself.

**Validating it here.**

```bash
pnpm install
pnpm check      # pnpm check:fix to apply
```

**Sync it alongside `typescript.md`.** The sync deletes `conventions/` before copying, so a repo that lists `typescript.md` but forgets `biome.base.jsonc` gets a `biome.jsonc` pointing at a file that no longer exists. The failure is loud, but avoidable.

### Notes

- **Permissions stay in the caller.** A called workflow cannot widen its own permissions, so `contents: write` and `pull-requests: write` have to be declared by each consumer.
- **Triggers stay in the caller** too, so cron frequency is a per-repo choice.
- `peter-evans/create-pull-request` force-pushes its branch on every run, so don't stack manual commits on an open sync PR — the next run discards them. This only applies to the pull request path; a dispatch from a non-default branch commits to that branch and force-pushes nothing.
- **The default branch is read from the event payload**, not hardcoded, so a repo whose default is not `main` behaves the same. The run fails rather than guessing if the payload has no `default_branch`.
- Scheduled workflows are disabled after 60 days of repository inactivity; `workflow_dispatch` is the manual recovery.

## Applying conventions with Claude

A sync PR only copies the rules. With `apply-with-claude: true`, a second job then has Claude bring the code into line with them, on the same pull request, whenever the sync opens or updates the PR. Claude installs the repo's dependencies from its own CLAUDE.md, README, or CI workflows, then fixes the code against every convention in one pass — the rules the sync added or changed, and older ones the code has drifted from — and pushes a single `refactor: apply conventions` commit once the repo's format and check scripts pass.

### Setup, per consuming repo

1. Install the [Claude GitHub App](https://github.com/apps/claude) on the repo. Installing it for all repositories on the account covers new repos too. Claude pushes with the app's token, which is scoped to the one repo the run is in.
2. Add a repository secret under **Settings → Secrets and variables → Actions**: `ANTHROPIC_API_KEY` from console.anthropic.com, or `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token` to bill a Pro/Max subscription.
3. In `sync-conventions.yml`, grant `id-token: write`, set `apply-with-claude: true`, and add `secrets: inherit`, as in the example above.

The key is stored in each repo rather than once here on purpose. Running Claude centrally would need a token here that can push to every consuming repo; per-repo, each run can only touch its own repo.

### Notes

- **The job inherits the caller's permissions.** It declares none itself, because asking for `id-token: write` would fail validation for callers that haven't granted it, whether they opted in or not.
- **CI runs on the PR once Claude pushes.** The sync's own push uses `GITHUB_TOKEN`, which starts no workflows; a push with the app's token does. If Claude finds nothing to change, CI doesn't run on the sync PR.
- **A newer sync discards Claude's commits** along with the rest of the branch, then Claude runs again against the new sync commit.
- **Claude's shell is limited to JavaScript and Python tooling.** Besides file edits and a handful of `git` commands, it may run only `corepack`, `npm`, `npx`, `pnpm`, and `yarn`, and `python`, `pip`, `uv`, `ruff`, `pyright`, `pytest`, and `lint-imports`. A repo on another stack needs its package manager added to the job's `--allowedTools` before Claude can install its dependencies.
- **Only the pull request path runs Claude.** A dispatch from a non-default branch commits the sync to that branch and stops there.

## PyPI release actions

Three composite actions for repos that publish to PyPI, so their release workflows share the steps rather than copies that drift:

- [`pypi-build`](.github/actions/pypi-build/action.yml) builds the sdist and wheel with [`hynek/build-and-inspect-python-package`](https://github.com/hynek/build-and-inspect-python-package), which checks the wheel's contents and the README PyPI will render, and uploads them as an artifact. It then checks the release's tag is `v` + their version. It outputs `version` and `artifact-name`.
- [`release-notes-from-changelog`](.github/actions/release-notes-from-changelog/action.yml) sets a release's notes to its version's section of `CHANGELOG.md`, replacing any written on the release. Nothing in it is specific to Python.
- [`sync-release-notes`](.github/actions/sync-release-notes/action.yml) rewrites every release's notes as its version's section of `CHANGELOG.md`, for after past entries are reworded, since a release's notes don't follow later edits to its section. A release whose version has no section keeps its notes. It takes `dry-run` to only print the new notes, and `changelog` for a changelog somewhere other than the root. It needs only the runner's own Python, so nothing in it is specific to Python repos either.

The publish step itself stays in each repo's own `release.yml`. PyPI's trusted publishing matches the workflow file that runs `pypa/gh-action-pypi-publish`, and doesn't support running it from a reusable workflow, so it can't be shared the way the sync is.

A repo's `release.yml`, with the build in its own job so the publish token never reaches the build:

```yaml
name: Release

on:
  release:
    types: [published]

jobs:
  build:
    name: Build
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.build.outputs.version }}
      artifact-name: ${{ steps.build.outputs.artifact-name }}
    steps:
      - uses: actions/checkout@v7
      - id: build
        uses: bvandrc/bvandrc-conventions/.github/actions/pypi-build@main

  publish:
    name: Publish
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: pypi
      url: https://pypi.org/project/<package>/
    permissions:
      contents: write # to fill in the release's notes and attach the distributions to it
      id-token: write # for PyPI's trusted publishing
    steps:
      - uses: actions/checkout@v7 # for CHANGELOG.md
      - uses: bvandrc/bvandrc-conventions/.github/actions/release-notes-from-changelog@main
        with:
          version: ${{ needs.build.outputs.version }}
      - uses: actions/download-artifact@v8
        with:
          name: ${{ needs.build.outputs.artifact-name }}
          path: dist/
      - uses: pypa/gh-action-pypi-publish@release/v1
      - name: Attach the distributions to the release
        env:
          GH_TOKEN: ${{ github.token }}
          TAG: ${{ github.event.release.tag_name }}
        run: gh release upload "$TAG" dist/* --repo "$GITHUB_REPOSITORY" --clobber
```

A repo's `sync-release-notes.yml`, run by hand from the Actions tab:

```yaml
name: Sync Release Notes

on:
  workflow_dispatch:
    inputs:
      dry_run:
        description: Only print the new notes, without changing any release
        type: boolean
        default: false

permissions:
  contents: write # to edit the releases

jobs:
  sync:
    name: Sync Release Notes
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7 # for CHANGELOG.md
      - uses: bvandrc/bvandrc-conventions/.github/actions/sync-release-notes@main
        with:
          dry-run: ${{ inputs.dry_run }}
```

The actions are used from `main`, as the sync workflow is, so a merged change reaches each repo's next release. `.github/workflows/check.yml` builds [an example package](test/pypi-package) with `pypi-build` on every pull request, including with a tag that doesn't match, and checks `sync-release-notes` reads its changelog, so a broken change fails here first.
