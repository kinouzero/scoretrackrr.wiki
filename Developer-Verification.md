# Reliability and verification

This page explains what has been checked and what those checks cannot guarantee. For exact commands, use [Testing](https://github.com/kinouzero/scoretrackrr/wiki/Developer-Testing); for the current hosted results, use [GitHub Actions](https://github.com/kinouzero/scoretrackrr/actions).

## What the checks cover

- Scoring rules, turn order, invalid inputs, winning conditions and corrections for each game.
- Database migrations, stale writes, transaction rollback and JSON backup validation.
- Actual production pages in Chromium and WebKit, including offline navigation and saved matches.
- Service-worker download, waiting updates, explicit activation and preservation of saved data.
- Translation syntax and parameters, static types, lint and documentation links.

The suites use synthetic data in isolated databases and browser contexts. They do not require or alter someone's real match history.

## Design safeguards

A match saves its own rules and roster. All score changes go through validated commands and one database transaction. Corrections retain the original history. Imported cached totals are recalculated rather than trusted.

All game controls are included in the offline cache, including controls loaded on demand. An update is offered only after its files have downloaded successfully; detection alone does not interrupt a game. Details are in [Architecture](https://github.com/kinouzero/scoretrackrr/wiki/Developer-Architecture) and [Storage](https://github.com/kinouzero/scoretrackrr/wiki/Backups).

## Remaining limits

Real iPhone/Android installation, background suspension, browser eviction, locked-screen audio, native file selection and assistive technology still require manual acceptance. Emulated devices cannot establish those results.

Browser storage is not a remote backup. Clearing site data, changing the origin or uninstalling can make local records unavailable. Keep an exported JSON copy. Time's Up! background sound is best effort, and a wake lock depends on browser and device support.

Dependency advisory scans identify known reported vulnerabilities; a clean scan does not prove the absence of defects. Automated tests also cover defined scenarios rather than every possible hardware or browser failure.

## Performance evidence

The app loads only the selected game control when entering a match, while retaining complete offline caching. Preview contexts reuse validated rules, and preset participants are read in batches. Reproducible measurements and their limitations are in [Performance](https://github.com/kinouzero/scoretrackrr/wiki/Developer-Performance).

## Reporting a problem

Use [GitHub issues](https://github.com/kinouzero/scoretrackrr/issues) for ordinary bugs. Include the game, chosen settings, browser/device and steps to reproduce. Use synthetic examples or redact personal details; a JSON backup may contain names, emails and cached photos. See [Security and privacy](https://github.com/kinouzero/scoretrackrr/wiki/Privacy) before sharing files.

## Current dependency advisory

On November 18, 2026, the full development dependency audit reports one high-severity [picomatch ReDoS advisory](https://github.com/advisories/GHSA-fc5q-39xc-vjpf). The latest published version is 4.0.7 and the reviewed advisory lists no patched version. Build/test tooling consumes fixed repository glob patterns; no server endpoint accepts user-supplied globs. The production-only dependency audit reports no known vulnerabilities, and the final static Nginx image contains no Node toolchain or node_modules. This is tracked for an upstream fix rather than suppressed or described as resolved.
