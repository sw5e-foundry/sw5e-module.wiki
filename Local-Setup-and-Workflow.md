# Local Setup and Workflow

This guide is for working on the `sw5e-module` repository **without needing a programming background**.

This page focuses on the **practical local workflow**:

- where the module lives in Foundry
- which folders are safe to edit
- how to create a junction on Windows
- when to rebuild compendium data
- what commands you will use most often
- what to check if a change does not show up

For broader project structure and contributor expectations, use:

- [[Developer Guide]]
- [[Developer Reference]]
- [[Testing & Contribution]]

## What this repo targets

Unless a task says otherwise, assume this repo is being worked on with:

- Foundry VTT `13.351`
- `dnd5e` `5.2.5`
- `lib-wrapper` enabled in the test world

## Where the module usually lives

Foundry loads modules from its `Data/modules/` folder.

On Windows, the default Foundry `Data` folder is usually under `%localappdata%/FoundryVTT/Data`, but your installation may use a different location.

If you are using a junction or symlink, the repository itself can stay in a normal working folder while still appearing to Foundry as:

```text
Data/modules/sw5e-module
```

## Junction creation on Windows

If you want to keep the GitHub repository in a normal working folder and still have Foundry load it as a module, a **junction** is usually the easiest setup.

**What you are doing:**

- keeping the real repository in your normal GitHub or working folder
- creating a junction inside Foundry's `Data/modules/` folder
- making Foundry think the repo is located at `Data/modules/sw5e-module`

**Example layout:**

```text
Real repo:
C:\Users\YourName\Documents\GitHub\sw5e-module

Foundry module path:
C:\Users\YourName\AppData\Local\FoundryVTT\Data\modules\sw5e-module
```

**How to create the junction:**

1. Close Foundry if it is open.
2. Make sure there is **not already** a normal folder at `Data/modules/sw5e-module`.
3. Open **Command Prompt**.
4. Run a command like this:

```bat
mklink /J "C:\Users\YourName\AppData\Local\FoundryVTT\Data\modules\sw5e-module" "C:\Users\YourName\Documents\GitHub\sw5e-module"
```

**What this command means:**

- the **first path** is where Foundry expects the module to be
- the **second path** is where your real GitHub working folder lives

**If the command works,** Windows will report that a junction was created.

**If Windows refuses the command:**

- double-check both paths
- make sure the target folder already exists
- make sure the Foundry-side folder does **not** already exist as a normal folder
- try reopening Command Prompt as **Administrator** if needed

**How to verify it worked:**

- open `Data/modules/`
- you should see `sw5e-module`
- opening that folder in File Explorer should take you into your real repository files

**How to remove the junction later:**

Delete the junction from the Foundry `Data/modules/` folder like a normal folder entry.

That removes the **junction only**. It does **not** delete the real repository folder unless you delete that separately.

## What the separate `sw5e` folder is

The separate `sw5e` folder is a **reference system folder** for older Foundry compatibility.

Treat it as **read-only reference material** while working on this module.

For work related to this repository, only edit files inside `sw5e-module`.

## Safe places to edit

These folders are normal places to make changes:

- `packs/_source/` for compendium source data
- `scripts/` for module behavior and compatibility patches
- `applications/` for custom application code
- `templates/` for sheet or UI templates
- `styles/` for CSS styling
- `languages/` for localization text
- `icons/` for images and assets
- `README.md` and `docs/` for documentation

## Do not edit these by hand

- `packs/` because it is generated output
- `node_modules/` because it is installed automatically
- the separate `sw5e` reference folder unless you intentionally start a different project

The most important rule is:

- edit `packs/_source/`
- build into `packs/`

## `packs/_source` vs `packs`

`packs/_source/` contains editable JSON files. This is where compendium changes should be made.

`packs/` contains generated compendium databases used by Foundry. These files are rebuilt from `packs/_source/` and are ignored by git on purpose.

If you change a compendium item and do not rebuild, Foundry will still be using the old generated data.

## Normal workflow

**If you change compendium content**

1. Edit the relevant file in `packs/_source/`.
2. Run `npm run build:db` from the `sw5e-module` folder.
3. Reload Foundry.
4. Open the affected compendium entry and confirm the change appears in the world.

**If you change code, templates, styles, or localization**

1. Edit the relevant file in `scripts/`, `applications/`, `templates/`, `styles/`, or `languages/`.
2. Reload Foundry.
3. Test the feature that was changed.

You usually do **not** need `npm run build:db` for code-only changes unless those changes also depend on updated compendium data.

## Commands you will use

**`npm install`**

Installs the tools used by this repo.

It also runs a compendium build automatically after install.

**`npm run build:db`**

Builds the editable compendium JSON in `packs/_source/` into Foundry-ready compendium data in `packs/`.

**`npm run build:json`**

Extracts built compendium data back into JSON source files.

**`npm run build:clean`**

Cleans and normalizes compendium source data.

## Quick testing assumptions

Unless a task says otherwise, the default test setup should be:

- Foundry VTT `13.351`
- `dnd5e` `5.2.5`
- `lib-wrapper` installed and enabled
- a normal test world using the standard `dnd5e` sheets

If you also use other sheet modules or UI modules, mention that when reporting problems because they can change how the module behaves.

## Recommended quick checks

After changes, the most useful things to verify are:

- the module loads without startup errors
- actors and items open normally
- powers and maneuvers appear in the expected sheet areas
- compendium entries open and import correctly
- any edited item, class, feat, species, or monster shows the expected data in Foundry

For broader testing expectations and contribution discipline, use [[Testing & Contribution]].

## Troubleshooting

**`lib-wrapper` is missing**

If `lib-wrapper` is not installed or not enabled, some module patches may not work correctly.

Install it and enable it in the world before testing.

**Wrong Foundry or `dnd5e` version**

This repo is being maintained for Foundry `13.351` and `dnd5e` `5.2.5`.

If your local versions do not match, odd bugs may be version mismatch issues instead of real module bugs.

**I edited something but nothing changed in Foundry**

If you changed a file under `packs/_source/`, run `npm run build:db` and then reload Foundry.

If you changed code or templates, reloading the Foundry page is usually enough.

**I am not sure which file to edit**

Use this shortcut:

- compendium entry change -> `packs/_source/`
- sheet behavior change -> `scripts/` or `applications/`
- visible layout change -> `templates/` or `styles/`
- wording or labels -> `languages/`

For a broader “where does this kind of change usually live?” map, use [[Developer Reference]].

## What to include when requesting help

When asking for help with this repo, include:

- what you were trying to change
- the compendium entry, actor, item, or feature involved
- what you expected to happen
- what actually happened
- whether you already ran `npm run build:db`
- whether the problem happens in a plain `dnd5e` world with only `lib-wrapper` and this module enabled

That information usually saves time and avoids guesswork.

## Change request template

You can paste this into chat and fill it in:

```text
Type of request: bugfix / feature / compendium update / UI change

What I want changed:

Where it shows up in Foundry:

What I expected to happen:

What happened instead:

Files or compendium entries involved, if known:

Did I run `npm run build:db` after changing compendium data? yes / no / not sure

Does this still happen with only `dnd5e`, `lib-wrapper`, and `sw5e-module` enabled? yes / no / not sure

Anything else that seems relevant:
```

If you are not sure about some answers, that is fine. Even partial information is usually enough to get started.