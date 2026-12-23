<a id="top"></a>

![Stardrop Enhanced — Stardew Valley for Windows](assets/cover.svg)

<h1 align="center">Stardrop Enhanced</h1>

<p align="center">
  <strong>Give every farm its own mod list and a plan for the next season.</strong>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#walkthrough">Walkthrough</a> ·
  <a href="#windows">Windows</a> ·
  <a href="#recipes">Recipes</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="release_note.md">Release notes</a>
</p>

> [!NOTE]
> **Unofficial project · v1.4.0 “Harvest Ledger”**  
> Installer and portable packages for Windows 10 and 11.
> The sample data below comes from the bundled example files.

## Why Enhanced?

Your solo orchard has a new crop pack. Friday’s shared farm still uses last season’s recipes. Switching profiles is easy, but remembering which changes the host agreed to is harder.

**Stardrop Enhanced** is an independent Windows fork of [Floogen/Stardrop](https://github.com/Floogen/Stardrop).
The original project manages Stardew Valley mods with SMAPI, update checks and separate profiles.

The Enhanced edition builds its workflow around **Farm ledger**, **Porch check** and **Season branch**.

| Project detail | Selection |
| --- | --- |
| Target | Windows 10 and 11 · x64 |
| Edition | Enhanced |
| Release | [v1.4.0 · Harvest Ledger](release_note.md) |
| Formats | Installer EXE · Portable ZIP |
| Source license | [GNU GPL v3.0](https://github.com/Floogen/Stardrop/blob/development/LICENSE) |

<a id="highlights"></a>

## What the fork adds

![Farm ledger · Porch check · Season branch](assets/guide.svg)

### 01 · Farm ledger

**Attach a profile and a short change history to a farm nickname.**

Record the last session that reached the farm without errors.

> Two farms can use the same base profile and keep separate notes.

### 02 · Porch check

**Compare a guest manifest with the host list by SMAPI UniqueID.**

Flag different versions separately from mods missing on one side.

> The host decides whether a cosmetic difference matters for the session.

### 03 · Season branch

**Try a seasonal pack on a copy of the current profile.**

Pin shared dependencies until everyone has reviewed the new set.

> Return to the original list if the trial fails before loading the farm.

---

<a id="walkthrough"></a>

## Walkthrough

### Friday on Fern Hill

The values and names in this example come from the bundled sample.

| Pack | Host | Guest | Review |
| --- | --- | --- | --- |
| Orchard Core | 2.1 | 2.1 | Keep the shared dependency. |
| Honey Recipes | 1.4 | 1.3 | Agree on one version before joining. |
| Blue Porch | Off | 1.0 | Ask whether this is purely cosmetic. |
| Winter Crops | Trial | Off | Leave it on the solo branch. |

**What to check first**

Test the shared profile with a copy of the farm before ending a day.

**Where the example stops**

A matching UniqueID says nothing about differences in local configuration.

### Try the sample

Open [fern-hill.csv](assets/fern-hill.csv) in a spreadsheet or text editor.
This UTF-8 file contains two example records.

```csv
unique_id,host,guest,decision
Fern.OrchardCore,2.1,2.1,keep
Fern.HoneyRecipes,1.4,1.3,review
```

---

<a id="windows"></a>

## Windows packages

**Built for Windows x64.** Download the asset that matches your setup.

| Package | Asset |
| --- | --- |
| Installer | `Stardrop-Enhanced-1.4.0-win-x64-setup.exe` |
| Portable | `Stardrop-Enhanced-1.4.0-win-x64-portable.zip` |

SHA-256 checksums for both assets are listed in `SHA256SUMS.txt`.

### Before your first session

- **Required** · Stardew Valley with a working SMAPI setup.
- **Preparation** · Make a separate backup of the farm save and close the game.
- **First check** · Confirm that the current profile lists the same mod IDs as the last successful SMAPI session.

### Installer edition

Choose this for a regular setup on one PC.

1. Select the setup EXE for the version you intend to use.
2. Check the publisher and release source before opening the installer.
3. Choose the installation folder and follow the setup prompts.
4. Open **Stardrop Enhanced** from the Start menu.
5. Review the first-session checklist above.

### Portable edition

Choose this for a self-contained copy of the application folder.

1. Select the portable ZIP for the same release.
2. Extract the entire archive into a writable folder.
3. Keep the bundled resources alongside `Stardrop-Enhanced.exe`.
4. Open the application from the extracted directory.
5. Keep its local `Data` folder when moving the copy.

> [!TIP]
> Portable mode covers the application and its local preferences.
> External prerequisites and the files you work with remain separate.

### Where preferences belong

| Edition | Location |
| --- | --- |
| Installed | `%LOCALAPPDATA%\Stardrop-Enhanced\` |
| Portable | `.\Data\` |
| Exported reports | A folder you choose when saving |

---

<a id="recipes"></a>

## Session recipes

### Prepare a co-op night

1. Open Fern Hill and select the last working profile.
2. Import the guest list and group results by UniqueID.
3. Send the two unresolved items to the host for review.

### Test a season change

1. Duplicate the solo profile before adding the winter pack.
2. Read the required dependencies and start SMAPI to the title screen.
3. Check the log before opening a disposable copy of the farm.

### Return to the old list

1. Close the game and select the earlier ledger entry.
2. Locate any prior versions that are missing from disk.
3. Confirm the active list before opening the original farm.

### Keyboard shortcuts

| Shortcut | In the active workspace |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>1</kbd> | Pin the current farm |
| <kbd>Ctrl</kbd> + <kbd>2</kbd> | Compare a guest list |
| <kbd>Ctrl</kbd> + <kbd>3</kbd> | Open the seasonal copy |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>E</kbd> | Export the current review |
| <kbd>Esc</kbd> | Dismiss the open preview |

These shortcuts work in the Windows interface.
They apply when the workspace has focus and the cursor is outside a text field.

## Troubleshooting

### A pack appears twice

Two directories may contain the same UniqueID.

**Next step** · Inspect both manifests and move the unintended copy outside Mods.

### Guest list is empty

The guest exported a different profile.

**Next step** · Ask for the farm nickname and export time.

### A crop is missing

Its content pack may have failed to load.

**Next step** · Check the first relevant SMAPI warning before saving the day.

<a id="faq"></a>

## Frequently asked questions

<details>
<summary><strong>Does choosing a farm edit the save?</strong></summary>

The nickname links to a profile in the manager. Selecting it only changes the planned mod set.

</details>

<details>
<summary><strong>Must all players use every visual mod?</strong></summary>

Check that mod’s multiplayer guidance. The manifest shows differences without guessing which ones are harmless.

</details>

<details>
<summary><strong>Can I roll back a day with the ledger?</strong></summary>

No. A ledger entry restores a list of mods. Keep a separate save backup for the farm itself.

</details>

<details>
<summary><strong>Where can I find the original project?</strong></summary>

Visit [Floogen/Stardrop](https://github.com/Floogen/Stardrop).
The original authors maintain their own project and release schedule.

</details>

---

## Release checklist

The first Windows release is **Harvest Ledger**.
The following checks cover the release.

- [x] Confirm that the current profile lists the same mod IDs as the last successful SMAPI session.
- [x] Test the shared profile with a copy of the farm before ending a day.
- [x] Compare the exported columns with [the example file](assets/fern-hill.csv).
- [x] Check the installer on a clean Windows x64 profile.
- [x] Verify that the portable copy finds its preferences after a folder move.

### Beyond v1.4.0

Archive a one-page summary of the last successful multiplayer session for each farm.

## Feedback

Use the fork’s own issue tracker for edition-specific feedback.
Keep the report small enough for someone else to reproduce.

**Include these details**

Farm nickname, affected UniqueIDs, SMAPI version and the first relevant log message.

**Add the environment**

- Windows version and architecture
- Stardrop Enhanced version and package type
- Steps leading up to the discrepancy
- Expected result and observed result

Review attachments for account names, personal paths and unrelated data before sharing.

## Credits and licensing

The starting point for this fork is [Floogen/Stardrop](https://github.com/Floogen/Stardrop).
Credit belongs to Floogen and the upstream contributors for the original work.

**Upstream license** · [GNU GPL v3.0](https://github.com/Floogen/Stardrop/blob/development/LICENSE)

Keep the original notices and license text with the fork. Provide the corresponding source for distributed builds under the applicable GPL terms.

Stardrop Enhanced is an independent fork.
Its name and sample data do not imply endorsement by the upstream team.

---

<p align="center">
  <a href="#top">Back to top ↑</a> ·
  <a href="release_note.md">Release notes</a> ·
  <a href="https://github.com/Floogen/Stardrop">Original project ↗</a>
</p>
