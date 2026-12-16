# Performance and test maintenance

The November 17, 2026 follow-up targets repeated work introduced by setup presets and live previews. It preserves scoring validation, immutable snapshots, schema 7 / backup 2, offline behavior and the existing browser scenarios.

## Long matches

`pnpm bench:storage` also measures five successive X01 submissions after 10, 100, 500 and 995 events in a disposable database. It warms the journal first and checks the resulting event count with a complete rebuild. Timings include the IndexedDB transaction and exclude UI rendering.

## Application changes

- **Live previews:** `createScorePreview` prepares the trusted engine and validated configuration once for a mounted immutable match. Each evaluation receives the current state and command; validation, decide/evolve, Pétanque checks and state immutability remain intact. The one-shot `previewScore` API remains available. No global cache or cached score state is introduced.
- **Preset participants:** teams, memberships and player records are loaded in batches inside one read transaction. Requested team/player order and saved member order are preserved; deleted or unavailable references still fail. Regression tests cap instrumented DBCore read operations at three for up to 16 teams, replacing the previous 49 operations at that size.

Local measurements are examples, not speed guarantees:

| Workload | Reference | Optimized |
| --- | ---: | ---: |
| X01 preview, mean per evaluation in the same benchmark process | 0.0600ms, one-shot context | 0.0468ms, reused context |
| Mölkky preview, mean per evaluation in the same process | 0.0714ms | 0.0648ms |
|16-team hydration, DBCore read operations |49 |3 |
|16-team hydration, native Chromium IndexedDB median |4.9–5.1ms |2.7ms |
|4-team hydration, native Chromium IndexedDB median |1.1–1.2ms |1.1ms |
|1-team hydration, native Chromium IndexedDB median |0.4–0.5ms |0.5ms |

Native measurements used Node26.13.0 and Chromium159.0.8154.6. Two local runs are shown as ranges where they differ. Native storage measurements alternate the sequential reference and production batched loader over 20 samples after warmup, in an isolated browser context and dedicated disposable database. Results are checked for equality before timing. The fake-indexeddb benchmark is useful for operation counts and repeatability, but its16-team timing increased from1.42 to1.76ms in the initial comparison; it does not model native IndexedDB IPC costs. Do not interpret fewer operations as a universal timing improvement.

## Tests

Gameplay prerequisites share `tests/fixtures/players.ts`. It validates synthetic profiles with the real domain normalizer and installs them atomically in that test's isolated browser context. It waits for application schema readiness and refuses an accidental database upgrade. Navigate before asserting the current player list, since native fixture writes do not emit Dexie notifications.

Dedicated player/editor, team, localization and first-game UI journeys retain their actual form interactions. Gameplay assertions, offline worker control, corrections, rollback, winning reversal and keyboard behavior remain. No scenario was removed to improve timing.

One local comparison of the same 58 scenarios (darts, Skull King, Yams, Flip7,5000/10000 and6 qui prend!, both engines, four workers) changed from 45.3 to 40.7 seconds after replacing repeated prerequisite dialogs. This is a single-run comparison on one host, subject to normal load variation.

Unit-file isolation remains enabled. Trials with four/eight workers took 4.30/2.67 seconds versus 2.52 seconds at the existing default for 692 tests; no concurrency change was retained. These trials do not establish a portable optimum or total process-tree memory usage.

## Reproduce

```sh
pnpm bench
pnpm bench:storage
```

`bench` runs optional Vitest test-context benchmarks outside the unit-test include glob. No timing thresholds run in CI. `bench:storage` starts a local development server on an available port, launches Playwright Chromium, uses only a new browser context/dedicated benchmark database and closes them afterward. It requires the already configured Chromium installation. Run benchmarks separately from builds, browser suites and other profiling for meaningful comparisons.

Use `pnpm test` and `pnpm test:e2e --workers=4` for correctness. Keep behavior regressions and read-operation assertions; avoid tests that merely duplicate implementation structure or cosmetic icon markup.
