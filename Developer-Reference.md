# Developer Reference

This page is a **quick-reference companion** to [[Developer Guide]].

Use this page when you already know you are working on the module and need a fast way to answer questions like:

- Where does this kind of change usually live? [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- What folder should I inspect first? [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://www.reddit.com/r/FoundryVTT/comments/xtg4ev/what_modules_should_i_install_a_recommend_module/)
- Am I looking at source content or generated output? [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- Is this likely a patch problem, template problem, migration problem, or content problem? [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/article/package-management/)

This is not a full contributor walkthrough. For that, use [[Developer Guide]] and the in-repo development docs. Public project history shows the repo now includes a contributor-focused `docs/developer-guide.md` and local setup guidance for that deeper workflow. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

## Purpose of this page

This page is meant to be:

- fast to scan [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- useful while coding or tracing a bug [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- focused on “where do I look?” and “what else does this change touch?” rather than step-by-step teaching [1](https://github.com/rotty3000/foundryvtt-dnd5e)

If you are brand new to the repo, read [[Developer Guide]] first.

## Core mental model

The SW5e Module is an **SW5E implementation for DND5e**, so most changes live at the boundary between:

- **FoundryVTT core**
- the **DND5e system**
- **SW5e-specific patches, templates, and content** [2](https://www.reddit.com/r/FoundryVTT/comments/xtg4ev/what_modules_should_i_install_a_recommend_module/)[1](https://github.com/rotty3000/foundryvtt-dnd5e)

When debugging or implementing a change, do not ask only “what file is wrong?” Ask:

- is the problem in **data preparation**? [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/article/package-management/)
- **rendering / templates**? [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- **localization / config**? [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://www.reddit.com/r/FoundryVTT/comments/xtg4ev/what_modules_should_i_install_a_recommend_module/)
- **migration / normalization**? [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/article/package-management/)
- **compendium source data**? [1](https://github.com/rotty3000/foundryvtt-dnd5e)

## Repo map

**`scripts/`**  
Runtime logic, patch layers, hooks, migrations, feature mechanics, and application code live here. Public development history repeatedly references files in `scripts/module.mjs`, `scripts/patch/*`, migration files, and feature-specific runtime files such as powercasting and starship routing logic. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**`templates/`**  
Handlebars templates for sheets, apps, trackers, and sheet-layer UI live here. Public history references template work for power-point config UI, powercasting trackers, and starship sheet layers and layouts. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**`styles/`**  
Module CSS and visual support for sheet/app changes live here. Public development notes reference style changes for power-point UI, starship sheet UI, and image/path-related cleanup. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**`languages/`**  
Localization and terminology changes live here. Public history references SW5E terminology changes, power-related labels, and pre-localization fixes for item property labels. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[4](https://github.com/sw5e-foundry/sw5e/releases)

**`packs/_source/`**  
Editable source content for compendium data lives here. Public local-development notes explicitly distinguish `packs/_source` from generated packs, and later pack-tooling work reinforces that source-first workflow. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Generated `packs/`**  
Built pack output lives here. Public development notes and pack-compiler changes show that generated packs are the result of the supported compendium build pipeline, not the preferred long-term editing location. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**`utils/`**  
Support utilities, especially pack-building and normalization helpers, live here. Public history references pack compiler changes, hierarchy mapping helpers, reference normalization, and source-file discovery helpers in this area. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

## Source of truth rules

**Edit source content, not generated output.** Public local-development notes explicitly distinguish `packs/_source` from generated packs and document a compendium build workflow around `npm run build:db`. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Prefer helper-based resolution over hardcoded IDs or old paths.** Public history shows the project had to fix hardcoded `sw5e` module-ID assumptions and introduced module-support helpers to resolve runtime IDs safely. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Assume migration matters if the feature touches existing content.** Public development history shows active migration and normalization work across item types, compendium references, paths, images, world conversion, and starships. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/article/package-management/)

## Quick routing: where should this change go?

**Label, wording, terminology, or visible text**  
Check `languages/`, relevant templates, and any config-prep code that localizes or renames DND5e concepts into SW5E terminology. Public history shows SW5E terminology work in localization/config and later pre-localization fixes for item property labels. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[4](https://github.com/sw5e-foundry/sw5e/releases)

**Sheet layout or visible structure**  
Check templates first, then the render/prep layer that supplies those templates. Public history shows sheet-facing work across starship templates, powercasting trackers, and feature-layer rendering. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Behavior changed, but the sheet looks fine**  
Check patch and runtime files before blaming the template. Public history shows many issues were solved in patch logic, hooks, model prep, or feature mechanics rather than in markup alone. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/article/package-management/)

**Content exists in the compendium but behaves wrongly**  
Check source data, normalization helpers, and whether the change requires a rebuild of generated packs. Public history shows repeated work on compendium normalization, item-type remaps, hierarchy mapping, and pack compiler behavior. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Older content breaks but new content works**  
Check migration and normalization paths first. Public history shows legacy item remaps, compendium-reference normalization, world conversion tooling, image/path migration, and starship migration support. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/article/package-management/)

## Runtime touchpoints

**Module entrypoint**  
`scripts/module.mjs` is a key runtime entrypoint. Public development history references integrating feature patches there, including starship routing support. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Patch layer**  
`scripts/patch/*` is where many DND5e-to-SW5E behavior changes are introduced or extended. Public history references work in powercasting, properties, dataModels, config, proficiency, maneuvers, and starship-related patch files. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Migration layer**  
Migration files matter whenever content structure, module IDs, image paths, or legacy data shapes change. Public history shows broad migration work across items, worlds, Journal Entries, Roll Tables, macros, and starships. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/article/package-management/)

**Application / app layer**  
Custom apps and config dialogs live in application-related scripts and templates. Public history references the PowerPointConfigApp and the legacy world conversion app as concrete examples. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

## Feature hotspots

**Powercasting**  
Expect changes to involve config initialization, runtime prep, item-drop normalization, tracker UI, dialog/config app support, legacy NPC field recovery, and actor-sheet mounting logic. Public history shows all of those areas were touched during powercasting work. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Maneuvers / superiority**  
Expect type-handling, model registration, actor integration, pool sync, and migration concerns. Public history shows work on module-type aliases, superiority synchronization, and maneuver-specific support logic. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[4](https://github.com/sw5e-foundry/sw5e/releases)

**Weapon properties**  
Expect a mix of localization, property patches, item data, and sometimes attack/template behavior. Public history shows support for numeric item properties, Keen automation, Reload automation, Rapid/Burst behavior in certain action setups, label pre-localization, and attack-template fixes. [4](https://github.com/sw5e-foundry/sw5e/releases)[5](https://foundryvtt.com/packages/dnd5e/)[1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Starships**  
Expect broad surface area: sheet structure, runtime prep, crew deployment, skills, routing, movement/shield behavior, templates, and migration. Public history shows work across starship runtime support, routing mechanics, sheet UI, crew/weapons templates, and legacy normalization. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/article/package-management/)[6](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

**Compendium content**  
Expect source data, normalization, image/path hygiene, and build-pipeline considerations. Public history shows classic-level pack compiler changes, hierarchy mapping, reference normalization, and content-path updates. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

## Module identity and path reference rules

The project has already had to solve module-ID drift and older-path issues. Public history shows:

- some files previously assumed the hardcoded module ID `sw5e` and had to be updated to resolve the actual runtime module ID `sw5e-module` safely [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- `module-support.mjs` was introduced to centralize module-ID and normalization helpers [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- image and content paths were updated to use `sw5e-module` paths instead of older values [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Reference rule:** if a helper already exists for module ID, compendium UUID normalization, or path rewriting, use it instead of introducing a new direct string.

## Compendium and content reference rules

The module ships a large structured compendium set, including packs for powers, weapons, maneuvers, species, classes, starship content, and rules-reference journals such as weapon and armor properties. [2](https://www.reddit.com/r/FoundryVTT/comments/xtg4ev/what_modules_should_i_install_a_recommend_module/)

That means:

- content bugs are often **data-shape** problems, not only UI bugs [4](https://github.com/sw5e-foundry/sw5e/releases)[1](https://github.com/rotty3000/foundryvtt-dnd5e)
- content changes may require **rebuilds**, not just edits in one visible file [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- when tracing behavior, compare a broken item to a known-good compendium example first [4](https://github.com/sw5e-foundry/sw5e/releases)[2](https://www.reddit.com/r/FoundryVTT/comments/xtg4ev/what_modules_should_i_install_a_recommend_module/)

## Build and local workflow reminders

Public local-development notes added to the repo describe:

- required Foundry / DND5e / lib-wrapper versions for local development [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- a symlink-based local module workflow [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- `npm run build:db` for compendium generation [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- safe edit locations, recommended tests, and troubleshooting guidance [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Reference rule:** if your change touches source content, plan for a build step and test the built result in Foundry.

## Legacy-sensitive change checklist

Before merging or packaging a change, ask:

- Does this affect only fresh content, or also migrated content? [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/article/package-management/)
- Does this touch old module IDs, old paths, or old compendium references? [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- Does this change require migration or normalization support? [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/article/package-management/)
- Does this require rebuilding packs? [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- Does a template change also require prep-layer or patch-layer changes? [1](https://github.com/rotty3000/foundryvtt-dnd5e)

If you cannot answer those clearly, you probably are not done reviewing the impact yet.

## Quick debugging checklist

When debugging a module issue, move in this order:

1. classify the issue as **runtime**, **template**, **localization**, **content**, or **migration** first [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/article/package-management/)
2. compare against a known-good built-in example when possible [4](https://github.com/sw5e-foundry/sw5e/releases)[2](https://www.reddit.com/r/FoundryVTT/comments/xtg4ev/what_modules_should_i_install_a_recommend_module/)
3. inspect the source-of-truth location before touching generated output [1](https://github.com/rotty3000/foundryvtt-dnd5e)
4. test both the visible UI result and the actual in-play/runtime behavior [1](https://github.com/rotty3000/foundryvtt-dnd5e)
5. if the issue involves older content, assume migration may be involved until proven otherwise [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/article/package-management/)

## Related pages

Use these pages next depending on what you need:

- [[Developer Guide]] for the broader contributor walkthrough
- [[Testing & Contribution]] for expectations around testing, reporting, and submitting work
- [[Troubleshooting]] if you are approaching the issue from the user-facing symptom side
- [[Homebrew and Content Authoring]] if your task is content creation rather than module behavior changes

## Practical summary

If you want the shortest useful summary of this page, it is this:

- `scripts/` = runtime, patches, migrations, feature logic [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- `templates/` = UI structure [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- `languages/` = terminology and labels [1](https://github.com/rotty3000/foundryvtt-dnd5e)[4](https://github.com/sw5e-foundry/sw5e/releases)
- `packs/_source/` = editable source content; built packs are output, not usually the long-term edit target [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- use helper-based module-ID and normalization paths, because the project has already had to solve legacy `sw5e` vs `sw5e-module` issues [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- if a feature touches older content, migration and normalization are part of the change whether you planned for them or not [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/article/package-management/)