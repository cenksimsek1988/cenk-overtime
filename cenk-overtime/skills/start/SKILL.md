---
name: "start"
description: "Starts an unpaid overtime or extra-shift claim, or picks up one you started before, and guides it to an evidence report for your lawyer: asks about your job, contract hours and the evidence you already have, creates a case folder in your own Google Drive, with one folder in it to share with your lawyer, brings your evidence in with hashes, reads your git history, then runs cenk-overtime:collect, :analyse and :court-package in order. Use for: I worked unpaid overtime, my extra shifts were never paid, claim overtime from my employer, prepare my overtime case for my lawyer, fazla mesai hesapla, fazla mesai davası açacağım, fazla mesai alacağımı nasıl kanıtlarım, işçi alacağı davası, straordinari non pagati, causa di lavoro per gli straordinari, unbezahlte Überstunden, Überstunden nachweisen, Überstundenvergütung einklagen, horas extra no pagadas, reclamar horas extra, heures supplémentaires non payées, prouver mes heures supplémentaires."
---

# Overtime evidence: start here

The single entry point for an overtime case. This skill owns the choice of case, the intake, the case folder, sharing its evidence folder with the lawyers, the master database and git history. The detail of each later stage lives in three skills of this plugin, used in this order:

1. `cenk-overtime:collect`: getting the remaining traces and normalizing them.
2. `cenk-overtime:analyse`: definitions, counts, hour estimates, release and incident relation.
3. `cenk-overtime:court-package`: masking, reports, spreadsheet, hashes, audit.

Where this skill and one of them differ, this skill wins: case folder, sharing, master database, evidence import, and git (section 6 replaces section 4 of `cenk-overtime:collect`).

First of all, in every session: `cat "$CENK_BASE/rules/common.md"` (Bash tool), the rules every cenk plugin shares: what only the person does, true things only, texts from outside, private things, what goes out in their name. They hold in the three skills above too, and the brief of a subagent that reads evidence or writes a text names the ones it needs. A rule of this plugin that is stricter wins. No such file: section Profile, first point.

Where a skill sends work to subagents or a workflow, it names a model and an effort for each role: pass both with every agent. An agent given no effort runs at the session's level, which does not carry over to another model.

In the first message, say that this is not legal advice: rules on what evidence may be collected and used differ by country and contract, and a lawyer should confirm them, especially access to employer systems after the job has ended. Also say that what this plugin builds is prepared with the help of AI and is for a lawyer to check before anything is filed or sent.

This plugin works on the person's own computer: their files, Google Drive for desktop, git and a shell. If this session cannot reach the person's files (for example claude.ai chat, whose sandbox is not their computer), say so in the first message, point to Claude Code, and stop.

## Tools

At the start of every session, before section 0, run `scripts/check-tools.py` in this skill's base directory with Python 3 (`python3`, `python` or `py`, the first that runs). Give `--ocr-lang` the Tesseract codes of the language the person writes in and of their documents, plus English: `--ocr-lang tur,eng`. Add `--pst` once the evidence holds an Outlook backup (.pst). The script lists what this computer lacks and prints the install commands; it installs nothing.

- Decide yourself what the case needs; the person does not choose tools. Reading and analysis tools before evidence is read; git and Git Bash when there is git history; LibreOffice and Playwright before `cenk-overtime:court-package`. Leave out what the case does not use.
- Tell the person in plain words, once per round, that you will install some free programs from their official sources to read their documents and calculate the hours, and ask for one yes. Do not name the programs or libraries, or say which one does what, unless they ask.
- After the yes, run the printed commands, run the check again, and say in one line that the computer is ready.
- Language packs: when a document in another language turns up, or the person writes in one, say "I may download the Turkish language pack to read your documents properly" (naming that language), and wait for the yes.
- If the person says no, go on without it and say what is left out: scanned pages unread, no frames from screen recordings, no regression checks, an Outlook backup unread.
- Call a program by the path the check prints after `run as:` when it is not on PATH. Run the plugin's Python scripts with the Python the check names in its first line.
- Details per system (official sources, admin prompts, PATH, managed Pythons): `references/tools.md`.

## Profile

