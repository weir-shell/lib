# Contributing a module

A library module is a file a stranger will vendor by name and trust
by reading. The bar below is what `tools/test.weir` and weir itself
enforce, stated here so an author never discovers it at a user's
`add`.

## The module bar

- **An entry file, `modules/<name>.weir`**, starting with
  `module` (or `module Name`). A module is declarations only — a
  command or a bare expression at import is refused by weir, so this
  is stated, not policed. Most modules are this one file.
- **Parts, when one file is not enough, live in `modules/<name>/`.**
  The entry imports them relatively (`import "./<name>/parse.weir" as
  Parse`), and a part may import files beside or below itself. `weir
  add module <name>` vendors the entry and its parts together, at the
  same commit, into `.weir/modules/<name>/`. Parts follow the same
  rules as the entry: signatures, docs, `weir check` and `weir fmt
  --check` clean.
- **No other import.** Not `weir:`, not another module, not a path
  that climbs with `..`. Two modules that share code would each vendor
  their own copy of it, at whatever commit each was added, and the
  library has no way to reconcile versions — that waits for weir's
  manifest/MVS design (dev/plans/DESIGN-external-contracts.md in the
  weir repo, "customer three"). The runner checks every `import` line,
  so the refusal is here, not at the user's `add`.
- **Exports are signatures.** `let name : <ty>` on its own line, then
  the implementation as a plain `let name … = …`. Anything unsigned is
  private to the module. Every signature carries a `///` doc on the
  line above it — the signature is the doc's one home (hover and
  completion read it there).
- **`let pure` where the body allows it**, so hover shows the
  `(pure)` badge. Effects where needed are fine — weir is
  effect-normal — and `weir check --can <name>.weir` shows them; that
  report is the review surface for a PR.
- **A name weir can vendor bare.** The derived alias (the name
  capitalised) must not be a builtin module: `retry`, `graph`, `tree`,
  `poll`, `log`, `seq`, `str`, `args`, `bytes`, `color`, `dir`,
  `diff`, `duration`, `env`, `file`, `float`, `frontier`, `http`, `instant`,
  `json`, `map`, `net`, `option`, `path`, `plan`, `proc`, `result`,
  `secret`, `self`, `server`, `size`, `table`, `term`, `uuid`, `yaml`
  are taken — weir refuses the bare add with "derives the alias
  '…', a builtin module". The name is also the file and the import
  alias, so it is a letter followed by letters, digits or `_` (no
  hyphen, no dot). The list is checked because a future builtin could
  take a name the library already uses; the long spelling would still
  work, but the bare one would not.
- **A test: `tests/<name>.test.weir`, or several `*.test.weir` files
  under `tests/<name>/`.** The `.test.weir` name is what `weir test`
  runs; any other file under `tests/` is a fixture. A test imports the entry
  (`import "../modules/<name>.weir" as X`, one more `../` from the
  directory), asserts with `fail`, and exits 0 on green. Every file
  must be `weir check` clean and `weir fmt --check` clean.
- **The PR adds a row to README's table** (`name | since | what`),
  with `since` the tag that will carry it (`<name>/v0.1.0`).

## Releasing a module

A release is a tag `<name>/v<semver>` on the commit that changes
`modules/<name>.weir` or its parts: `semver/v0.1.0`, then `semver/v0.1.1` for a
fix, `semver/v0.2.0` for a shape change. A tag names one module —
a commit touching two modules gets two tags — and there is never a
repo-wide tag: `weir add module <name>` picks the highest stable
`<name>/v*` tag, so a tag without the module prefix is invisible to
it. CI checks a pushed tag (`tools/tag-check.weir`): the shape, and
that `modules/<name>.weir` exists at that commit.

```text
git tag semver/v0.1.1
git push origin semver/v0.1.1
```

## Running the checks

```text
weir tools/test.weir
```

The runner uses the weir on `PATH` (CI installs the current release),
runs `weir check` and `weir fmt --check` on every module, part and
test, rejects an import that leaves the module, a module without a
test, and a test or a parts directory without its module, then runs
each test. It prints one line per
check and fails with the red count. `weir test` alone runs just the
tests, which is the quick loop while writing a module. `weir tools/tag-check.weir --tag
semver/v0.1.1` checks a release tag before it is pushed.
