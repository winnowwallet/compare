# Winnow compare

A reproducible comparison of open-source iPhone Bitcoin wallets, published at
**https://compare.winnowwallet.com/**.

It measures [Winnow](https://github.com/winnowwallet/winnow-lean), the Lean 4 app, beside seven other open-source iPhone
wallets (BlueWallet, Blockstream Green, Muun, Phoenix, Bitkit, Blixt and Zeus), looking only at
their Bitcoin wallet and not at Lightning: features, lines of code, languages, cyclomatic
complexity and CRAP, machine-checked proofs, third-party dependencies, prebuilt binaries, vendored code and patched
dependencies. Every project is pinned to an exact commit, and every number on the site comes out of
`./build`.

It is measured again every day. The Daily workflow moves each pin to what the wallet ships that
day, rebuilds, and records a snapshot in `data/history.json` whenever anything moved; the page
charts each wallet's lines, packages and complex functions over time.

## Reproduce

Needs Python 3.11+, Node, Go and Cargo, and network access to GitHub, crates.io, the Go module
proxy and Maven Central.

Run it on Linux, as CI does: `cargo tree --target aarch64-apple-ios` still resolves proc-macro
dependencies for the machine it runs on, so on a Mac a few Rust crates (`linux-raw-sys`) drop out.

```sh
npm ci                                # pins cloc 2.06
python3 -m pip install -r requirements.txt  # pins the tree-sitter grammars
./build                               # fetch, measure, check citations, render
git diff                              # empty when the measurement reproduces
```

`./build test|fetch|measure|evidence|render` runs one step; `test` checks the counting rules against
hand-counted cases in `tests/`. The Reproduce workflow runs the whole build
on every pull request and fails if anything it produces differs from what is committed.

## What is measured, and how

| Measure | Tool | Rule |
| --- | --- | --- |
| Lines of code | [cloc](https://github.com/AlDanial/cloc) 2.06 | Non-blank, non-comment lines in programming languages, for code that builds into the iPhone app. For Lean that is read from the imports: a wallet's `lean.roots` and everything they import, without `theorem`, `lemma` and `example` commands. Characters are counted with comments and whitespace removed, so dense code is not rewarded. |
| Complexity | [tree-sitter](https://tree-sitter.github.io/) grammars | Cyclomatic complexity per function: 1 plus each `if`/`guard`, loop, non-default `case`/`when`/`match` arm, `catch`, ternary, `&&`, `\|\|`, `??` and elvis. Closures and nested functions count toward the function that contains them. Lean has no usable grammar (the packaged one leaves most of Winnow in error nodes), so `tools/lean.py` applies the same rule to Lean's tokens: `def`/`instance`/`abbrev`/`opaque` are functions, each non-wildcard `match` or `fun` arm counts. |
| Proofs | `tools/lean.py` | `theorem`, `lemma` and `example` commands, and the Lean modules the proofs import that the app does not (the specification they are proved against, the gates that list them), from a wallet's `lean.proofs` roots. Lean erases proofs when it compiles and the app never imports the rest, so they are counted on their own: not in the line count, and not functions. |
| Tests | `tools/tests.py` | Test code in the wallet's own repositories (not its engines'), counted with the same cloc rules: files in test folders (`tests`, `__tests__`, `e2e`, `fuzz`, `…Tests` targets, Kotlin test source sets) or with test names (`*Tests.swift`, `*.test.ts`, `_test.go`, `…Test.lean`), less other platforms' tests, vendored and generated files. Tests named otherwise are listed in `sources.json` (`tests`). It is how much testing was written, not coverage. |
| CRAP | from complexity | `CRAP = CC² × (1 − coverage)³ + CC`. Coverage needs each project's tests run with instrumentation (on a Mac for the Swift apps) and is not measured, so the site reports the floor CRAP cannot go below: CC. |
| Dependencies | the apps' own lockfiles | SwiftPM and CocoaPods lockfiles; Lake's `lake-manifest.json` (git packages, less the engine); npm production closures from package-lock.json, yarn and bun lockfiles; Kotlin libraries resolved for `ios_arm64` from Maven Central metadata; Rust crates from `cargo tree --target aarch64-apple-ios`; Go modules from `go list -deps` for iOS. |
| Vendored code | `tools/vendored.py` | Third-party packages committed into an app's repository (including a committed CocoaPods `Pods/`), counted by source (or by published build output when only that was copied), plus committed binaries and dependency patches. |
| Features | reviewed by hand | Each cell in `features/` cites the code that establishes it, at the revision in `reviewed.json`. `./build evidence` fails if a citation does not resolve there, and writes `data/drift.json`: which cited passages have changed in the code measured since. |

Excluded everywhere: tests, Android/desktop/web code, build tooling, files marked as generated
(protobuf, sqlc, UniFFI bindings) and vendored code. Rust test modules inside source files are
removed before counting.

The totals and the complexity are the wallet's own code: its `app` part and, where its repository
holds one, its own `bitcoin` library (Winnow's Lean/Winnow and Lean/Secp, Muun's libwallet). An `engine` part is a
separate project the app embeds (lightning-kmp, LDK Node with rust-lightning, LND, gdk, and the
LeanNative framework Winnow runs on). It is
counted at the version the app pins and shown beside the totals, but is in none of them. A wallet can
leave paths out on purpose with `skip` in `sources.json`.

## Layout

```
sources.json        every project, how its pin is found, its exact commit, what counts as app and
                    engine, dependency inputs
reviewed.json       the revision each hand-reviewed fact was checked against, and when
wallets.json        hand-reviewed profile facts (engine, chain data, who else must sign…) with citations
features/           rows.json defines every feature row and what yes/partial/no mean; one file per
                    wallet holds its cells, each with code citations
locks/              a Cargo.lock for a pinned source that does not commit one, and the go.mod of a Go
                    module that was deleted upstream
tools/              update, fetch, loc, complexity, deps, vendored, history, evidence, render
tests/              hand-counted cases that pin the counting rules, and the pin and review rules
page/template.html  the page; placeholders are filled by tools/render.py
data/               measurements, history.json and drift.json (generated, committed)
site/               the published site (generated, committed); site/data.json has everything
```

## How pins move

`./build update` (run by the Daily workflow, never by a plain `./build`) resolves every source in
`sources.json` from its `track` rule and rewrites `rev`, `label`, `version` and `date`:

| Source | Follows |
| --- | --- |
| BlueWallet, Green, Muun, Bitkit, Blixt, Zeus | the head of their default branch |
| Winnow | its latest `v*` release tag of winnowwallet/winnow-lean |
| LeanNative | the `leannative` commit in Winnow's `LeanApp/lake-manifest.json` |
| Phoenix | its latest `ios-v*` release tag: its default branch was configured for testnet when we checked, and a release is what ships |
| gdk | the `TAGNAME` in Green's `tools/fetch_gdk_binaries.sh` |
| lightning-kmp | `lightningkmp` in Phoenix's `gradle/libs.versions.toml`; the Kotlin libraries use the same catalog |
| Synonym's LDK Node, bitkit-core, Paykit, VSS client | Bitkit's `Package.resolved` |
| rust-lightning | the `lightning` version in LDK Node's Cargo.lock |
| Blixt's LND | Blixt's `bun.lock` → react-native-turbo-lnd's `lnd-source.properties` → that fork and commit |
| Zeus's LND, LDK Node, Cashu CDK | Zeus's `fetch-libraries-versions.json` |

A source that commits no Cargo.lock gets one from `cargo generate-lockfile` when its revision
changes, saved in `locks/` so the measurement stays reproducible. When anything
moved, `snapshot` becomes the day's date and `./build` adds that day's row to `data/history.json`.

What the Daily workflow cannot decide is left to fail loudly: a counted path that no longer
exists, a declared version with no matching tag, a citation that no longer resolves, or a sentence
on the page whose wording the new numbers contradict (`claims()` in `tools/render.py`). A failed
run publishes nothing; fix the config or the wording and run it again from the Actions tab.

## Re-reviewing features

Feature cells and profile facts stay pinned to the revision they were checked against, so their
links never drift. The page says how many cited passages have changed since, and lists them.
To review again:

```sh
python3 tools/evidence.py --adopt winnow   # or several sources, or none for all
```

That moves the named sources in `reviewed.json` to today's pins, follows citations whose code only
moved within its file, and lists the ones to check by hand. Fix those cells and citations, then
`./build evidence render`. A wallet's cells are judged against `features/rows.json`: what the iPhone
app lets a person do, shown by code, never what a library underneath could do.

## Deploying

`.github/workflows/site.yml` and `wrangler.jsonc` deploy `site/` as a Cloudflare Worker with static
assets on every push to main that changes the site, as the [census](https://github.com/winnowwallet/census)
does. `.github/workflows/daily.yml` runs at 06:17 UTC, commits the day's snapshot to main when
anything moved, and calls the Site workflow to deploy it (pushes made with the workflow token do not
start other workflows). The Worker's custom domain, compare.winnowwallet.com, gets its DNS record and certificate from
Cloudflare on deploy. Needs the `CF_API_TOKEN` (Edit Cloudflare Workers, plus Zone → DNS → Edit on
winnowwallet.com) and `CF_ACCOUNT_ID` repository secrets.

## License

MIT. The measured projects keep their own licenses; this repository contains none of their code.
