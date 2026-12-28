# cenk-overtime

Cenk's Claude Code plugin for employees who claim unpaid overtime. Public: github.com/cenksimsek1988/cenk-overtime (MIT). README.md is for people; this file is for the assistant.

## What belongs here

- Generic material only: the plugin, its tests and docs. Case data (documents, figures, git exports, connections) lives in each person's own Drive case folder, never here.
- Before publishing any text, check it for figures and examples from a real case, not only for names and emails.
- Case folders: only the evidence folder `<case>-evidence/` is shared: the package's numbered parts (summary, report, processed data, evidence as received in `4_Raw_Data/` with `hashes.txt`, calculation) and `6_From_Lawyer/` for the lawyers' own documents. The case README, `master.sqlite`, `git/` and `work/` stay unshared: lawyers cannot use the normalized data. Only one folder shared: Cenk's decision, 6 Nov 2026, from 0.5.0 (then `for-lawyer/`, with `raw/` and a zip). Plain numbered folders, no zip, the name `<case>-evidence/` and a cases folder for all legal cases: Cenk's decision, 12 Nov 2026, from 0.9.0.

## Layout

- `.claude-plugin/marketplace.json`: one-plugin marketplace, source `./cenk-overtime`, for a clone. Users install from the public catalog `cenk` as `cenk-overtime@cenk`.
- `cenk-overtime/skills/`: `start` (tools check, intake, case folder, database, git script), then `collect`, `analyse` and `court-package`, which `start` runs (`user-invocable: false`), and `coordinate`, the session that keeps the case list. Cross-references use `cenk-overtime:<skill>`.
- Scripts stand beside the skill that runs them, each with a docstring: standard library only, but for `analyse/scripts/models.py` (pandas, numpy, statsmodels, scipy) and an Outlook backup in `collect/scripts/mail-index.py` (libpff-python).
- Its parent is the public plugin cenk-base (`dependencies` in `plugin.json`, allowed in the root `marketplace.json`): the common rules, the person's profile, the coordinator rules. Skills read them as `$CENK_BASE/...`; nothing of it is copied here. A rule every cenk plugin needs is changed there.
- `cenk-overtime/README.md`: the plugin's own README, the listing's description in Anthropic's directory (40 or more words outside code blocks). It lists what the plugin runs, reads and sends: update it with every skill change that touches those, and `PRIVACY.md` with it.
- `LICENSE` is at the root and in `cenk-overtime/`, because an install gets only the plugin folder: keep the two identical (`cmp LICENSE cenk-overtime/LICENSE`).

## Writing it

- Skill descriptions: one sentence, then "Use for:" with trigger phrases in English, Turkish, Italian, German, Spanish and French; quoted; at most 1024 characters, no angle brackets (claude.ai's limits).
- Legal is a high-risk area in Anthropic's usage policy: keep the AI notice and the lawyer's check in `court-package`, and "Not legal advice" in the descriptions.
- Subagent models are Claude Code aliases (`haiku`, `sonnet`, `opus`, `fable`), named in `collect` (section 3 and `references/readers-and-checkers.md`) and `court-package` (sections 2 and 7).
- The git views take days from `author_utc` with the fixed `contract_offset_minutes`; never base a day on `author_date`, whose offset is the author's machine's.
- Every test that touches the profile unsets `CENK_HOME`, `CENK_PROFILE` and `CENK_BASE` first: a shell may carry them to a real profile.
- Every change users should get needs a higher `version` in `cenk-overtime/.claude-plugin/plugin.json` and a CHANGELOG entry.

## Check

- `bash tests/test-git-history.sh`: 70 checks on throwaway repositories in the temp folder (also contract-offset.py); `CASE_DIR=<new folder>` puts the case folder elsewhere, such as Google Drive. It loads through `sqlite3` when that is on PATH, else through Python: run it once with each.
- `sh tests/test-mail-index.sh`: 57 checks of `mail-index.py` on a made-up mbox, .eml folder and an Outlook backup read through a stub of libpff-python; needs FTS5 in Python's SQLite, and tzdata on Windows.
- `sh tests/test-deliver.sh`: 60 checks of `deliver.py` on a made-up case folder: refusals (a linked folder too, made by `tests/make-link.py`), dry run, four deliveries, one onto a half-delivered folder.
- `sh tests/test-profile.sh`: 62 checks of the dependency on cenk-base and its `lib/profile.py` with this plugin's keys, on made-up profiles in the temp folder; the real profile stays out of sight. `CENK_BASE_DIR=<folder>` names a cenk-base clone (default `../cenk-base` beside this repository); without one the base checks are skipped and the test says so. From a worktree the default `../cenk-base` resolves inside `.claude/worktrees/`, and the 46 base checks are skipped: set `CENK_BASE_DIR` to the clone.
- `sh tests/test-check-tools.sh`: 36 checks with stub programs and stub Python packages; the real ones stay out of sight. In Git Bash it needs a POSIX `TMPDIR` (`/c/Users/...`): the colon in `C:/...` breaks `cygpath -wp`, and 12 checks fail.
- `sh tests/test-models.sh`: 68 checks of `models.py` on a made-up two-year case with known effects; needs pandas, numpy, statsmodels and scipy; about a minute.
- `claude plugin validate --strict` on `cenk-overtime`, `cenk-overtime/skills` and the repository root.
