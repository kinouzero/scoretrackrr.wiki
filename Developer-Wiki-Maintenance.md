# Maintain the application wiki

The user manual is the [GitHub wiki](https://github.com/kinouzero/scoretrackrr/wiki/Home). Its native Git repository is `https://github.com/kinouzero/scoretrackrr.wiki.git`, linked into this project as the `docs/` submodule. The main project pins a known wiki commit for reproducible checks.

## Clone or initialize

```sh
git clone --recurse-submodules https://github.com/kinouzero/scoretrackrr.git
# Inside an existing clone:
git submodule update --init --recursive
```

## Prepare a guide

The wiki keeps **one commit per app version** on `master`. Changes to the website and its version tags are managed separately.

1. Before editing, run `git -C docs fetch origin master`. Compare the pinned revision with `origin/master` in the wiki. Start from the latest published guide and preserve any edits made online.
2. Edit the flat Markdown files in `docs/`. Start with `Home.md` and `_Sidebar.md`. Keep working page names and headings for existing links. Use full GitHub wiki URLs and raw wiki image URLs.
3. With the [contributor tools](https://github.com/kinouzero/scoretrackrr/blob/master/CONTRIBUTING.md#documentation-screenshots) installed, run `pnpm build` and `pnpm docs:screenshots`. Review each screenshot in `docs/images/`, including the first-match sequence, against the instructions. Use synthetic data only.
4. Run `pnpm check:docs`. Stage the reviewed wiki files and check `git -C docs diff --cached --check` and `git -C docs diff --cached --stat`.

## Publish the wiki first

For a **new release**, make one commit on top of the last release. Start the message with the version. Push the wiki commit to its `master` branch with a normal fast-forward push.

For a **revision to the current release**, preserve the previous tip and verify a local bundle before replacing that release's commit. Rewriting published history requires explicit authorization. Keep the same parent and include all changes since the previous release. Use an explicit `--force-with-lease=refs/heads/master:EXPECTED_SHA` with the full wiki commit ID you reviewed. If the lease fails, stop and reconcile any concurrent edits. Never rewrite application history as part of a wiki update.

## Check the published result

Check the remote wiki log, open the live Home page and a screenshot, then test a clean checkout. In the application repository, stage `docs` to pin the published commit. Include any related capture script changes in the application commit. CI checks the pinned revision. Editing the online wiki alone leaves this pointer unchanged.