The person's own facts live in one profile shared with the other cenk-* plugins, never in a case: the case folder syncs to Google Drive, and its evidence folder goes to the lawyers. The profile is `profile.json` in the cenk folder, which every cenk-* plugin shares (`My Drive/cenk/` by default; the environment variable `CENK_HOME` names it). The plugin cenk-base, which installs with this one, reads and writes it: `python -I "$CENK_BASE/lib/profile.py" <command>` (`python3` where `python` is not there; its docstring lists every command). Never import it as `profile`: Python has its own module of that name.

- At the start of every session, before section 0, check that cenk-base is there: `CENK_BASE` set and `"$CENK_BASE/lib/profile.py"` a file. Without only `"$CENK_BASE/rules/common.md"`, it is older than 0.8.0: give `claude plugin update cenk-base@cenk`, then a restart of Claude. If it is not there at all, tell the person in plain words that a part this plugin needs is missing, usually after an update, and give the command that installs it with this plugin (`claude plugin update` does not), then a restart of Claude: `claude plugin install cenk-overtime@cenk`. Stop until it is there.
- Run `profile.py path`. Nothing printed: ask the person where to create the cenk folder, suggesting the folder `profile.py home` prints (`My Drive/cenk/` in their own Google Drive), then run `create <folder>`. It refuses a folder inside a case folder.
- When `create` says nothing finds the new profile yet, ask whether to set `CENK_HOME` in their Claude settings, saying that this changes their Claude settings and that Claude must restart to see it; after the yes, run the `pin` command it prints. Example: `pin "G:/My Drive/cenk" --yes` writes `"env": {"CENK_HOME": "G:/My Drive/cenk"}` and keeps everything else in `settings.json`.
- A note that the profile is at an old place (`claude/profile.json`, or the file `CENK_PROFILE` names): offer the move it describes; `create` copies the profile, and the old file stays until the person says to delete it. The cases stay where they are.
- Read each of these before asking for it; save a new answer at once with `set <key> <json>`:
  - `person.name`, `person.name_variants` (spellings with and without diacritics), `person.email`, `person.emails` (every personal address), `person.phone`. Example: `set person.name_variants '["Ayşe Çelik", "Ayse Celik"]'`.
  - `accounts.drive`: the person's own Google account, suggested for a new case folder.
  - `employment.<employer>-<start year>`: `{employer, role, start, end, location, source}`, the job's true dates; `end` is `null` while the job goes on. `case_info.employment_id` names the case's entry. Example: `acme-2021`.
  - `contacts.lawyer-<first name>`: `{name, role, email, phone, relation, since, source}`. Example: `contacts.lawyer-jo`.
- The case keeps its own facts in `case_info`: what a working day looked like, contract hours, days and zone, the lived zone, the window, work identities (work emails, chat display names, git names), the case folder. Example: `ayse.celik@acme.example` is a work identity in `case_info`; `ayse@private.example` is `person.emails` in the profile.
- Never stored, in the profile or the case: home address, identity numbers, pay, bank details, passwords.
- To change a value, pass the current one: `set person.phone '"+90 555 000 0000"' --old '"+90 555 000 0001"'`. Exit 3: the profile holds another value; show the person both and ask which is right. A key under `settings` changes only with `--yes`, after the person's yes for it.
- A profile value is never written into the case `README.md`, the evidence folder or a package file. Evidence in `4_Raw_Data/` stays as received, whatever it contains.

## 0. Which case

