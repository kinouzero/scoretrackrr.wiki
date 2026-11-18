# Code coverage

## Run the complete measurement

Use the pinned Node/pnpm toolchain, then install the Playwright browsers once:

```sh
pnpm exec playwright install chromium webkit
pnpm coverage
```

The command runs unit tests with coverage, builds with source maps, runs the complete Chromium/WebKit suite and generates `coverage/combined/index.html`, `coverage-summary.json` and `lcov.info`. Do not rebuild while the browser suite runs.

For quicker iteration, `pnpm test:coverage --maxWorkers=4` produces the unit-only report in `coverage/unit/`. This is not the whole-app percentage. Browser coverage adds actual Svelte UI execution.

## Scope and accuracy

The final inventory includes every `.ts`, `.js` and `.svelte` source file, including generated production validators and unvisited components. Declaration files, styles, translation data, test code and third-party dependencies are not executable application JavaScript and are outside that percentage. Translation correctness and styles have their own checks. No difficult product file is excluded to raise the score.

Unit coverage comes from V8. Chromium collects production JavaScript execution; WebKit runs the same functional scenarios but does not expose Chromium's V8 coverage API. Counters are flushed before explicit full navigation, reload and close, so earlier documents are not lost. Browser counters are merged and mapped back to source with the same AST remapper used by Vitest, then combined with the unit report. Components never reached by the suite are included at zero.

A coverage build sets `COVERAGE=1` only for testing. Normal builds and published images do not enable source maps. The application still receives the same source behavior; coverage adds no runtime package or app UI. Reports use only isolated synthetic test data.

## CI and minimums

The single GitHub workflow runs the complete measurement before any tag publication. It uploads the HTML report, LCOV and summaries as the `source-coverage` artifact, including partial reports when a later step fails.

`coverage-thresholds.json` enforces minimum lines, statements, functions and branches. The check also fails if a product source file is absent from the report or a required metric is missing. These minimums prevent regressions; they are not a claim of 100% or a ceiling on future improvements. Prefer tests of behavior and failure boundaries over assertions that merely execute code for a percentage.

The exhaustive darts checkout regression is partitioned into at most 128 routes per case while retaining every route/reducer assertion. Unit-file isolation remains enabled; CI uses four unit workers and two browser workers rather than unbounded concurrency. Coverage snapshots have a separate overall browser budget; behavior assertions remain unchanged. See [test duration and diagnostics](https://github.com/kinouzero/scoretrackrr/wiki/Developer-Testing#test-duration-and-diagnostics).

## Local reference measurement

The complete local run on November 18, 2026 passed 1,144 unit cases and 232 Chromium/WebKit scenarios. Combined source coverage was 93.09% lines, 91.31% statements, 92.13% functions and 83.69% branches. Runtime/source-map details can change counts slightly across environments; the generated report and the versioned minimums are authoritative for each run.
