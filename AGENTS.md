# AGENTS.md

The single source of truth for any coding agent working here. The owner's global
rules (`~/.claude/CLAUDE.md`) apply; this file states only what is this
repository's own. `CLAUDE.md` points here and holds nothing else.

## What this is

A library monorepo in the nxgt-data pattern (`nxgt-monorepo:lay-out-a-library-monorepo`):
a Bun workspace, `packages/*` published as `@softistx/*`, public on npmjs and nowhere else (owner, 2026-11-19), with changesets.
`@softistx/units` was `@nxgt/units` on npm; on 2026-11-04 the owner approved the move, and the old
`@nxgt/units` versions on npm are deprecated and get no new release.
Packages are pure domain helpers: no I/O, no database, no framework.

## Layout and shared files

`.gitignore`, `LICENSE`, `tsconfig.base.json`, `tsconfig.json`,
`scripts/tsconfig.json`, `build.ts`, `scripts/artifacts/*`,
and `scripts/workspace.ts` are copied byte for byte from
nxgt-data: a change goes to nxgt-data first. Imports carry no extension and
consumers resolve with `"moduleResolution": "bundler"`; every package README says so.

A package is public from its first commit: never `"private": true`;
`accessProblems` (`scripts/artifacts/manifest.ts`) refuses it.

## Declared divergences from nxgt-data

- No services: no Redis, Mongo, Meilisearch or SeaweedFS scripts, no cache
  steps in `ci.yml`, no `newest-peers` job, no `nxgt-versions` workflow, no
  `examples/`. CI runs on `pull_request` only; `release.yml` on `push` to `develop`
  saves the Bun cache that pull requests restore.
- Public on npmjs under `@softistx` (the move of 2026-11-04, public on npmjs since 2026-11-19): `scripts/publish.ts`, `scripts/publish/*`, `scripts/close-released-issues*`,
  the workflows and `.github/actions/setup` differ from nxgt-data. There is no `bunfig.toml`.
- `setup/action.yml` does not set `REDISMS_DISABLE_POSTINSTALL` (no Redis here).
- `biome.json` excludes `.github/workflows/publish.yml`. Temporary, until
  nxgt-core#440 (see Publishing).
- `scripts/verify-artifacts.ts` names its temp directory `nxgt-domain-verify-`.
- Bun is pinned to 1.4.4 (`packageManager` and the setup action), nxgt-data is on 1.4.3.
- `biome.json`'s `$schema` is 2.6.3, the Biome `bun.lock` resolves.
- `biome.json` also ignores `.changeset/*.md`: Biome 2.6 formats Markdown and reads the frontmatter fence as a heading, which breaks every changeset.
- No `docs/superpowers` folder.

## Rules

- **Pure and small.** No dependency, no I/O. Each export is documented in the
  package README and `docs/`; no private application name appears anywhere.
- **Typed errors**: a package throws one class with a `code` (`UnitsError`).
- **Decimal-safe numbers**: never round with `Math.round(x * 10 ** n) / 10 ** n`;
  `round` shifts the decimal point through the number's written form.
- **Green bar**: `bunx biome ci`, `bun run build` (before typecheck), `bun run typecheck`,
  `bun run test`, `bun run verify:artifacts`, and a changeset for a package change.
- Conventional Commits; one branch, one PR per slice; a worktree under
  `~/workspace/worktrees/nxgt-domain/`.

## Publishing

- **Public on npmjs and nowhere else** (owner, 2026-11-19): `publishConfig` is
  `{ "registry": "https://registry.npmjs.org", "access": "public" }` on every
  package, which `verify:artifacts` checks (`accessProblems`), and
  `.changeset/config.json` says `public`. Never npm.softistx.com or GitHub
  Packages, never two registries. There is no `bunfig.toml` and no `.npmrc`:
  everything installs from npmjs, with no token. A registry that proxies npmjs
  keeps working for consumers. There is no npm token on the laptop: publishing
  is for CI.
- **`publish.yml` is the one workflow that publishes**, with the org secret
  `NPM_TOKEN` (no `environment`, no repository secret), on `push: tags` (`v*`,
  `**@*`), `release: published` and `workflow_dispatch`, concurrency group
  `publish-<sha>`. It refuses a commit that is not an ancestor of `develop`,
  builds, runs `verify:artifacts`, then `scripts/publish.ts`, which skips a
  version already on npmjs. `save-cache: 'false'` on its `setup` uses stops the
  cache post-save from hanging. Its `close-issues` job closes the issues the
  published versions fixed. `release.yml` only opens the Version PR
  (`chore: version packages`); merging it publishes nothing.
- **A release**: merge the Version PR, then from an up-to-date `develop` run
  `bunx changeset tag && git push --follow-tags` (or
  `gh release create <pkg>@<ver> --verify-tag`); a tag pushed by
  `GITHUB_TOKEN` triggers nothing. Check each version with
  `npm view <name> version --registry https://registry.npmjs.org`.
- Before a package's first public publish, `npm pack --dry-run` must show no
  secret, no private app name and no licensed asset.
- **nxgt-core is canonical** for `scripts/publish.ts`, `scripts/publish/*`,
  `scripts/close-released-issues{,-lib,-git}.ts` (and the spec) and
  `publish.yml`: they are verbatim copies (`cmp` against nxgt-core's), last
  re-copied at abb0ef3 (nxgt-core#439). Change nxgt-core's first, then every
  copy. `close-released-issues-copy.spec.ts` is left out: it reads nxgt-core's
  `plugins/` folder, absent here. Biome skips `publish.yml` (`biome.json`
  `files.includes`). Temporary, until nxgt-core#440: Biome 2.6.3 formats YAML
  and rejects the canonical file's single-quoted `save-cache: 'false'`. Drop
  the exclusion with the re-copy that brings #440's fix.
- `PUBLISH_DRY_RUN=1` adds `--dry-run`: a dry run needs no token (it reads
  npmjs anonymously), makes no git tag and writes no `$GITHUB_OUTPUT`; a real
  run fails fast without `$NPM_TOKEN`. To redo a failed job:
  `gh run rerun <run-id> --job <job-id>`.
- Workflows run on
  `${{ fromJSON(vars.CI_RUNNER_LIBS || '"ubuntu-latest"') }}` with Node 24.