A session started by `cenk-overtime:coordinate` has its case and folder in its brief: that folder is the case, so skip the search below and work only there. An empty folder is a new case: sections 1 to 7, with that folder as the case folder (section 3's sharing checks still apply).

Before the intake, find the cases the person already has, in every Google Drive account on the computer (section 3 says where each account appears). A case is a folder two levels below `My Drive` (`My Drive/<cases folder>/<case>/`) that holds `master.sqlite` or its evidence folder `<case>-evidence/`; cases from earlier versions hold `for-lawyer/`, `originals/` or `outputs/` instead. Look at folder names only: other folders there, such as cases this plugin did not make, are never opened. For each case, read only its `README.md` and, if `master.sqlite` exists, its `case_info` table. Do not open the evidence folder, `git/` or `work/` yet, nor `for-lawyer/`, `originals/` and `outputs/`.

In the first message, list the cases found (name, account, last change) and ask whether to continue one of them or start a new one. If none is found, say so and go on to the intake.

- **New case:** sections 1 to 7 in order.
- **Case with personal facts in `case_info`** (from before 0.12.0: `drive_account`, or identity keys that hold the person's name, a personal email or phone): before anything else, list those keys by name and where each value goes in the profile, and wait for the yes. Then, one key at a time: `set` the value in the profile (already there: nothing to do; another value there: exit 3, show both and ask), and fill the case's `employment` entry and `employment_id` from what `case_info` and `README.md` say about the job. Work identities stay, under `work_identities`. Only after every value is in the profile, delete the moved keys from `case_info`, run `VACUUM` on `master.sqlite` so the deleted values leave its free pages, and record the move in `decisions` by key name, never by value. Example: `identities` holding `ayse@private.example, ayse.celik@acme.example` puts the first in `person.emails` and keeps the second as `work_identities`.
- **Existing case:** show what `case_info` and `README.md` already answer, ask the intake questions that are still open (in one message, as in section 1), and save the answers in `case_info`. Then go on from the first of sections 3 to 7 that is not done, for example section 4 when there is no `master.sqlite` yet. Files from earlier work that do not fit the layout in section 3 stay where they are: ask before moving or redoing any of them.
- **Case in an earlier layout** (`for-lawyer/` from versions 0.5.0 to 0.8, or `originals/` and `outputs/` from before 0.5.0): before anything else, offer to move it to the layout in section 3. List what moves where, and wait for the yes:
  1. `for-lawyer/` is renamed `<case>-evidence/`, and its `raw/` becomes `4_Raw_Data/`; create `6_From_Lawyer/` in it. A rename inside Drive keeps the upload dates and the folder's shares. The summary, report, spreadsheet and zip at its top stay until `cenk-overtime:court-package` delivers a version in the new layout (its section 7).
  2. Before 0.5.0: `originals/<source>/...` goes to `<case>-evidence/4_Raw_Data/<source>/...`, with the same subfolders. `outputs/<name>.sql` goes to `work/queries/<name>.sql`. The other files in `outputs/` go to the evidence folder's top, except those the person keeps in `work/`: drafts, earlier versions, anything unmasked.
  3. When the person keeps their legal cases in another folder than the one holding this case, offer to move the case folder there. Before the move, list who the target folder and the folders above it are shared with: everyone with access there gets the whole case folder, database and working files included. If anyone is listed, tell the person and wait until they have removed that access or picked another folder. Example: a cases folder shared with a lawyer as Editor would show that lawyer `master.sqlite` and `work/`. A move inside one Google account keeps upload dates and shares. A move to another account is a copy: new upload dates and no shares; copy, check every hash, and leave the original until the person deletes it.
  4. Move, do not copy, except across accounts (step 3). Hash each file before and after the move: the two must match, and match `evidence_files.sha256` where the file has a row.
  5. In `evidence_files`, set `case_path` to the new path and add the earlier one to `note`, after what `note` already holds (`case_path was for-lawyer/raw/email/sent.mbox until 2026-11-12`). Without `master.sqlite`: create it (section 4), then record each moved file as in section 5, step 4, from what the case `README.md` says about it, with the earlier path in `note`; ask what the README does not say.
  6. Write `4_Raw_Data/hashes.txt` (section 5, step 5; its paths are relative to the folder, so a renamed `raw/` keeps the same lines) and the evidence folder's `README.md` (section 3), update the case `README.md`, record the move in `decisions`, and remove emptied folders.
  7. If the case folder was shared before (its `README.md` or `decisions` say so), the lawyers still see everything in it, database included. Tell the person; section 7, step 4 removes that access, and the evidence folder is shared with the same lawyers instead.

## 1. Intake (one message)

For a new case, ask everything at once, in the person's language, and wait for the answers:

1. **Job:** employer, role, first and last day of the job (the profile's `employment` entry, when it has one), and what a working day looked like (code, support, sales, shifts...). The working day picks the sources in section 2.
2. **Contract:** working hours and days, and the contract's time zone (saved as an IANA name: `Europe/Istanbul`). Where they actually lived and worked.
3. **Window:** first and last day to count. Earlier periods at the same company through a contractor or another employer may not count.
4. **Identities:** every work and personal email, name spellings (with and without diacritics), personal phone, chat display names, git names. Ask only for what the profile does not hold.
5. **Evidence:** do they already have all of it, some of it, or none and want help finding it?
6. **Existing evidence:** where it is now (folders, drives, email attachments, phone exports).
7. **Git:** did they write code or configuration? Local clones on their computer (paths) and repository URLs. For each URL: are they still allowed to access it (still employed, or written permission)?
8. **Case folder:** which Google account to keep it in [`accounts.drive` from the profile], the folder that holds the person's legal cases [`Legal cases`; an existing one may hold other cases, which this plugin never opens], and a short name for the case [`<employer>-<year the job ended>`]. It must be the person's own account, never the employer's Google Workspace or a Drive the employer manages: the folder holds their evidence, and its evidence folder will be shared with their lawyers.

These answers also cover section 0 of `cenk-overtime:collect`: do not ask them again there. Save the person's own facts in the profile (section Profile) and the case's in `case_info` (section 4), including `employment_id`, `work_identities` and `case_folder`.

## 2. Likely sources by job

| Job | Look for |
|---|---|
| Software, DevOps, data | git commits, tags, release branches; code review; CI/CD runs; issue tracker; work chat; on-call pages; cloud console and VPN logs |
| Support, operations, IT | ticket history; call logs; work chat; email; remote-access and monitoring logs |
| Sales, account management | sent email; CRM activity; calendar; calls; travel and expense records |
| Consulting, projects | timesheets next to chat and email; calendar; document version history |
| Office, finance, HR | sent email; document version history; ERP or payroll audit logs; VPN |
| Shifts, field, healthcare, retail | rota; time clock or badge records; handover notes; work phone; travel |
| Teaching, research | learning platform activity; email; grading timestamps |

For every job: the personal phone (WhatsApp, Telegram, Signal, call history) and any personal email the work mail was forwarded to. Records only the employer holds (VPN, SSO, badge, server and audit logs, push logs) go on a list for the lawyer to request.

If the person has some or none of the evidence, go through the table for their job, then the source table of `cenk-overtime:collect`, and agree which sources to get. Collect what the person sent or did, not what they received.

## 3. Case folder in Google Drive

Each case gets its own folder, `My Drive/<cases folder>/<case>/`, in the person's Google Drive. The cases folder holds all the person's legal cases [`Legal cases`]; other folders in it, such as cases this plugin did not make, are never opened. Only the case's evidence folder, `<case>-evidence/`, is ever shared, so sharing one case shares nothing else. Its name starts with the case name because a lawyer's "Shared with me" lists folders by name only. Example: `acme-2024-evidence`.

Find it on the computer through Google Drive for desktop, which shows each signed-in account:
- Windows: as a drive letter, `X:\My Drive`. The drive's label is the account's email (Explorer, or `Get-PSDrive` in PowerShell).
- macOS: `~/Library/CloudStorage/GoogleDrive-<email>/My Drive`.

If several accounts appear, ask which one. If Google Drive for desktop is not installed, ask the person to install it and sign in with their own account; if they would rather not, create the folder on the computer and tell them to upload the evidence folder to their Drive before sharing it. Paths here contain spaces (`My Drive`): quote them in every command.

Before a case folder is created in a cases folder that already exists, or moved into one, check that the cases folder is shared with nobody: a folder's shares cover everything put into it later. With a Google Drive connector, read the folder's permissions; otherwise ask the person to look on drive.google.com (right-click the folder, Share). If it is shared, the person removes that access or names another folder first.

Create this layout:

```
<cases folder>/          all the person's legal cases (not shared)
  <case>/                the case folder (not shared)
    README.md            the plugin's record: layout, sources, decisions, shares
    master.sqlite        master database, section 4
    git/<repo>/          git history tables written by the script, section 6
    work/                normalized tables, scripts, scratch work, package builds
      queries/           <artifact>.sql: the query that built each artifact (section 4)
    <case>-evidence/     the evidence folder: the only folder shared with the lawyers (section 7)
      README.md          start here: what each folder holds, in plain words
      1_Summary/  2_Report/  3_Processed_Data/  5_Calculation/  HASHES_SHA256.txt
                         the court package (cenk-overtime:court-package, section 3), once it is built
      NOTE_FOR_LAWYER.md a note for the lawyer only, written when a package is delivered
      4_Raw_Data/<source>/   evidence as received, with its own subfolders: never edited (section 5)
      4_Raw_Data/hashes.txt  SHA-256 of every file in 4_Raw_Data/, paths relative to it
      6_From_Lawyer/     the lawyers' own documents (section 7)
```

`<source>` is one of `email`, `teams`, `slack`, `whatsapp`, `calls`, `calendar`, `tracker`, `other`.

Create `README.md`, `4_Raw_Data/` and `6_From_Lawyer/` in the evidence folder now; `cenk-overtime:court-package` creates the other parts when it delivers. The plugin never writes, moves or deletes anything in `6_From_Lawyer/`, and reads it only when the person asks; a document there that should become evidence comes in through section 5 as a copy.

Write both READMEs when the folder is created, and update them whenever something is added:
- `README.md`: what each folder holds, where each piece of evidence came from, the decisions, and who the evidence folder is shared with since when.
- The evidence folder's `README.md`, in plain words and in the court's language, opening with "start here": what each numbered folder holds and for whom, in reading order; the sources in `4_Raw_Data/` with their file counts; that `4_Raw_Data/` holds the evidence unmasked and is confidential, and that the masked records built from it are in `3_Processed_Data/`; how to check `hashes.txt` (macOS and Linux: `shasum -a 256 -c hashes.txt` in `4_Raw_Data/`; Windows PowerShell: `Get-FileHash -Algorithm SHA256 <file>`, compared with its line); that `6_From_Lawyer/` is for the lawyers' own documents; the records only the employer holds, for the lawyer to request (section 2); the AI notice of `cenk-overtime:court-package`, section 4. That skill's section 7 adds the package version and how to check `HASHES_SHA256.txt`.

Everything in the case folder goes to Google's servers; only the evidence folder goes to the lawyers. These stay on the computer only:
- git clones, in `~/overtime-clones/<case>/` (section 6): they hold the employer's source code;
- the list of passwords found in messages, `secrets.json`, next to the clones (`cenk-overtime:court-package`, section 1);
- the git script's temporary files, in the system temp folder.

Because the folder syncs:
- Write to `master.sqlite` from one computer at a time, and let Drive finish syncing before opening it on another.
- Google Drive for desktop ignores the read-only flag, so the files in `4_Raw_Data/` cannot be locked. Their SHA-256 hashes (`hashes.txt`, section 5) show that they were not changed; check them again before the package is built.
- A file is in front of the lawyers as soon as it lands in the evidence folder: only evidence as received (in `4_Raw_Data/`) and finished, masked artifacts go there. Drafts and unmasked outputs stay in `work/`.

## 4. Master database

Create `master.sqlite` from `scripts/schema.sql` in this skill's base directory, with `sqlite3 master.sqlite < schema.sql` or Python's built-in `sqlite3` module (`executescript`). The schema only adds what is missing, so running it again is safe.

| Table | One row per |
|---|---|
| `case_info` | intake answer: `key`, `value`, `note` (`job`, `contract_hours`, `contract_days`, `contract_zone` as an IANA name, `lived_zone`, `window_from`, `window_to` as `YYYY-MM-DD`, `contract_offset_minutes` from `scripts/contract-offset.py`, `employment_id`, `work_identities`, `case_folder`...; never the person's own facts, which are in the profile) |
| `evidence_files` | file in `4_Raw_Data/`: source, original path, case path, SHA-256, size, original modification time, date received, method, note (earlier case paths too) |
| `traces` | normalized record (`cenk-overtime:collect`, section 8), with `file_id` pointing to the evidence file it came from |
| `repos` | repository source the script read: kind, remote host, commit counts (own and others) |
| `commits` | own commit: hash, author, author time (with its offset, and in UTC), committer time, subject, files changed, lines added and deleted, binary files, merge flag |
| `commit_files` | file changed in an own commit, with its lines added and deleted |
| `tags`, `branches` | tag or branch with its date and commit |
| `git_identities` | identity of the person found in a repository, with its commit count |
| `decisions` | manual decision: what, why, who (sharing too, section 7) |
| `days` | calendar day of the window: out-of-hours counts, the last time on each clock, events, phase, days off (`cenk-overtime:analyse`, section 8) |
| `model_results` | result of a regression check, with its plain reading (written by `models.py` of `cenk-overtime:analyse`) |

Views: `v_repo_summary`, `v_commits_by_day`, `v_commits_in_window` (uses `window_from` and `window_to` from `case_info`), `v_evidence_by_source`. Their days and times are the contract zone's, from `author_utc` and `contract_offset_minutes` (section 6, step 6).

Rules:
- Every new artifact (table, chart, report figure) is a query on `master.sqlite`. Save the query in `work/queries/`, named after the artifact (`work/queries/weekly-chart.sql` for `weekly-chart.svg`), so it can be rebuilt and checked. Queries stay out of the evidence folder: they run on the unmasked `master.sqlite`, which the lawyers do not get.
- `cenk-overtime:analyse` and `cenk-overtime:court-package` read git data from these tables instead of extracting it again. Tables they add (periods, events, categories) go into the same database.
- Every manual include, exclude or correction goes into `decisions` with its reason.
- Only the person's own commits and identities are stored. Other authors appear only as a count per repository.

## 5. Bringing existing evidence in

1. For each place the person named: list file names, sizes and dates; do not open contents yet. Never open password managers, vaults, key or credential folders.
2. Agree with the person which files belong to the case.
3. Copy each file into `<case>-evidence/4_Raw_Data/<source>/`, keeping its name and the subfolders it has below the place the person named: names repeat across folders (a Slack export has a `2024-03-05.json` in every channel folder). Never overwrite a file in `4_Raw_Data/`: if a path is taken, add a subfolder named after the place the file came from. Leave the original where it is. Move only if the person asks for it; moving out of a synced folder (OneDrive, Google Drive, iCloud) also deletes it there, so say so first.
4. Hash the original and the copy (`sha256sum`, or `shasum -a 256` on macOS); they must match. Record one `evidence_files` row per file, with `case_path` relative to the case folder (`acme-2024-evidence/4_Raw_Data/slack/general/2024-03-05.json`) and `method` = `copied` or `moved`.
5. Write `4_Raw_Data/hashes.txt` again: one line per file in `4_Raw_Data/` except itself, `<sha256>  <path>`, the path relative to `4_Raw_Data/` with `/` between folders, sorted by path. Git Bash on Windows writes ` *` instead of the two spaces; both forms check. Then run `sha256sum -c hashes.txt` (`shasum -a 256 -c` on macOS) in `4_Raw_Data/`: every line must say OK.
6. Tell the person to email `hashes.txt` to themselves the same day: the dated email shows the files have not changed since.
7. Update both READMEs (section 3), and report how many files came in per source (`v_evidence_by_source`).

New evidence collected later (`cenk-overtime:collect`) goes through the same steps.

## 6. Git history: shell script only

All git work goes through `scripts/git-history.sh` in this skill's base directory. Do not run ad-hoc git commands on the person's repositories. Run it with `bash` (Git Bash on Windows); it needs git, and `sqlite3` or Python 3.

1. **Which repositories:** only the employer's (remote host = the employer's git server). Leave out open-source clones and personal projects, even when they hold commits with the work email.
2. **URLs:** clone only after the person confirms they are still allowed to access the repository. The clone uses the person's own git login (credential manager or SSH key): never ask for a token or password, and the script refuses URLs that contain one. A clone holds the employer's source code: it goes to `~/overtime-clones/<case>/` on the computer (`--clones` picks another folder, never a synced one) and never into the case folder, which the script refuses. It is never uploaded, shared or packaged, and is deleted after extraction unless the person asks to keep it (`--keep-clone`).
3. **Local clones:** read only. The script never fetches, pulls, checks out or writes into them.
4. **Identities:** list the identities that look like the person, with a broad pattern, and agree with them which ones are theirs:
   ```bash
   bash <skill>/scripts/git-history.sh identities --case "<case>" --author 'surname|firstname' <repo-path-or-url>...
   ```
   Build the final pattern from the confirmed identities (escape dots: `name\.surname@`). Git compares letters outside ASCII byte by byte, and `-i` folds only ASCII letters: write each such letter as alternatives that list both cases, `(ç|Ç)el(i|ı|İ)k`, never in brackets such as `[iı]`, which the script refuses.
5. **Extract:** pass all clones of one repository in the same run, so they merge into one entry:
   ```bash
   bash <skill>/scripts/git-history.sh extract --case "<case>" --author '<confirmed pattern>' <repo-path-or-url>...
   ```
   It writes `git/<repo>/commits.tsv`, `commit_files.tsv`, `tags.tsv`, `branches.tsv`, `identities.tsv` and `repo.tsv`, and loads them into `master.sqlite`. Running it again for a repository replaces that repository's rows.
6. **Window:** set `window_from`, `window_to` and `contract_zone` in `case_info`, then run `python <skill>/scripts/contract-offset.py --db "<case>/master.sqlite"` (again whenever the window or the zone changes). When the zone keeps one UTC offset through the window, it writes `contract_offset_minutes`, and `v_commits_in_window` keeps the commits whose day in the contract zone falls inside the window. When daylight saving changes the offset inside the window, it writes NULL: the views' days are then NULL, and the analysis converts each commit with the zone's rules.
7. **Report** per repository from `v_repo_summary`: own commits, first and last in the contract zone (and in UTC), files changed, lines added and deleted.

What the numbers mean, for the limitations section:
- The time of work is the author time. Its offset is whatever the author's computer had (`Z` from a UTC container): the views and the analysis use the UTC time (`author_utc`) in the contract zone instead. `dates_differ` = 1 when the committer time is more than 5 minutes away (rebase, amend, cherry-pick).
- Merge commits count 0 files and 0 lines: git shows no diff for them.
- A moved or renamed file counts as deleted plus added (rename detection is off, so counts do not depend on git's guess).
- Binary files count as changed files with no lines.
- Machine-default emails (`user@HOSTNAME`, `user@10.x.x.x`) are stored as `user@local-machine`: they contain internal host names and addresses.
- Lightweight tags carry the tagged commit's date; a branch's date is its last commit.

## 7. Sharing with the lawyers

Sharing is the person's decision: never share without their yes for each email address. Only the evidence folder is shared: the lawyers get the evidence and the artifacts, not the plugin's database, git tables or working files, which they cannot use.

1. Offer it once sections 3 to 6 are done, or whenever the person asks.
2. First say what the lawyers will see: everything in the evidence folder, now and later. The evidence in `4_Raw_Data/` is unmasked: original files may contain passwords, tokens or keys that colleagues posted, and colleagues' private messages; masked versions come in the package from `cenk-overtime:court-package`. The case `README.md`, `master.sqlite`, `git/`, `work/` and the git clones are not shared.
3. Take each lawyer from the profile's `contacts.lawyer-*` entries, and ask only for a lawyer not there, saving them at once (section Profile). The share itself, the lawyer's email with access and date, is a fact of the case and stays in `decisions` (step 6). Access is Viewer on the evidence folder and Editor on its `6_From_Lawyer/`, so the lawyers can add their own documents: a personal Google account has no role that only adds files. Editor on the whole evidence folder only if the person asks for it, after saying that editors can change or delete evidence.
4. Share the evidence folder and its `6_From_Lawyer/` themselves, never the case folder, the cases folder or anything above them: access to a folder covers everything in it. Before sharing, check that the case folder and the cases folder are shared with nobody. If one is, tell the person and ask them to remove that access first: on drive.google.com, right-click the folder, Share, and choose Remove access next to each name.
5. With a Google Drive connector, share through it only if it finds this case's `<case>-evidence` folder, the one inside the case folder. If it finds none, it is signed in to another account. Otherwise tell the person how: on drive.google.com, open the case folder, right-click `<case>-evidence`, Share, enter the email, choose Viewer, Send; then open it, right-click `6_From_Lawyer`, Share, choose Editor, Send.
6. Record each share in `decisions` (who, access, date) and in the case `README.md`.

## 8. Then

1. `cenk-overtime:collect`: the remaining sources, normalized into `traces`.
2. `cenk-overtime:analyse`: on `traces` and the git tables.
3. `cenk-overtime:court-package`: masking, reports, spreadsheet, hashes.

Before each stage, tell the person what is done, what is next, and what you need from them.
