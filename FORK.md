# Fork notes

This repository is [`kele23/vivari`](https://github.com/kele23/vivari), a fork of [`maitrungduc1410/vivari`](https://github.com/maitrungduc1410/vivari) (MIT). **It carries no code of its own.** `master` is `upstream/master` commit for commit; `facilis/main` is `master` plus this file, and is the branch the downstream IDE's submodule names (`branch = facilis/main` in `facilis-dev/facilis`'s `.gitmodules`). Everything the fork used to add has either been merged upstream or dropped by decision.

## Policy

- **Fork changes go upstream as PRs, or they do not exist.** A fix or a feature is either a pull request against `maitrungduc1410/vivari` or it is dropped; nothing lives here "for now". The only exception is this file.
- **`master` moves only by fast-forward.** `git fetch upstream && git checkout master && git merge --ff-only upstream/master && git push origin master`. If `--ff-only` refuses, the fork has drifted: find the commit that is not upstream and either open a PR for it or drop it — never merge.
- **Realigning `facilis/main` is a reset onto `master`, never a merge.** `git checkout facilis/main && git reset --hard master`, then commit this file on top again; its text survives in the previous tip, which stays reachable as a `backup/` branch until the downstream's submodule pin has moved.
- **The downstream is signalled with a GitHub issue in `facilis-dev/facilis`, never with a change to its files.** Its `vendor/vivari` submodule pins this repository; findings about the IDE are reported there, with the diagnosis and the patch in the issue body.
- **No downstream-specific code here.** Product templates, assets, probes and branding belong to the downstream product.

## What used to be fork-only, and where it went

| work | fork commits | outcome |
| --- | --- | --- |
| `node:util`'s `parseEnv` and `process.loadEnvFile` | `5637698` | merged upstream in [#91](https://github.com/maitrungduc1410/vivari/pull/91), released in v1.13.0 |
| scoped boot restore (`BootOptions.deferRestoreRoots`, `BootOptions.deferCacheFiles`) | `7d874a6`, `ae874b6`, `6d9b7fc` | merged upstream in [#100](https://github.com/maitrungduc1410/vivari/pull/100), released in v1.14.0 |
| OPFS mirror lane (`BootOptions.mirrorLane`) | `5cc0568`, `d1430cd` | merged upstream in [#101](https://github.com/maitrungduc1410/vivari/pull/101), released in v1.14.0 |
| breakpoint debugger's SSR eval seam | `2a344ff` | merged upstream in [#102](https://github.com/maitrungduc1410/vivari/pull/102), released in v1.14.0 |
| the spike's host-Node note | `73f9f7a` | merged upstream in [#103](https://github.com/maitrungduc1410/vivari/pull/103), released in v1.14.0 |
| a deferred project's creating syscalls (`mkdir`, `symlink`, `link`, `O_EXCL`, a truncating `open`) | `63c83ba` | dropped as a duplicate: upstream fixed the same gap in [`2593192`](https://github.com/maitrungduc1410/vivari/commit/2593192) while PR [#106](https://github.com/maitrungduc1410/vivari/pull/106) was open, covering `O_EXCL` and a rename onto a deferred directory as well; the PR is closed with the comparison in its thread |
| pnpm's config out of the base process environment | `6911539` | dropped: it only mattered for the npm 12.2.1 pin, which upstream no longer carries |
| mise as the wasm build provisioner | `9b3c243` | dropped: the repository's own toolchain contract wins |
| the fork's running realignment log | 16 `docs(fork)` commits | dropped: this file replaces it |

Earlier work is in the history rather than here: [#29](https://github.com/maitrungduc1410/vivari/pull/29), [#30](https://github.com/maitrungduc1410/vivari/pull/30), [#31](https://github.com/maitrungduc1410/vivari/pull/31)/[#32](https://github.com/maitrungduc1410/vivari/pull/32) (merged, reverted, superseded by [#35](https://github.com/maitrungduc1410/vivari/pull/35)), and the reverted `assets` template commit, which existed only for the downstream's local-tarball templates and had no contract, consumer or test here.

## History

The fork existed because the downstream IDE needed fixes faster than upstream took them, so `facilis/main` was `upstream/master` plus a small, justified delta that was re-based forward on every upstream release and logged here. That log is gone: as of upstream v1.14.0 (2026-12-11) every fork change is a merged upstream PR, none is open, and `master` is `upstream/master` at `09f0f1f`. The stale `feat/*`, `fix/*`, `util-*` and older `backup/*` branches were deleted the same day; every merged one stays reachable from `master`, because its pull request was merged upstream. Two backup refs remain: `backup/facilis-main-2026-12-07` is the commit the downstream still pins, and `backup/facilis-main-2026-12-11` is the tip this realignment replaced. Both go once the downstream's submodule pin moves.
