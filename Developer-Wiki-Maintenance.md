# Maintain the application wiki

The user manual is the [GitHub wiki](https://github.com/kinouzero/scoretrackrr/wiki/Home). Its native Git repository is `https://github.com/kinouzero/scoretrackrr.wiki.git`, linked into this project as the `docs/` submodule. The main project pins a known wiki commit for reproducible checks.

## Clone or initialize

```sh
git clone --recurse-submodules https://github.com/kinouzero/scoretrackrr.git
# Inside an existing clone:
git submodule update --init --recursive
```

## Edit and publish

Edit the Markdown pages in `docs/`. Wiki pages are flat files with readable names; `Home.md` is the entry point and `_Sidebar.md` provides navigation. Screenshots live in `docs/images/`. Use full wiki page links and raw wiki image URLs so pages render correctly both on GitHub and in local previews.

Run `pnpm check:docs`. It checks wiki page/image URLs against the checked-out submodule as well as ordinary repository links. Then commit and push the wiki first:

```sh
git -C docs switch master
git -C docs pull --ff-only origin master
git -C docs add --all
git -C docs commit -m 'Update the user manual'
git -C docs push origin master
git add docs
```

The last command stages the new wiki reference in the main repository. Include that reference in the appropriate main-project commit. If another contributor edited the wiki online, fetch their changes and reconcile them before pushing; never overwrite their history.

To intentionally follow the latest published wiki revision, run `git submodule update --remote --merge docs`, review it and stage `docs`. CI initializes the exact pinned revision. Online wiki edits do not automatically change the main project's gitlink.
