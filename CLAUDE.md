# Working on this repository

A map of the philosophical arguments about machine minds, for teaching. `content/` is the single source; everything in `site/` is built from it and is never edited by hand. `README.md` has the layout, `CONTRIBUTING.md` how to edit each kind of file, `docs/threads.md` the thread format, `docs/maintenance.md` the routine checks, and `content/ai_models/README.md` how AI on AI entries are collected.

## Commands

- `./build.sh` checks the content and builds `site/`. Needs Python with `pyyaml` and `openpyxl`. Run it before every commit.
- `./build_review_copies.sh` also builds copies without any AI model's entries.

## Rules

- Work on a branch and open a pull request against `main`. Merging publishes the site.
- Row, thread and move IDs are permanent, because links use them.
- Every row must be a move in a thread of its own cluster. The build enforces this.
- Quote any YAML list item that contains a colon followed by a space.
- Add a line to `content/changelog.yaml` for each change readers would notice.
- Cite the published version first, with a working link, and a free copy beside it where there is one. Do not add a citation that has not been checked, and record what was checked in `ver`.
- Leave a reply out if there is no real source for it.
- Links between clusters are an editor's decision: propose them, do not add them in bulk.
- Discuss structural or visual changes before making them. Small fixes can go straight to a pull request.

## Where things are

- `build/index_src.html`: the whole interface. `build/build_data.py`: checks, and `site/data.json`.
- Addresses in the Atlas: `#overview`, `#c2`, `#c2-r2-01` (an argument), `#c2-mv-<thread>--<move>` (a move), `#claude` (AI on AI), `#guide`.
