# Agent Instructions

Ribbon Bar is an Obsidian plugin (TypeScript + Svelte 5, bundled with esbuild, tested with Vitest) that docks an Office-style, multi-tab editing ribbon above Markdown notes. It is desktop-only and makes no network requests.

## Branches, commits and pull requests

- The default branch is `master` (not `main`). Open pull requests against `master`.
- Do all work on a feature branch, never directly on `master`.
- Use [Conventional Commits](https://www.conventionalcommits.org/) prefixes in commit messages and PR titles, matching the existing history: `feat:`, `fix:`, `chore:`, `docs:`, `ci:`, `refactor:`, `test:`. Use `chore(deps)` / `chore(deps-dev)` for dependency changes.
- End every PR description with one line on the threat model: `Threat model: no impact` or `Threat model: updated (IDs)`. See [Security](#security-sensitive-changes).
- Every PR includes the version bump described below, unless it only touches installation scripts or CI pipeline definitions.

## Versioning

This plugin follows [Semantic Versioning](https://semver.org/). Every pull request that changes the plugin must bump the version, with two exceptions:

- Changes that only touch installation scripts (`scripts/install.*`, `scripts/uninstall.*`).
- Changes that only touch CI pipeline definitions (`.github/workflows/`).

Documentation-only changes, source changes, test changes, style changes, and dependency changes all require a bump.

### Choosing the bump level

| Level | When to use | Examples |
| --- | --- | --- |
| **major** | Major releases, especially backwards-incompatible changes. | Removing or renaming a setting without migration, changing the shape of stored settings in `data.json`, raising `minAppVersion` in a way that drops support for older Obsidian versions. |
| **minor** | New features or functionality changes. | A new ribbon command, tab or setting, a change to how an existing command behaves (for example, what it does with an empty selection). |
| **patch** | Dependency upgrades, and bug fixes that do not change behavior. | Bumping `svelte`, fixing a crash or rendering glitch, refactors with no user-visible change, documentation-only changes. |

If a PR mixes kinds of change, use the highest level that applies. When unsure between two levels, pick the higher one. Say which level you chose, and why, in the PR description.

### Files that carry the version

The version lives in four files, and they must always agree:

- `package.json`
- `package-lock.json` (both the top-level `version` and `packages[""].version`)
- `manifest.json` (this is what Obsidian reads, and what the release workflow publishes)
- `versions.json` (maps plugin version to minimum Obsidian version; `version-bump.mjs` only adds an entry when `minAppVersion` is not already listed)

Do not edit these by hand. Use the steps below so they stay in sync.

### Procedure

1. Decide the level (`major`, `minor` or `patch`) using the table above.
2. Run the three steps from the repository root:

   ```bash
   npm version <major|minor|patch> --no-git-tag-version
   node version-bump.mjs
   npm install
   ```

   `npm version` updates `package.json`, `version-bump.mjs` copies the new version into `manifest.json` and `versions.json`, and `npm install` syncs `package-lock.json`.

   `npm run release -- <major|minor|patch>` (`scripts/release.sh`) runs the same steps and then creates a commit itself. Prefer the manual steps above when the commit message must follow other conventions (for example, attribution lines), or when the version bump should be part of an existing commit.
3. Check `git diff`: only version lines should change in `package.json`, `package-lock.json` and `manifest.json`, plus at most one new line in `versions.json`. If `npm install` changed dependency versions, revert those changes.

   CI and the release workflow use the Node version pinned in `.nvmrc` (24, which ships npm 11). If your local npm differs and the lockfile diff shows changes that are not version lines, run the install with npm 11 instead (`npx -y npm@11 install`), or restore `package-lock.json` from `master` and edit only its two version lines.
4. Commit the bump on the PR branch, either in the feature commit or as a separate `chore: update version to X.Y.Z` commit.
5. Do not create git tags or GitHub releases by hand.

### Dependabot pull requests

Dependabot opens weekly npm and GitHub Actions upgrade PRs (`.github/dependabot.yml`). Do not merge them unbumped and follow up with a separate "update version" PR or commit afterwards. The version bump belongs on the Dependabot PR's own branch, so the upgrade and its release go out together.

- **npm dependency upgrades** (`package.json` / `package-lock.json`, including dev dependencies) are a **patch** bump, per the rules above. Add the bump to the Dependabot branch before the PR is merged.
- **GitHub Actions upgrades** only change `.github/workflows/`, which is exempt from versioning. Do not bump them.
- If an upgrade changes the plugin's behavior (for example, a new major version of `svelte` alters how components render, or `markdown-table` formats tables differently), treat it as the level that behavior change deserves (usually **minor**) rather than patch, and say why in the PR.

To add the bump to a Dependabot PR:

1. Check out the Dependabot branch (`dependabot/npm_and_yarn/...`) and make sure it is up to date with `master` by **merging** `master` into it. Never rebase, amend or force-push it.
2. Run the [procedure](#procedure) above with `patch`. `npm install` must not change any dependency versions beyond what Dependabot already changed; if it does, revert that part of the diff.
3. Commit with `chore: update version to X.Y.Z` and push to the same branch. Pushing to a Dependabot branch makes Dependabot stop updating it itself; if it later needs a refresh, merge `master` in manually, or comment `@dependabot recreate` and redo the bump on the new branch.
4. Recent PRs have been squash-merged (linear history, titles ending in `(#NN)`), so the extra commit collapses into the single `chore(deps...)` commit on `master`. Make sure the squashed commit title still describes the dependency change, not the bump.

Several Dependabot PRs open at the same time will conflict on the version lines in `package.json`, `package-lock.json` and `manifest.json` as each one merges. When that happens, merge `master` into the branch, resolve the conflict by taking `master`'s version, and re-run the procedure so the bump is applied on top of the newest version. Never hand-pick a version number to resolve it.

### Releases

The `Release` workflow (`.github/workflows/release.yml`) runs when `manifest.json` changes on `master`. It builds the plugin and creates a GitHub release named after the `manifest.json` version (attaching `main.js`, `manifest.json` and `styles.css`), skipping the step if that release already exists. Merging a PR with a version bump therefore publishes a release, so make sure the bump is correct before merge, and bump once per PR rather than once per commit.

## Handling Dependabot pull requests

Agents asked to process Dependabot PRs have the autonomy to **merge them without asking for further approval** once every condition below is met. Human supervision is only needed when a change is backwards incompatible or needs a human-driven decision; see [When to stop and ask](#when-to-stop-and-ask).

### Conditions for merging on your own

Merge a Dependabot PR (squash, as for every PR here) only when **all** of these are true:

1. The upgrade is backwards compatible and needs no decision from a person (see below).
2. The version bump is on the PR's own branch (see [Dependabot pull requests](#dependabot-pull-requests) under Versioning). GitHub Actions upgrades that only touch `.github/workflows/` are exempt.
3. The checks in [Checks before pushing](#checks-before-pushing) pass locally from a clean install (`rm -rf node_modules && npm ci`).
4. **Every** CI check is green on the PR's current head commit: `Typecheck`, `Test` and `Build`, plus both CodeQL analyses (`Analyze (javascript-typescript)` and `Analyze (actions)`). Never merge on pending or red checks, and never skip, disable or loosen a test or type check to get green.
5. The PR is mergeable (no conflicts) and has no unresolved review comments.

### Working through several PRs

- Take them **one at a time**, lowest risk first (patch and minor dev dependencies, then runtime dependencies, then anything larger). Every merge changes `master` and its version, so the next PR needs `master` merged into it and a fresh bump (the next patch version) on top. Do not open several in parallel.
- For each PR: check out its Dependabot branch, merge `origin/master` into it (never rebase, amend or force-push), run `npm ci`, apply the patch bump, run the local checks, commit `chore: update version to X.Y.Z`, push to the same branch, wait for CI, then merge.
- Squash-merge with a title that describes the dependency change, ending in the PR number, for example `chore(deps-dev): bump vitest from 5.1.0 to 5.1.1 (#50)`. Do not use the version bump as the title.
- Each merge changes `manifest.json` on `master`, so the Release workflow publishes a release per merged PR. That is expected.
- Afterwards, report what was merged (and anything that was not, with the reason).

### Things that go wrong, and what to do

- **Dependabot rewrote its branch.** When `master` moves, Dependabot rebases and force-pushes its branch, so your push is rejected as non-fast-forward. Do not force-push, and do not merge the old history. Fetch the branch, reset your local copy of it to the new remote branch (your unpushed commits are the only thing you discard), and re-apply the version bump and any extra changes on top.
- **Packages that must move together.** Some packages are pinned to each other: `vitest` and `@vitest/coverage-v8` must have identical versions, and `svelte`, `@sveltejs/vite-plugin-svelte`, `vite` and `esbuild-svelte` constrain each other through peer dependencies. When `npm ci` fails with an `ERESOLVE` peer dependency conflict, bump the partner in the same PR rather than leaving CI red. A version-locked pair moving together is not a reason to stop.
- **npm crashes or rewrites the lockfile unexpectedly.** Use the Node version from `.nvmrc` (npm 11), or run the install with `npx -y npm@11 install`, starting from `master`'s `package.json` and `package-lock.json` if Dependabot's lockfile is inconsistent, then confirm with a clean `npm ci`. Do not delete the lockfile and regenerate it from scratch, which drifts unrelated packages.
- **Lockfile noise.** Dependabot's lockfile can differ from `master`'s in ways that are not version changes. That is fine. Do compare which packages changed versions: only the upgraded package, its version-locked partners and their own transitive dependencies should move.
- **Red CI that is not the upgrade's fault.** Show it is red on `master` too, or fix the root cause. Re-run a job at most once. Do not merge around it.

### When to stop and ask

Leave the PR open and ask the repository owner when any of these apply:

- **Backwards incompatible.** A major version upgrade that has breaking changes, an upgrade that needs source or configuration changes to keep the plugin working or behaving the same, an upgrade that changes what users see or what is stored (for example, how tables are formatted, or the YAML a Bases edit writes back), or one that would raise `minAppVersion` or drop support for an Obsidian version the plugin still supports (for example, a new `obsidian` typings release that needs APIs newer than `minAppVersion`).
- **A human decision is needed.** More than one reasonable way to resolve a conflict, a dependency that is deprecated, abandoned or has changed owner, a license change, or a choice between upgrading and pinning or replacing a package.
- **Security-sensitive.** Anything covered by [Security-sensitive changes](#security-sensitive-changes), including a new dependency with install scripts or native code, a dependency bundled into `main.js` that parses or generates note content (`markdown-table`, `yaml`) or touches the DOM, and any change to `.github/workflows/`, `esbuild.config.mjs`, `.github/dependabot.yml` or `scripts/` beyond the upgrade itself.
- **You cannot get it green** without changing behavior, tests or configuration in a way you are not sure is right.

Say what you found and what the options are. Do not merge in the meantime.

## Checks before pushing

CI (`.github/workflows/ci.yml`) runs three jobs on every PR, and all must pass: `Typecheck`, `Test` and `Build`. GitHub's CodeQL code scanning also runs two analyses on each PR (`Analyze (javascript-typescript)` and `Analyze (actions)`); they are not defined in `.github/workflows/`, so they can't be run locally, but they must be green too. Run the three jobs locally first (`npm ci` or `npm install` if `node_modules/` is missing):

```bash
npm run typecheck
npm test
npm run build
```

There is no linter. `npm run build` type-checks and then bundles with esbuild, and `npm run test:coverage` produces a coverage report if you want one. Do not commit build output (`main.js`) or `coverage/`.

Dates are handled in the frontmatter property code (`src/ribbon/commands/actions/frontmatter.ts`, `propertyEntry.ts`), and CI only runs the tests in the runner's default timezone. When a change touches dates, times, or anything derived from `new Date()`, also run the tests in a couple of other zones:

```bash
TZ=America/Los_Angeles npm test
TZ=Pacific/Auckland npm test
```

## Project layout and conventions

- `src/main.ts` is the plugin entry point; `src/settings.ts` and `src/settings-tab.ts` hold settings; `src/plugin-contract.ts` is the interface the rest of the code sees instead of the plugin class.
- `src/ribbon/RibbonManager.ts` and `src/ribbon/injectionPoint.ts` attach a ribbon to each Markdown pane. The UI itself is Svelte 5 components in `src/ribbon/components/`.
- Every ribbon command is declared once, as a `CommandEntry` in `src/ribbon/commands/definitions/<tab>.ts`, and collected by `src/ribbon/commands/registry.ts`. The command-palette and hotkey commands are derived from the same registry (`paletteCommands.ts`), so never register a ribbon command separately. A new tab needs a `TabId` in `types.ts`, an entry in `TABS`, and its definitions spread into `COMMAND_REGISTRY`.
- Editing logic lives in `src/ribbon/commands/actions/`. Keep the text transforms pure functions over `EditorLike` (see `actions/types.ts`) so they can be tested against the mock editor; dialogs go in `*Modal.ts` files and are loaded lazily through `modalLoaders.ts`.
- Obsidian Bases support is in `src/ribbon/bases/` (model, YAML handling, operations) with its dialogs in `bases/ui/`.
- Tests live under `tests/`, mirroring `src/`. `obsidian` ships types only, so Vitest aliases it to the stand-in in `tests/support/obsidian.ts`; use `tests/support/mockEditor.ts` for editor logic, and put `// @vitest-environment jsdom` at the top of tests that mount Svelte components or modals. Tests must use fake vault data.
- Style with Obsidian's CSS variables in `styles.css` so the ribbon follows the user's theme.
- Commands that need an editor must tolerate Reading view and a missing editor; the ribbon disables its buttons there.

## Documentation to keep in sync

Update the docs in the same PR as the code change:

- `docs/security/threat-model.md`: update it when the change matches the table in section 1.2 ("When you must update it"): new DOM/HTML sinks, network requests, file-system capabilities, text transforms or regexes over note content, persisted data, launch/open capabilities, string interpolation into YAML, Markdown or HTML, workflow or build changes, new bundled dependencies, and so on.
- `README.md`: update the feature list, the per-tab command lists, the hotkey and command palette notes and the settings table when user-facing behavior, commands or settings change, and the development notes when scripts or tooling change.
- `SECURITY.md`: update it if the supported-versions policy, the reporting channel, or the scope changes.
- `docs/superpowers/specs/` and `docs/superpowers/plans/` are a dated historical record of past designs. Do not edit them to match current code.

## Security-sensitive changes

- Never open a public issue, PR, comment or commit message that describes a suspected vulnerability. Follow `SECURITY.md`: report it privately through GitHub's "Report a vulnerability" form.
- Read `docs/security/threat-model.md` before changing anything that touches file writes, HTML or YAML generation, regular expressions or other scans over note content, settings, dependencies, or the release pipeline. The plugin runs with the same privileges as Obsidian itself.
- Treat these as needing explicit human review, and call them out in the PR description:
  - any new outbound network request or host (the plugin makes none today), `requestUrl`, `fetch`, or prefetching of images or links;
  - new file-system capability: `vault.create/modify/process/rename/delete`, `adapter.*`, `fs`, native file dialogs, and changes to Save As, Open File or Export HTML, whose paths and contents come from notes or free text;
  - rendering or writing markup: `innerHTML`, `{@html}`, `insertAdjacentHTML`, or copying rendered DOM into an exported file;
  - new interpolation of user or note text into YAML (frontmatter, Bases), Markdown syntax, `style=` attributes or HTML;
  - new or changed text transforms, regular expressions or parsers over note content, which risk super-linear running time on hostile notes;
  - new data written through `saveData`, new keys in `data.json`, or new files in the vault, and anything that trusts settings read from disk without validating them;
  - launching commands or external programs: `executeCommandById`, `window.open`, `shell.openExternal`, URL or protocol handlers;
  - adding mobile support (`isDesktopOnly` to false) or using Node or Electron APIs;
  - changes to `.github/workflows/`, `.github/dependabot.yml`, `esbuild.config.mjs` or `scripts/`, and new dependencies or upgrades that add install scripts or native code.
- Never commit secrets, tokens or real account data, and use fake vault content in tests.
- Do not relax a control listed in section 6 of the threat model without recording it in sections 6 and 7 of that document. After a change that matches the section 1.2 table, the PoC registry (section 9) is re-run against the new commit and a row is appended to the review log (section 11).
