# Developer Guide

This page is for contributors who want to **change the SW5e Module itself**, not just use it.

If you are trying to understand where code lives, how the module hooks into Foundry and DND5e, where to make a change, how compendium data is built, or how to test your work without creating a mess, start here.

This guide is written for the **active development direction of the project**, and it should be read alongside the project’s own development materials in the repository. Public project history shows that `docs/developer-guide.md` was added as a contributor-focused guide, and that the README now points developers toward local setup guidance as well. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

## Who this page is for

Use this page if you want to:

- understand the repo structure before editing anything [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- find the right file or layer for a change [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- build or rebuild compendium content safely [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- test changes in a local Foundry environment [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- avoid breaking compatibility, migration paths, or generated content [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)

If you only want to create custom content inside the module’s existing workflows, use [[Homebrew and Content Authoring]] instead.

## What this guide assumes

This page assumes you already understand the difference between:

- **FoundryVTT core**
- the **DND5e system**
- the **SW5e Module**

The project README describes the SW5e Module as an **SW5E implementation of the system as a module for DND5e**, which is the most important architectural starting point for any contributor. [2](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)

That means you are not working in a vacuum. Most changes in this repo live at the boundary between:

- Foundry application and document behavior [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- DND5e data models, sheets, and configuration objects [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- SW5e-specific patches, templates, compendiums, and migration logic [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)

## Read this before you edit anything

The safest first rule for contributors is:

**figure out what layer you are actually changing before you start coding.**

The public development notes for the new developer guide say it maps:

- the **repo layout**
- **runtime entrypoints**
- **patch/template layers**
- the **compendium build pipeline**
- **npm scripts**
- **common change routing**
- **typical developer workflows**
- **release packaging**
- and **project conventions** [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

That is a strong hint about how this project should be approached. Do not start by asking “what file should I open first?” Start by asking:

- is this a **runtime behavior** problem? [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- a **sheet/template/UI** problem? [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- a **data model / patch** problem? [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)
- a **migration / normalization** problem? [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)
- or a **compendium source / build** problem? [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

If you answer that first, you will usually save yourself a lot of wasted time.

## Development setup at a glance

Public local-development notes added to the repo describe a **Local Development** section in the README and a `docs/local-setup.md` guide that covers:

- required **Foundry**, **DND5e**, and **lib-wrapper** versions [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- a **symlink workflow** for local module development [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- the difference between `packs/_source` and generated packs [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- the compendium build workflow using `npm run build:db` [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- common commands, recommended tests, troubleshooting, and what information to include when reporting issues [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

That means your local setup should be treated as a real part of the workflow, not an afterthought.

A safe mental model is:

- your repo is where you **edit source content and code** [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- your local Foundry environment is where you **test runtime behavior** [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- the compendium build step is what turns editable source content into **generated pack data** [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

## Repo structure: how to think about it

The public repo tree and developer-guide summary support thinking about the project in a few major layers:

- `scripts/` for runtime patches, hooks, migrations, and feature logic [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[2](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)
- `templates/` for Handlebars-driven sheet and app UI layers [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- `styles/` for module-specific presentation and sheet styling [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- `languages/` for localization and SW5e terminology changes [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[2](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)
- `packs/_source/` for editable source content that is meant to be compiled into packs [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- generated `packs/` output for the packaged compendium data used by the module [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- `utils/` for support code, including pack-building helpers and normalization logic [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

Do **not** treat all folders equally. Some are source-of-truth editing locations, and some are generated or runtime-facing results.

## Source packs vs generated packs

This is one of the most important contributor concepts in the whole repo.

The local development notes explicitly call out the distinction between:

- `packs/_source`
- and **generated packs** [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

That means you should not casually edit generated pack output and expect that to be a durable development workflow. The project’s development guidance and newer pack-tooling changes both point toward a source-first workflow where content is edited in source form and then rebuilt through the pack pipeline. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

If you remember only one thing from this section, make it this:

**edit the source, then rebuild the pack.**

## Compendium build workflow

Public development notes added in March 2026 say the local setup docs include the compendium build workflow using:

- `npm run build:db` [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

Those same development notes also show that the pack compiler was later updated to use **classic-level**, replacing older pack-writing behavior with a more resilient `ClassicLevel`-based pack writer and added helper functions for hierarchy mapping, source-file discovery, embedded handling, and icon-path normalization. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

That tells contributors two things:

- pack building is an intentional, supported part of development, not a side task [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- and the project has already invested in making pack generation more reliable, so you should use the supported build path instead of improvising your own workflow [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

## Runtime entrypoints and patch layers

The new developer-guide summary says the guide maps the project’s **runtime entrypoints** and **patch/template layers**, and the public development history repeatedly references changes in `scripts/module.mjs`, `scripts/patch/*`, and feature-specific patch files. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

A practical way to think about the runtime layer is:

- **entrypoint code** decides what gets registered or patched at load time [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- **patch files** adapt DND5e or Foundry behavior into SW5e behavior [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)
- **template files** shape the UI that users actually see on sheets and apps [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

So if a bug is “the sheet looks wrong,” that does not automatically mean the template is the only place to look. It may be:

- a template issue [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- a render-layer data issue [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- or an upstream patch/preparation issue that is handing the template bad data [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)

## Common change routing

The public description of `docs/developer-guide.md` says it covers **common change routing**, which is exactly the right way to frame work in this repo. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

Here is the practical version of that idea:

**If you know the kind of change, you can usually predict the layer.**

Examples:

- **Sheet text, labels, and wording** often point to localization files, template copy, or UI-prep code. Public history includes label and terminology work in `languages/en.json` and related config patches. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[2](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)
- **Powercasting behavior** usually points to powercasting patches, power-point UI, related templates, and sometimes migration or config normalization. Public history shows substantial work in `scripts/patch/powercasting.mjs`, sheet tracker templates, and power-point config app files. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- **Weapon property behavior** may involve property patches, config/localization, item setup, and sometimes attack/template behavior. Public history shows work in property patches, label localization, and weapon template fixes. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[4](https://github.com/rotty3000/foundryvtt-dnd5e)
- **Starship behavior** often crosses templates, sheet render logic, routing logic, runtime data prep, and migration support. Public development notes show that starship work touched routing mechanics, starship sheet UI, crew/weapons templates, movement adjustments, and legacy conversion support. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)
- **Compendium/content bugs** may be source-data issues, normalization problems, build-pipeline issues, or pack-reference problems. Public history includes multiple normalization passes and pack-tooling updates to address exactly those areas. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)

When in doubt, trace the workflow from the user-facing symptom backward.

## Module identity and compatibility work

A contributor should understand that the project has already gone through important **module identity** and **compatibility** changes.

Public development history shows that:

- wrappers were failing because some files still used the hardcoded module ID `sw5e` even when Foundry loaded the module as `sw5e-module` [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- the project added `module-support.mjs` helpers to resolve the actual runtime module ID and support old/new IDs safely [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- `module.json` was updated so the module ID became `sw5e-module` [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- settings registration and multiple normalization helpers were updated to use dynamic module-ID helpers instead of hardcoded IDs [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

That means contributors should avoid introducing new hardcoded assumptions about:

- the module ID [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- old pack references [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- old compendium UUID patterns [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- or older `sw5e` pathing where helper-based resolution already exists [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

## Migration and normalization are first-class concerns

If you are editing this module, you need to respect migration.

Public development history shows active work on:

- compendium reference normalization [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- subclass/archetype remapping [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- legacy item-type remaps for powers, species, archetypes, and maneuvers [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- image-path and module-path cleanup [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- expanded migration coverage for Journal Entries, Roll Tables, macros, and world conversion workflows [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- starship migration and legacy runtime support [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)

So when you make a structural change, do **not** only ask “does this work on a fresh item?” Also ask:

- what happens to older world content? [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- what happens to compendium references? [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- what happens to existing packs or migrated actors? [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)

If you skip those questions, you are only solving half the problem.

## Typical workflow for making a change

A safe contributor workflow, consistent with the project’s public development notes, looks like this:

1. identify the **feature area** and likely layer first [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)  
2. confirm whether the change belongs in code, templates, localization, migration, or source content [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)  
3. edit the **source-of-truth** location, not a generated artifact [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)  
4. rebuild compendium output if the change affects source pack data using the documented build flow [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)  
5. test in a local Foundry environment that matches the expected development versions [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)  
6. test both the obvious success case and at least one legacy or edge case if migration-sensitive behavior is involved [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)  
7. only then package or submit the change [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

That workflow is not glamorous, but it is the one most likely to avoid regressions.

## Testing expectations

The local development notes added to the repo specifically mention **recommended tests**, troubleshooting guidance, and what information should be included when reporting issues. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

From the public development history, a contributor should expect to test at least these kinds of things when relevant:

- **fresh content** and **older/migrated content** when touching migration-sensitive systems [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- **sheet rendering** and **actual runtime behavior** when touching templates or UI-prep code [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- **compendium output** when editing source packs or normalization logic [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- **module ID / path behavior** when touching references, asset paths, or wrapper registration [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- **starship-specific workflows** carefully, because that area has active ongoing development and layered runtime behavior [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)

## Release packaging and contributor discipline

The public description of `docs/developer-guide.md` says it covers **release packaging** and **project conventions**, which is important because this is not just a loose folder of files. It is an actively maintained module with a real packaging and release process. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

That means contributors should avoid:

- editing generated outputs without understanding the source pipeline [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- hardcoding assumptions that recent compatibility work has already removed [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- making UI changes without checking the related prep, migration, or data-model layer [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)
- shipping a change that only works for newly created content if the feature area has legacy support concerns [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)

## If you are touching specific feature areas

Use these rules of thumb.

**Powercasting**  
Expect to touch more than one layer. Public history shows powercasting work across config initialization, drop/create normalization, sheet UI, tracker templates, power-point config apps, NPC compatibility, and legacy field recovery. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

**Maneuvers / superiority**  
Expect type-handling, data-model, UI, and migration concerns. Public development notes show support for both legacy and current maneuver type names, plus superiority synchronization work. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

**Starships**  
Expect broad surface area. Public history shows starship work crossing runtime support, crew deployment, routing mechanics, sheet layouts, templates, movement adjustments, migration, and display/UI cleanup. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)

**Compendium and content structure**  
Expect normalization and build-pipeline concerns, not just “change a JSON and move on.” Public history shows multiple improvements to pack compilation, hierarchy mapping, reference normalization, and source conversion. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

## When to stop using this page

This page is meant to orient you.

After this, your next stop should usually be one of these:

- the project’s in-repo `docs/developer-guide.md` for the contributor map referenced in public history [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- local setup guidance for build, symlink, and testing workflow [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- [[Developer Reference]] for more compact lookup-style information
- [[Testing & Contribution]] for contribution expectations and submission discipline

## Practical summary

If you want the shortest useful summary of this page, it is this:

- the SW5e Module is an **SW5E-on-DND5e** module, so most development work sits at the boundary between Foundry, DND5e, and SW5e patches/templates/content. [2](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)[1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- the project’s active development docs point contributors toward **repo layout**, **runtime entrypoints**, **patch/template layers**, the **compendium build pipeline**, **npm scripts**, **release packaging**, and **project conventions**. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- edit **source-of-truth locations**, not generated artifacts, and use the documented pack build flow such as `npm run build:db` when source content changes. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- respect **migration, normalization, and module-ID compatibility** work, because the public history shows those are major project concerns, not edge cases. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/releases)
- if you identify the correct layer first, most changes in this repo become much easier to route and test. [1](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)