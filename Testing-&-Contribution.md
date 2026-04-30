# Testing & Contribution

This page explains how to **test changes responsibly** and how to **contribute to the SW5e Module** in a way that respects the project’s workflow.

If you are making code changes, editing source compendium data, adjusting templates, or helping refine the module’s behavior, this page is meant to keep your work disciplined. The goal is not just to “make it work on your machine.” The goal is to make changes that are easier to review, safer to merge, and less likely to break existing content or active campaigns. Public project history shows the repo now includes contributor-facing guidance for local setup, developer workflow, and how to ask for a change, which makes this page a natural part of that same contributor path. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

## Who this page is for

Use this page if you are:

- changing runtime behavior in `scripts/` [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- editing templates, styles, or localization for user-facing behavior [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- modifying source compendium content in `packs/_source` and rebuilding output [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- touching migration, normalization, or compatibility-sensitive code [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- preparing a bugfix, feature contribution, or content correction for review [1](https://github.com/rotty3000/foundryvtt-dnd5e)

If you only want to create homebrew content for your own game, use [[Homebrew and Content Authoring]] instead.

## The most important rule

**Test the kind of thing you changed, in the environment the project expects, using the project’s supported workflow.** Public local-development notes added to the repo describe required Foundry / DND5e / lib-wrapper versions, a symlink workflow, safe edit locations, the distinction between `packs/_source` and generated packs, and the documented compendium build command `npm run build:db`. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

That means good testing is not just “open Foundry and click around.” It starts with using the right local setup and the right source/build flow.

## Read this before you contribute

The public development notes show the project added:

- a contributor-focused `docs/developer-guide.md` mapped around repo layout, runtime entrypoints, patch/template layers, pack tooling, release packaging, and conventions [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- a `docs/local-setup.md` guide covering local development workflow, safe edit locations, recommended tests, troubleshooting, and what to include when reporting issues [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- a “How To Ask For A Change” section with a copy/paste template for bug, feature, compendium, UI, and other requests [1](https://github.com/rotty3000/foundryvtt-dnd5e)

So before opening a PR or handing off a fix, contributors should be prepared to answer:

- what changed? [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- where was the source-of-truth edit made? [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- what was rebuilt? [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- what was tested? [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- what older or edge-case content was considered? [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)

## What counts as “tested”

A change is not really tested just because:

- the world loaded once [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- one happy-path click succeeded [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- a template rendered without obvious errors [1](https://github.com/rotty3000/foundryvtt-dnd5e)

A change is closer to “tested” when you have checked:

- the intended success case [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- at least one realistic edge case or failure-adjacent case [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- whether the change affects older content or migration-sensitive paths [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- whether the visible UI and the actual runtime behavior both match expectations [1](https://github.com/rotty3000/foundryvtt-dnd5e)

This matters because the public project history shows fixes repeatedly landing in areas where “it renders” was not enough, including DND5e compatibility, powercasting behavior, weapon templates, image/path cleanup, module-ID handling, migration, and starship runtime logic. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/packages/dnd5e/)[2](https://foundryvtt.com/article/package-management/)

## Baseline contributor workflow

A safe contribution workflow looks like this:

1. identify the feature area and likely layer first [1](https://github.com/rotty3000/foundryvtt-dnd5e)  
2. edit the **source-of-truth** location, not a generated artifact [1](https://github.com/rotty3000/foundryvtt-dnd5e)  
3. rebuild generated output if the change affects source content, using the supported pack build flow such as `npm run build:db` [1](https://github.com/rotty3000/foundryvtt-dnd5e)  
4. test in a local Foundry environment that matches the expected versions and workflow [1](https://github.com/rotty3000/foundryvtt-dnd5e)  
5. test both the primary success case and one or more meaningful edge cases [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)  
6. note anything migration-sensitive, compatibility-sensitive, or version-sensitive before handing the change off [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)  

This is not the fastest possible workflow, but it is much safer than testing only the obvious path.

## Test what actually changed

A useful rule is:

**match your tests to the layer you changed.**

### If you changed localization, labels, or terminology

Test that:

- the right labels appear in the right places [1](https://github.com/rotty3000/foundryvtt-dnd5e)[4](https://github.com/sw5e-foundry/sw5e/releases)
- nothing falls back to outdated terminology unexpectedly [1](https://github.com/rotty3000/foundryvtt-dnd5e)[4](https://github.com/sw5e-foundry/sw5e/releases)
- localized property labels or SW5e terminology still render correctly across the relevant UI surfaces [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/packages/dnd5e/)

This matters because the public history includes terminology/config updates and a later fix to pre-localize item property labels before use. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/packages/dnd5e/)

### If you changed templates, sheet layout, or styling

Test that:

- the correct data is present in the template context [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- the layout works in the expected sheet mode or actor state [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- the UI still behaves correctly when editing, not just when reading [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- the visual change did not hide or break a control that still matters at runtime [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)

This is especially important for areas like powercasting trackers and starship sheets, where public history shows UI changes tied directly to behavior and configuration. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)

### If you changed runtime patch logic

Test that:

- the expected behavior works in play, not just in data prep [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- the relevant actor/item types are actually exercising the new path [1](https://github.com/rotty3000/foundryvtt-dnd5e)[5](https://www.reddit.com/r/FoundryVTT/comments/xtg4ev/what_modules_should_i_install_a_recommend_module/)
- a nearby workflow was not accidentally broken by the patch [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)

Public history repeatedly shows patch-layer work across powercasting, properties, data-model handling, maneuver support, module-ID helpers, and starship runtime behavior, so patch changes should be treated as high-impact until tested. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://foundryvtt.com/packages/dnd5e/)

### If you changed source compendium data

Test that:

- the change was made in `packs/_source`, not only in built output [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- the pack rebuild completed successfully through the supported workflow [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- the built result is correct in Foundry, not just in source JSON [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- references, images, types, and labels still resolve correctly after build [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)

This is especially important because the public history shows active work on pack tooling, hierarchy mapping, compendium normalization, and path cleanup. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

## Test both fresh content and older content when it matters

The project’s public history makes it very clear that migration and normalization are not edge concerns. Recent development touched:

- legacy module-ID handling and runtime wrapper registration [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- compendium reference normalization and subclass/archetype remapping [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- legacy item-type remaps for powers, species, archetypes, and maneuvers [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- image/path migration fixes [1](https://github.com/rotty3000/foundryvtt-dnd5e)[6](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- world-conversion tooling and broader migration coverage for multiple document types [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- starship migration and legacy runtime support [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)

So if your change touches structure, types, references, or runtime assumptions, test both:

- a **freshly created** example [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- and an **older or migrated** example when possible [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)

If you only test new content, you may miss the hardest part of the problem.

## Feature-specific testing reminders

### Powercasting

Public history shows powercasting work spanning config initialization, dropped-item normalization, powerbook organization, point meters, NPC compatibility, temporary maximum support, a power-point config app, and sheet tracker changes. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

If you touch powercasting, test at least:

- a normal power-using character [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- an NPC or legacy-like case if the change affects pool behavior or derived levels [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- current/max/temp-related updates if you touched point handling [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- the UI path and the underlying behavior path, not just one of them [1](https://github.com/rotty3000/foundryvtt-dnd5e)

### Maneuvers / superiority

Public history shows maneuver alias support, superiority pool synchronization, and maneuver-specific compatibility work. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[4](https://github.com/sw5e-foundry/sw5e/releases)

If you touch maneuvers, test at least:

- that the item still behaves as a maneuver and not a generic feature [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- that actor-side maneuver or superiority behavior still reflects the expected pool/state changes [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- that older item-type variants still normalize or display correctly if your change touches type handling [1](https://github.com/rotty3000/foundryvtt-dnd5e)

### Weapon properties

Public history shows support and fixes for numeric item properties, Keen automation, Reload automation, limited Rapid/Burst handling, pre-localized property labels, and weapon-template fixes. [4](https://github.com/sw5e-foundry/sw5e/releases)[3](https://foundryvtt.com/packages/dnd5e/)[1](https://github.com/rotty3000/foundryvtt-dnd5e)

If you touch weapon properties, test at least:

- a known-good built-in weapon example [5](https://www.reddit.com/r/FoundryVTT/comments/xtg4ev/what_modules_should_i_install_a_recommend_module/)[4](https://github.com/sw5e-foundry/sw5e/releases)
- a numeric-property case if relevant [4](https://github.com/sw5e-foundry/sw5e/releases)
- any action/template behavior tied to the property path you changed [4](https://github.com/sw5e-foundry/sw5e/releases)[3](https://foundryvtt.com/packages/dnd5e/)
- labels and display text as well as actual use behavior [3](https://foundryvtt.com/packages/dnd5e/)[1](https://github.com/rotty3000/foundryvtt-dnd5e)

### Starships

Public history shows starship work crossing runtime support, crew deployment, skills, routing mechanics, sheet layout, movement/shield behavior, migration, and display fixes. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)[6](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

If you touch starships, test at least:

- the relevant **SotG** area or starship sheet path you changed [2](https://foundryvtt.com/article/package-management/)[6](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- a crew-aware scenario if the change affects roles, deployment, or rolls [2](https://foundryvtt.com/article/package-management/)[6](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)
- an operational scenario if the change affects routing, movement, systems, or shields [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- older ship content if the change could affect legacy normalization or migration behavior [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)

## A good regression mindset

One of the best habits a contributor can build is to stop asking only:

- “Did I fix my bug?” [1](https://github.com/rotty3000/foundryvtt-dnd5e)

and start asking:

- “What else uses this path?” [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- “What old content depends on this assumption?” [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- “What does this helper or normalization path protect me from?” [1](https://github.com/rotty3000/foundryvtt-dnd5e)

The project’s public history makes this especially important because many fixes were not isolated one-liners. They were part of larger compatibility, migration, or normalization efforts. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)

## What to include with a contribution

When you hand off a fix, open an issue, or prepare a change for review, include enough context that someone else can understand what you did without guessing.

At minimum, include:

- what feature area you changed [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- what files or layers were edited [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- whether source content was rebuilt [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- what environments or versions you tested against [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- what you tested manually [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- whether you checked any older or migrated content [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- what remains untested or uncertain, if anything [1](https://github.com/rotty3000/foundryvtt-dnd5e)

This aligns well with the public repo notes that added both local setup guidance and a “How To Ask For A Change” template for bug/feature/UI/compendium requests. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

## Good bug reports and change requests

A good report usually includes:

- exact **Foundry**, **DND5e**, and **SW5e Module** versions [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- whether the issue affects one document or many [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- whether the affected content is fresh, older, or migrated [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- steps to reproduce the problem clearly [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- whether a known-good built-in example behaves the same way or not [5](https://www.reddit.com/r/FoundryVTT/comments/xtg4ev/what_modules_should_i_install_a_recommend_module/)[4](https://github.com/sw5e-foundry/sw5e/releases)

That is much more useful than “this broke.”

## Contribution habits that help maintainers

These habits make contribution easier to review:

- keep changes scoped when possible [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- avoid editing generated artifacts unless the workflow explicitly requires it [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- do not reintroduce hardcoded module-ID or old-path assumptions that the repo has already worked to remove [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- call out migration-sensitive consequences early if your change touches content structure or references [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- mention if your fix depends on a specific version assumption or prerelease environment [2](https://foundryvtt.com/article/package-management/)[1](https://github.com/rotty3000/foundryvtt-dnd5e)

## When not to contribute a change yet

Hold off on submitting a change if:

- you only tested one happy path and nothing else [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- you changed generated compendium output without confirming the source edit path [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- you are not sure whether the issue is actually in code, content, or migration yet [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- the change clearly touches older content, but you never tested a migrated case [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)

Waiting a little longer and adding better testing is usually worth it.

## Related pages

Use these pages next depending on what you need:

- [[Developer Guide]] for the broader contributor workflow
- [[Developer Reference]] for quick lookup while working
- [[Troubleshooting]] if you are approaching the problem from the user symptom side
- [[Compatibility & Limitations]] if you need to think through version and migration boundaries
- [[Homebrew and Content Authoring]] if your work is content creation rather than module behavior changes

## Practical summary

If you want the shortest useful summary of this page, it is this:

- test in the **supported local workflow**, not a random shortcut; public repo notes explicitly document local setup, safe edit locations, and the pack build flow using `npm run build:db`. [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- test the **layer you changed** and at least one meaningful edge case, not just the happy path. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- if a change touches types, references, paths, or older data, assume **migration and normalization** are part of the job. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)
- include clear reproduction and testing notes when reporting or submitting work; the repo’s public development notes now include guidance for exactly that. [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- a good contribution is not just “fixed”; it is **understood, rebuilt if needed, tested responsibly, and explained clearly**. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://foundryvtt.com/article/package-management/)