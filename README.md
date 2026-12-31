# lib

The official weir module library: modules the weir project maintains,
written in weir, tested and tagged.

## What this is

A module here is vendored into a project by its bare name:

```text
weir module add semver
```

That picks the module's latest release and is the same as
`weir module add github.com/weir-shell/lib//modules/semver.weir@semver/v0.1.0 --as semver`
— the short spelling is sugar; weir expands it and does what `add
module` always does. The module lands in `.weir/modules/semver.weir`,
the lock (`.weir/lock.json`) records the raw URL at the full commit
sha, and the script imports it. A module with parts
(`modules/<name>.weir` plus files under `modules/<name>/`) lands whole
in `.weir/modules/<name>/`; the import is the same:

```text
import "weir:semver" as Semver
```

`weir lock verify` and `weir lock restore` treat it like any other vendored
module. `--as` renames it (`weir module add semver --as sv`), and
`weir module add semver@v0.1.0` pins one release.

This is not a package manager. There is no registry, no dependency
resolution and no version ranges — a module is a file you review, pin
by sha, and update on purpose.

## The modules

| name | since | what |
|---|---|---|
| assert | assert/v0.1.0 | weir ≥ v0.0.117. Assertions that raise when they do not hold: `equal` (a diff of every difference, sequences included), `that`, `raises`. No runner needed, so they also guard a plain script |
| ci | ci/v0.1.0 | weir ≥ v0.0.121. One CI surface for a script, whichever CI runs it: `provider`, `isCi`, `context`, `isDebug` and `adoptDebug` (the CI's debug mode as the script's log level), `error`/`warning`/`notice` and their `…At` forms, `group`, `output`, `summary`, `mask`, `annotateTests`. GitHub Actions and GitLab CI are known; on a laptop every member prints plainly or does nothing. Where a CI cannot do what was asked, the member says so in its doc: `mask` raises on a CI that cannot hide a value while the job runs |
| github | github/v0.1.0 | weir ≥ v0.0.121. GitHub Actions from a script: `error`/`warning`/`notice` annotations and their `…At` forms on a file line (a `try located` failure's place fits as it is), `group`, `output`, `exportEnv`, `addPath`, `summary`, `mask`, `context`, and `annotateTests`, which turns `weir test --json` into annotations. Every member also works outside Actions, printing plainly or doing nothing |
| semver | semver/v0.1.0 | weir ≥ v0.0.121. Semantic Versioning 2.0.0: `parse`/`tryParse`, `toString`, `isPrerelease`, `core`, `bumpMajor`/`bumpMinor`/`bumpPatch`; `[<Ord n>]` on the key — `Seq.sort`, `<`, `min`/`max` follow the spec's precedence, build metadata rides the record unnumbered |
| test | test/v0.1.0 | weir ≥ v0.0.117. Named cases for a test script: `case` names a test without running it, `run` runs them at the end of the file. A failing case carries the line of the test that failed; under `weir test` each case is reported through `WEIR_TEST_REPORT`, and `--only` selects cases by name. Pair it with `assert` |

## Versions

Each module is versioned on its own: a release is a tag
`<name>/v<semver>` (`semver/v0.1.0`, `yaml/v0.2.3`) on the commit
that changes `modules/<name>.weir` or its parts, and the tag is the
version. A
tag names one module; there are no repo-wide tags.

- `weir module add semver` vendors the latest stable release — the
  highest `semver/v*` tag by semver precedence, read from the repo's
  own tag list; a prerelease (`semver/v1.0.0-rc.1`) is skipped unless
  no stable release exists. weir prints which one it picked.
- `weir module add semver@v0.1.0` pins that release.
- `weir module available` lists every module here with its latest
  release, and `weir module available semver` one module's releases.
- The tag list filtered to a module is its changelog:
  [tags?q=semver/](https://github.com/weir-shell/lib/tags?q=semver/).

Under `v0.x` a module may change shape between releases; a project
moves with `weir module update` (a module added by bare name follows
the latest release) or by re-running `add` with the new tag
and reviewing the diff of the vendored file. There are no ranges and
no branch to track.

## Which weir

A module names the oldest weir it runs on in its first lines
(`#weir 0.0.117`), and `weir module available` shows it beside each
release. An older weir refuses the module at that line, so a bare
`weir module add <name>` on an old weir says which weir the latest
release needs; pick an older release from
`weir module available <name>`.

The rule for a release here:

- **When a weir release removes something a module uses, the module
  gets a new release the same day**, its `#weir` line moved to that
  weir. The older tags stay, for the older weir. A project whose
  vendored copy predates the removal sees an error inside the module
  that names it and the repair: `weir module update <name>`.
- **From weir 0.1.0**, a patch release of weir never needs a release
  here, and weir announces a removal one release ahead, so the module
  release that runs on both sides of it comes first.
- CI runs every module against the latest weir release.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for what a module must be, and
run `weir tools/test.weir` before opening a PR.
