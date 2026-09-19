# Development Workflow

This page covers how to set up your development machine for contributing to ArfBotOS, the git workflow for tracking CODESYS project changes, and how to stamp the PLC version the HMI displays.

## Overview

Work happens on **`dev`** (or a branch off `dev`). Open a pull request into `main` when the change is ready. Daily PLC stamps use the latest tag on `main` plus this branch's SHA. When the current `dev` commit **is** the release, stamp a **new** CalVer tag into the PLC first, commit, then tag **that** commit. Create the GitHub Release from that existing tag after the PR merges — do not retag the merge commit.

The CODESYS project is stored as `Codesys/ArfBot.project`. This file is a binary-like format that git cannot meaningfully diff. To solve this, the repository maintains a companion file `Codesys/ArfBot.xml` — a PLCopen XML export of the same project — which git *can* diff cleanly. A normalizer script strips volatile metadata (timestamps, internal checksums, GUIDs) so that only real code changes appear in the diff.

A pre-commit hook enforces that both files are always committed together, so the XML always reflects the state of the project.

PRs into `main` also run a GitHub Actions gate (`plc-gate.yml`). It fails unless:

- `Codesys/ArfBot.xml` differs from `main`
- a change to `ArfBot.project` is paired with an XML export
- `GVL_Version.sPlcVersion` is set and is **not** equal to the stamp on `main`

The HMI version line is `Installer <tag>` (from `Application/RELEASE` on the Pi) plus `PLC <sPlcVersion>`.

## Prerequisites

