# Troubleshooting

This page is here to help when the **SW5e Module for FoundryVTT** is not behaving the way you expected.

The goal is not to overwhelm you with technical language. Instead, this page helps you narrow the problem down, check the most likely causes first, and decide whether you are dealing with:

- a version mismatch
- a setup issue
- a content issue
- an older migrated actor or item
- or a real module bug

The SW5e Module is actively developed, and the public release history shows fixes and changes across multiple feature areas, including powers, sheet behavior, weapon/property handling, starships, migration, and image/path issues. [1](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[2](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## What this page covers

This page will help you:

- check the most common causes of module problems first
- recognize several known categories of issue shown in the project’s public history
- gather useful information before asking for help
- decide whether the problem belongs to the SW5e Module, the DND5e system, or FoundryVTT core

If your question is really about **FoundryVTT core functionality**—such as scenes, tokens, permissions, user roles, journals, or general system setup—use the **Foundry Discord**, **Baileywiki**, or **Encounter Library** instead.

## Start here first

Before digging into a specific symptom, check these five things:

1. your **FoundryVTT version**
2. your **DND5e system version**
3. your **SW5e Module version**
4. whether you are using a **public release** or testing work in progress
5. whether the problem is happening on **one item/actor** or **across the whole world**

This is the best place to start because the public project history clearly shows that compatibility and behavior have changed over time, including moves from DND5e 4.x compatibility to later 5.2.x-related fixes and continued prerelease development afterward. [1](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[2](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## The most important rule

Always check the project’s **README** and **Release Notes** before assuming a guide matches your exact setup. The public README and release history both show compatibility expectations, installation guidance, and version-by-version changes that can directly affect behavior. [2](https://github.com/rotty3000/foundryvtt-dnd5e)[1](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)

If something in the wiki does not match what you see on screen, a version difference is one of the first things to rule out.

## A fast way to classify the problem

When something goes wrong, ask yourself which of these feels most true:

- **“This only affects one custom item or actor.”**  
  That often points to a setup or content issue rather than a module-wide bug.

- **“This changed after an update.”**  
  That often points to compatibility, migration, or a behavior change between releases. Public notes show multiple release-era changes in powercasting, starships, item properties, currencies, and migration behavior. [1](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

- **“This is happening everywhere.”**  
  That may point to compatibility problems, missing dependencies, or a broader module issue.

- **“This seems like a normal Foundry question, not an SW5e question.”**  
  That likely belongs to general Foundry support instead.

That simple sorting step saves a lot of time.

## If the problem started after updating

If the issue began after installing a newer version of the module, DND5e, or FoundryVTT, do these checks first:

- confirm the versions are meant to work together
- review the most recent release notes
- check whether the behavior you are seeing sounds like something that changed intentionally
- if the world contains older actors, items, or starships, inspect them carefully before assuming the update “broke everything”

This matters because the public project history includes real migration and compatibility work across multiple areas, including DND5e compatibility fixes, powercasting changes, starship migration/normalization, image-path cleanup, and module-ID-related adjustments. [1](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## Common issue category: powers and resource tracking

If your issue involves **Force powers**, **Tech powers**, **Force Points**, **Tech Points**, or related powercasting behavior, start with these checks:

- confirm the actor is actually a power-using actor
- confirm the expected powers are attached to that actor
- confirm your versions match the workflow the guide assumes
- compare the actor to another known-good actor if possible

This is an important troubleshooting category because public release history shows repeated work in this area, including power point display changes, fixes for dropping powers onto powercasters, powercasting card fixes, editable power-point UI improvements, support for temporary maximum points, and fixes for current-point save drift or post-bonus max handling. [1](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[2](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

### Signs you may be dealing with a power/resource issue

You may be in this category if:

- powers do not appear where you expect
- power resources do not display correctly
- current or maximum points do not save correctly
- a power seems attached but does not behave like a powercasting item
- the UI looks partially present but not fully usable

The public history supports all of those as believable troubleshooting categories because powercasting and point handling have received multiple targeted fixes over time. [1](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## Common issue category: maneuvers and superiority-style behavior

If the issue involves **maneuvers**, **superiority dice**, or maneuver-related sheet behavior, compare the actor or item to a known working example first.

Public history shows the module has had specific maneuver and superiority support, including early maneuver support, later compatibility handling for maneuver item types, and superiority pool synchronization work. That means a maneuver problem may be caused by either version differences or by an item not being set up as the module expects. [2](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

Start by checking:

- whether the item is really a maneuver and not a generic feat
- whether the actor is expected to have maneuver support
- whether the problem appears on one actor only or across multiple actors

## Common issue category: weapons and item properties

If your problem involves a weapon, attack behavior, or a property such as **Keen**, **Reload**, **Rapid**, or **Burst**, check the item itself before assuming the sheet is broken.

This is one of the clearest lessons from the public changelog. Over time, the module has included support for SW5e item properties, numeric property values, Keen automation, Reload automation, limited Rapid/Burst behavior tied to item action setup, fixes for compendium weapons with wrong properties, localization for property labels, and fixes for weapon templates on attacks. [2](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

### What to check first for weapon/property issues

- confirm the weapon actually has the expected property
- check whether the property includes a numeric value
- compare the item to a similar compendium weapon
- check the weapon’s action setup if the behavior depends on use configuration
- check whether the issue is really about the item, not the actor sheet

If a built-in example works and your custom version does not, the problem is often with the content setup.

## Common issue category: starships

If the problem is on a **starship sheet**, in **crew assignment**, in **routing**, or in another **Ships of the Galaxy** workflow area, use the starship guides and starship checks first.

The public project history shows that starships are an actively evolving feature area, with work on vehicle-backed starship workflows, crew management, starship skills, sidebar stats, routing, migration behavior, and ship data retention. That means starship problems can come from version differences, migration state, or actor setup—not only from random sheet failure. [1](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

### What to check first for starship issues

- confirm the actor is actually using the intended starship workflow
- if the actor is older, consider whether it was migrated from an earlier structure
- check crew assignment and active/pilot state
- check whether the issue is in the sidebar, the SotG subtabs, or another sheet area
- if routing or ship movement looks wrong, verify the ship’s systems setup before assuming the math is broken

If the issue is starship-specific, use [[Starship Sheet Guide]] alongside this page.

## Common issue category: images, icons, or missing art

If your issue is about missing icons, wrong art, broken image paths, or image migration problems, do not assume it is only a local caching issue.

Public project history shows real fixes around image-path cleanup and migration, including fixes so legacy image migration would no longer replace actor and vehicle avatars with the loot bag icon, fixes for stale DND5e image references that caused repeated missing-image errors, token path fixes, texture/image cleaning, and pack/path adjustments tied to the module rename. [1](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

### What to check first for image issues

- confirm whether the problem affects one document or many
- check whether the actor/item is older migrated content
- check whether the missing art points to an old module path or older image reference
- compare a built-in newer item to the affected older one
- review recent release notes if the problem began after updating

## Common issue category: old content and migration problems

If something only feels wrong on **older actors, items, or starships**, migration should be high on your list of suspects.

The public history shows multiple migration and normalization efforts, including migration of older SW5e content into newer DND5e-compatible structures, normalization of compendium references, handling of legacy item types, conversion support, and starship migration/retention fixes. [1](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

### Signs of a migration-related issue

- the problem affects older content but not newly created content
- the problem appeared after a major update
- the item or actor looks partially correct but not fully functional
- images, categories, or item types look “almost right” but not quite

In those cases, compare the older content to a newly created or freshly imported example.

## Common issue category: module ID, renamed paths, or older references

If you are working in an older world, older content, or older local development setup, some issues may be tied to **legacy module IDs**, **older file paths**, or **hardcoded references**.

This is a real category in the project’s public history. Later development notes describe fixes where wrappers were failing because files still registered under the hardcoded package ID `sw5e`, updates that changed the module ID to `sw5e-module`, path changes for images, and normalization work to rewrite older compendium and reference paths more consistently. [3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

If a bug feels strangely specific to older content, an old path or old reference may be part of the story.

## When the issue is probably your content, not the module

A lot of real problems are actually **content-authoring problems**.

This is especially likely if:

- only one custom item is affected
- only one homebrew power or weapon behaves strangely
- a duplicated item stopped working after you changed several fields
- a built-in compendium example still works correctly

The public project history supports that caution because many fixes have been about underlying item data, compendium normalization, property correctness, and type handling—not only about visible UI. [2](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

If that sounds like your situation, compare the content to a built-in example before reporting a bug.

## A simple troubleshooting workflow

If you are not sure where to begin, use this order:

1. check your versions
2. read the latest README / release notes
3. see whether the problem affects one thing or many things
4. compare the broken thing to a known-good built-in example
5. decide whether the issue is:
   - content
   - compatibility
   - migration
   - or module behavior
6. test again after changing only one variable at a time
7. if the problem still looks real, gather bug-report details

This is the safest general-purpose workflow because it matches the kinds of issues the project has publicly fixed over time. [1](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[2](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## What information to gather before reporting a bug

If you need help or want to report a likely bug, collect these details first:

- your **FoundryVTT version**
- your **DND5e version**
- your **SW5e Module version**
- whether you are using a stable public release or testing newer work
- whether the issue affects one actor/item or many
- whether the content is newly created or older migrated content
- what you expected to happen
- what actually happened
- the exact steps needed to reproduce it

The public project docs and developer-facing notes now include guidance about local setup, testing, and how to ask for a change, which reinforces the value of good reproduction details. [3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## How to describe the problem clearly

A good bug report usually sounds like this:

- “On Foundry X, DND5e Y, and SW5e Module Z, this happens…”
- “I tested it on a built-in example and a custom example…”
- “It only affects older migrated starships…”
- “It only happens when using this property/action setup…”
- “Here are the exact steps…”

That kind of report is much easier for maintainers to understand than “it broke.”

## When to use outside Foundry help instead

Use the **Foundry Discord**, **Baileywiki**, or **Encounter Library** if the issue is really about:

- scene setup
- token controls
- permissions
- journal use
- basic compendium use as a Foundry feature
- general Foundry troubleshooting not specific to SW5e Module behavior

This wiki is here to help with the SW5e Module itself, not to replace broader Foundry learning resources.

## Related pages

Depending on the problem, one of these pages may be more specific and more useful:

- [[Sheets & Features]]
- [[Starship Sheet Guide]]
- [[Weapon Properties Support]]
- [[Homebrew and Content Authoring]]
- [[Compatibility & Limitations]]
- [[FAQ]]

## Practical summary

If you want the shortest useful summary of this page, it is this:

Most troubleshooting gets easier when you answer three questions first:

1. **Are my versions compatible?** [1](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[2](https://github.com/rotty3000/foundryvtt-dnd5e)  
2. **Is this a setup/content issue, or is it happening everywhere?** [2](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)  
3. **Did this begin after an update or migration?** [1](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)  

If you check those first, you will solve many problems faster—and when you do need help, you will be able to explain the issue much more clearly.