# Fork notes

This repository is [`kele23/vivari`](https://github.com/kele23/vivari), a fork of [`maitrungduc1410/vivari`](https://github.com/maitrungduc1410/vivari) (MIT). **It carries no code of its own.** `master` tracks `upstream/master` commit for commit, apart from this file; everything the fork used to add has either been merged upstream or dropped by decision. `facilis/main` is kept as an alias of `master` while the downstream's submodule still names it (`branch = facilis/main` in the `facilis-dev/facilis` `.gitmodules`).

## Policy

- **Fork changes go upstream as PRs, or they do not exist.** A fix or a feature is either a pull request against `maitrungduc1410/vivari` or it is dropped; nothing lives here "for now". The only exception is this file.
- **Realigning is a fast-forward, never a merge.** `git fetch upstream && git checkout master && git merge --ff-only upstream/master && git push origin master`, then `git push origin master:facilis/main` for as long as the alias is needed. If `--ff-only` refuses, the fork has drifted: find the commit that is not upstream and either open a PR for it or drop it — do not merge.
- **The downstream is signalled with a GitHub issue in `facilis-dev/facilis`, never with a change to its files.** Its `vendor/vivari` submodule pins this repository; findings about the IDE are reported there, with the diagnosis and the patch in the issue body.
- **No downstream-specific code here.** Product templates, assets, probes and branding belong to the downstream product.

## What used to be fork-only, and where it went

| work | fork commits | outcome |
| --- | --- | --- |
| `node:util`'s `parseEnv` and `process.loadEnvFile` | `5637698` | merged upstream in [#91](https://github.com/maitrungduc1410/vivari/pull/91), released in v1.13.0 |
| scoped boot restore (`BootOptions.deferRestoreRoots`, `deferCacheFiles`) | `7d874a6`, `ae874b6`, `6d9b7fc` | PR [#100](https://github.com/maitrungduc1410/vivari/pull/100), open at the time of writing |
| OPFS mirror lane (`BootOptions.mirrorLane`) | `5cc0568`, `d1430cd` | PR [#101](https://github.com/maitrungduc1410/vivari/pull/101), open |
| breakpoint debugger's SSR eval seam | `2a344ff` | PR [#102](https://github.com/maitrungduc1410/vivari/pull/102), open |
| pnpm's config out of the base process environment | `6911539` | dropped: it only mattered for the npm 12.2.1 pin, which upstream no longer carries |
| mise as the wasm build provisioner | `9b3c243` | dropped: the repository's own toolchain contract wins |
| the fork's running realignment log | 16 `docs(fork)` commits | dropped: this file replaces it |

Earlier work is in the history rather than here: [#29](https://github.com/maitrungduc1410/vivari/pull/29), [#30](https://github.com/maitrungduc1410/vivari/pull/30), [#31](https://github.com/maitrungduc1410/vivari/pull/31)/[#32](https://github.com/maitrungduc1410/vivari/pull/32) (merged, reverted, superseded by [#35](https://github.com/maitrungduc1410/vivari/pull/35)), and the reverted `assets` template commit, which existed only for the downstream's local-tarball templates and had no contract, consumer or test here.

## History

The fork existed because the downstream IDE needed fixes faster than upstream took them, so `facilis/main` was `upstream/master` plus a small, justified delta that was re-based forward on every upstream release and logged here. That log is gone: as of upstream v1.13.3 (2026-12-10) every remaining fork change is either a merged upstream PR, an open one, or dropped. The `backup/facilis-main-*` refs and the `v1.4.0`–`v1.11.0` tags still pin the old branch while the downstream builds on it; they exist to be deleted once the downstream's submodule pin moves.