- **Git for Windows** — [git-scm.com/download/win](https://git-scm.com/download/win)
- **Python 3.7+** — [python.org/downloads](https://www.python.org/downloads/) (add to PATH during install)
- **CODESYS V3.5 SP22** — see [Installation](Installation) for setup instructions (import `Codesys/ArfBot.installation-config`)

## One-Time Machine Setup

This only needs to be done once per development machine.

1. Open a terminal and navigate to the `codesys-git-diff` folder inside the repo:
```
cd ArfBotOS\codesys-git-diff
```

2. Run the setup script:
```
setup_codesys_git_diff.bat
```

This will:
- Register the XML normalizer as a git diff driver in your global `~/.gitconfig`
- Activate the pre-commit hook that enforces `.project` and `.xml` are committed together
- Verify that git and Python are available on your PATH

> **Note:** The normalizer script must stay at the path where you ran setup. If you move the repo, re-run the setup script.

## Daily Workflow

### Making changes

1. Check out `dev` (or a branch from `dev`).
2. Open `Codesys/ArfBot.project` in CODESYS and make your changes.
3. Build the project to verify there are no errors (**Build → Generate Code**).

### Stamp version and export XML

`GVL_Version.sPlcVersion` is what the HMI shows as the PLC build. You cannot put **this** commit’s hash into a file that is part of **this** commit, so the stamp is: latest **tag on `main`**, plus how far **this branch’s `HEAD`** is past that tag, plus `-dirty` if tracked files already differ from `HEAD`.

Example: `v2.2026.37.1-AlarmHistory-17-g58547ab-dirty`

One script does both the stamp and the PLCopen XML export (the XML must include the new `sPlcVersion`).

1. Save the project in CODESYS.
2. **Tools → Scripting → Execute Script File…**
3. Run `Codesys/Scripts/PreparePlcCommit.py`  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/development-workflow-execute-script.png" alt="Execute Script File" width="600"/>

That writes `sPlcVersion`, saves `ArfBot.project`, and overwrites `Codesys/ArfBot.xml`. The `-dirty` flag is computed **before** the GVL write, so it reflects your other uncommitted work. Watch the Messages window for the stamped string.

Download the application if you want the running robot/HMI to show the new version.

Stamp-only: `StampPlcVersion.py`. Manual export is still **Project → Export PLCopenXML...** if you need it.

> **Note:** The XML is for readable diffs only — it is not a full backup. Always use the `.project` file for reverting changes (see [Reverting Changes](#reverting-changes) below).

### Committing

Stage and commit both files together (plus any other changed files):

```bat
git add Codesys/ArfBot.project Codesys/ArfBot.xml
git commit -m "your message here"
```

If you try to commit `ArfBot.project` without `ArfBot.xml`, the pre-commit hook will block the commit and remind you to run the export first:

```
✗ Commit blocked: Codesys/ArfBot.project is staged but Codesys/ArfBot.xml is not.

  Steps to fix:
    1. In CODESYS: Project → Export PLCopenXML... → OK
       → save as Codesys/ArfBot.xml
    2. git add Codesys/ArfBot.xml
    3. git commit
```

Push `dev` (or your branch) and open a pull request into `main`. If the gate complains that `sPlcVersion` still matches `main`, run `PreparePlcCommit.py` before committing.

### Cut a release

`PreparePlcCommit.py` is for WIP: the HMI shows `v2.2026.37.1-AlarmHistory-31-g4453d85-dirty`. A shipped GitHub Release should have `sPlcVersion` equal to the new tag, with no `-N-gSHA`. You cannot put **this** commit's hash into a file that is part of **this** commit, so the release stamp is the **tag name only**, then you tag that commit.

1. Finish the work on `dev`. Save the project in CODESYS.
2. **Tools → Scripting → Execute Script File…** → `Codesys/Scripts/CutPlcRelease.py`
3. The popup is prefilled with the next prefix: `v{major}.{year}.{iso-week}.{n}-` (today's ISO week, next unused `n` for that week). Type a slug (`RoiEditor`) or edit the full tag. Confirm.
4. That writes `sPlcVersion`, saves `ArfBot.project`, and exports `Codesys/ArfBot.xml`. It does **not** run `git tag`.
5. Commit, then tag **that** commit from the XML stamp:

```bat
git add Codesys/ArfBot.project Codesys/ArfBot.xml
git commit -m "Stamp PLC version v2.2026.38.0-RoiEditor"
python Codesys\Scripts\TagPlcRelease.py
```

`TagPlcRelease.py` reads `sPlcVersion` from the **committed** `Codesys/ArfBot.xml`. It refuses if the XML or `.project` is still dirty, if the stamp is a WIP `oldtag-N-gSHA[-dirty]` string, or if that git tag already exists on another commit.

6. Open the PR into `main`. After it merges, create the GitHub Release from the tag that already exists. Do not create a new tag on the merge commit — that tag is often not an ancestor of `dev`, which is why `git describe` on `dev` misses the latest release.

Headless (no popup):

```powershell
python Codesys\Scripts\RunCodesysScript.py --script Codesys\Scripts\CutPlcRelease.py --project Codesys\ArfBot.project --output Codesys\Scripts\CutPlcRelease.out.txt --no-ui --text-prompts -- RoiEditor
```

Preview the next prefix without CODESYS: `python Codesys\Scripts\PlcReleaseTag.py RoiEditor`

The HMI line on a real release then matches: `Installer v2.2026.38.0-RoiEditor  PLC v2.2026.38.0-RoiEditor`.

### Viewing diffs

Once set up, `git diff` automatically shows clean, human-readable diffs of the PLC code:

```bat
git diff HEAD~1 HEAD -- Codesys/ArfBot.xml
```

Changes to variable declarations, ST code, task configuration, and data types all show as clear line-by-line diffs. Internal CODESYS metadata that changes on every save is automatically stripped. When a declaration has `InterfaceAsPlainText`, the structured XML copy is omitted from the diff so GitHub Desktop does not show the same `sPlcVersion` (or other) edit twice.

## Reverting Changes

To revert the CODESYS project to a previous commit, check out the `.project` file and reopen it in CODESYS:

```bat
git checkout <commit-hash> -- Codesys/ArfBot.project
```

Then open `Codesys/ArfBot.project` in CODESYS. The XML is not used for reverting — it is a diff artifact only.

## Updating the Normalizer

If `codesys_xml_normalize.py` is updated (e.g. to strip new noise attributes), the git diff cache must be cleared so git re-processes existing files with the new script. Run this once from inside the repo:

```bat
git update-ref -d refs/notes/textconv/codesys-xml
```

## Files Reference

| File | Purpose |
|------|---------|
| `Codesys/ArfBot.project` | CODESYS project — source of truth, use for reverting |
| `Codesys/ArfBot.xml` | PLCopen XML export — use for readable git diffs |
| `Codesys/Scripts/PreparePlcCommit.py` | Daily helper: stamp `sPlcVersion` then export `ArfBot.xml` |
| `Codesys/Scripts/CutPlcRelease.py` | Release helper: popup/argv slug, stamp a clean CalVer tag, export XML |
| `Codesys/Scripts/TagPlcRelease.py` | After the stamp commit: annotated git tag from `sPlcVersion` in `ArfBot.xml` |
| `Codesys/Scripts/PlcReleaseTag.py` | CalVer tag helpers; CPython preview of the next tag |
| `Codesys/Scripts/StampPlcVersion.py` | Stamp-only (`GVL_Version.sPlcVersion` from git) |
| `Codesys/Scripts/archive/PLCOpenExport.py` | Archived: export-only PLCopen XML |
| `codesys-git-diff/codesys_xml_normalize.py` | Normalizer run by git before diffing |
| `codesys-git-diff/setup_codesys_git_diff.bat` | One-time machine setup script |
| `.githooks/pre-commit` | Enforces `.project` and `.xml` are committed together |
| `.gitattributes` | Tells git to use the normalizer for `.xml` files |
| `.github/workflows/plc-gate.yml` | PR check: XML changed, paired with `.project`, `sPlcVersion` bumped |
