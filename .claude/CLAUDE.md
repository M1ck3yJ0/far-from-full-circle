# Far from Full Circle

This repo holds the analysis behind Far from Full Circle on milcahjoseph.com. `build_data.py` reads Eurostat's raw downloads from `data/raw` and writes the tables in `data/processed`.

## How to make changes

- Work directly on `main`: pull the latest version before starting, and push once the task is done.
- Commit as Milcah: before your first commit, run `git config user.name "Milcah M. Joseph"` and `git config user.email "98636311+M1ck3yJ0@users.noreply.github.com"`. End each commit message with a Co-Authored-By line naming the Claude model, such as `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. Add no session link.
- Work on one task at a time and change only what it asks for.
- Make each commit one logical change: a fix, a feature, a set of new rows. Commit a change to `build_data.py` together with the tables it changes. Keep unrelated changes in separate commits.
- Give each commit a concise title, under 50 characters, and at most one line of description.
- Write rules in this file as plain instructions, without reasons.
- After pushing, give Milcah a clear list in the chat of what changed.
- Don't delete files unless she asks.

## Data

- Eurostat's raw downloads are stored gzip-compressed in `data/raw`. `data/raw/README.md` lists each file, its versions and how to replace it.
- Don't ask Milcah for a raw download that is already in `data/raw`. Ask only for a dataset that isn't there or a newer Eurostat release.
- Keep uncompressed downloads out of git.
- Never print raw files into the chat. Query them with scripts and print only what the task needs.
- After changing `build_data.py`, rerun it from the repo root, check the changed tables against the previous ones, and commit the changed tables with the change that produced them.
- When `data/processed/far_from_full_circle_data_build.js` changes, merge its blocks into `projects/far_from_full_circle/far_from_full_circle_data.js` in `M1ck3yJ0/M1ck3yJ0.github.io`, keeping that file's own blocks (`center_shards`, `food_heaps`), and commit it there.
- `research.md` and `data/examples/sources.csv` hold findings and their sources only: no check status, how a source was read, or notes on how the page uses a finding.
- Use American spelling and no em or en dashes in any text.
