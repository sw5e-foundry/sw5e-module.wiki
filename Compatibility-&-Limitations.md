# Compatibility & Limitations

This page explains how to think about **compatibility**, **version expectations**, and **practical limitations** when using the **SW5e Module for FoundryVTT**.

The goal of this page is not to scare you away from updates or make the module sound fragile. It is here to help you set realistic expectations. The SW5e Module is actively developed, and that means compatibility can change over time. It also means some behavior comes from the module itself, while other behavior comes from the **DND5e system** or from **FoundryVTT core**. The public README describes the project as an SW5E implementation for DND5e, which is the right starting point for understanding these boundaries. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

## What this page covers

This page will help you understand:

- where to check current compatibility information
- why version matching matters so much
- what behavior belongs to the SW5e Module versus DND5e or Foundry
- why older content may behave differently from newly created content
- what kinds of limitations are normal in a module like this
- how to decide whether you should update right away or wait

## The most important rule

Always treat the project **README** and **Release Notes** as the source of truth for current compatibility. The public README includes installation and compatibility guidance, and the release history shows version-by-version changes that can directly affect how the module behaves. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)

If this wiki and your world do not appear to match, do **not** assume the wiki is wrong or that your world is broken. Check your versions first.

## Why compatibility matters so much

The SW5e Module is not a standalone game platform. It sits on top of the **DND5e system** inside **FoundryVTT**, so compatibility is always layered.

That means a working setup depends on at least these parts lining up:

- your **FoundryVTT version**
- your **DND5e system version**
- your **SW5e Module version**
- sometimes additional expectations such as dependency versions or migration state

The public project history makes this very clear. Earlier public releases called out compatibility with **DND5e 4.1.x** and later **4.3.x**, while later development history includes fixes for incompatibility/conflict with **DND5e 5.2.x** and newer feature work built around that later environment. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)

## Stable releases vs prerelease builds

Not every user should treat every build the same way.

The public release history includes both **stable releases** and **prerelease builds**. That means some users will be running the most current public stable version, while others may be testing newer work that is still evolving. Public releases in 2026 show multiple **pre-release** versions after the earlier stable line, especially around starships and newer DND5e compatibility work. [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)

A practical rule is:

- if you want the most predictable experience, use the latest **stable public release**
- if you want newer features or want to help test active changes, you may choose a **prerelease**
- if you use a prerelease, expect documentation and behavior to move more often

## This wiki is not the source of truth for exact version numbers

This wiki can explain **how to think** about compatibility, but it should not pretend to be the best place to publish exact live version numbers.

That is because the project’s public compatibility expectations have changed over time. Earlier public metadata showed older Foundry and DND5e compatibility values, while later release notes and development history clearly moved into newer DND5e compatibility work and current active development paths. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

So if you are asking:

- “What exact Foundry version is supported right now?”
- “What exact DND5e version should I install?”
- “Which release should I use today?”

the best answer is always: **check the current README and Release Notes**.

## What behavior belongs to the module, and what does not

One of the easiest ways to get confused is to treat every behavior you see as if it comes from the SW5e Module alone.

In reality, your experience may come from one of three places:

- **FoundryVTT core**
- the **DND5e system**
- the **SW5e Module**

The SW5e Module is responsible for Star Wars 5e-oriented adaptation and support, such as SW5e terminology, powercasting support, maneuver support, property support, starship workflows, and SW5e-specific content structure. The public changelog and development history show ongoing work in all of those areas. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)

But general questions about scenes, tokens, permissions, general actor management, or ordinary Foundry workflows usually belong to Foundry help instead.

## A practical boundary to remember

A good mental model is:

- if the question is about **Star Wars 5e-specific behavior**, it probably belongs to the SW5e Module
- if the question is about **general DND5e sheet structure or platform behavior**, it may belong partly or mostly outside the module
- if the question is about **Foundry itself**, this wiki is not the right place to learn it

That is not a weakness of the module. It is just the reality of building on top of another system and platform.

## Why older content may behave differently

This is one of the most important limitations for users to understand.

Older actors, items, powers, or starships may not behave exactly like newly created content, especially after major updates. The public project history shows repeated migration and normalization work across several areas, including:

- powercasting and resource handling
- compendium reference normalization
- legacy item-type remapping
- image-path cleanup
- module ID and path migration
- starship migration and runtime changes
- world conversion support for older SW5e content

Those are all signs of a project that is actively improving and carrying older content forward, but they also mean older content can sometimes need review after updating. [3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)

## Migration is a normal part of the project

The module’s public history includes several migration-oriented improvements, including:

- normalization of older compendium and module references
- legacy item-type handling
- image migration/path cleanup
- world-conversion tooling
- starship migration/retention fixes
- fixes for older content that would otherwise display incorrectly or lose expected behavior

That means migration is not a strange edge case. It is part of the normal life of an actively developed module. [3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)

## Compatibility is not only about “does it load?”

A setup can load successfully and still have meaningful compatibility problems.

For example, public project history shows fixes for:

- DND5e compatibility conflicts
- powercasting UI and behavior
- item property labels and weapon templates
- image/path issues
- starship routing, crew, and sheet behavior
- module-ID and reference handling

That means “the world opens” is not the same as “everything is fully working as intended.” Compatibility is also about whether the workflows you care about behave correctly in practice. [3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[1](https://github.com/rotty3000/foundryvtt-dnd5e)

## Practical limitations to expect

No module like this can promise that every part of Star Wars 5e will always be fully automated in every version.

A realistic expectation is that support may fall into a few categories:

- **strong structured support**, where the module clearly supports a workflow
- **partial support**, where the module helps with display, organization, or data structure but not every rule interaction
- **version-sensitive support**, where behavior changes as the project evolves
- **legacy-sensitive support**, where older content may need migration or manual review

The public history gives concrete examples of this mixed support model. Weapon properties, for example, have had support for labels, numeric values, and selected property automation, but not every property should be assumed to have identical mechanical handling in every release. Likewise, powercasting and starships have had substantial ongoing improvement over time rather than one single finished implementation. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)

## Limitation: not every rules concept is equally automated

Some users expect “supported” to mean “fully automated.”

That is not always the right expectation.

The public changelog history shows that support in the module can mean different things in different contexts, including:

- terminology and localization support
- compendium content and corrected data
- sheet/UI support
- editable values and structured resources
- targeted automation for selected behaviors

Weapon properties are a good example of this. Public history shows support for SW5e item properties, numeric item properties, Keen automation, Reload automation, and limited Rapid/Burst behavior tied to certain setup conditions, which is useful support—but it does not mean every property is equally automated in every situation. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## Limitation: major feature areas can still evolve

Some feature areas are especially active and may continue to change more than others.

Based on the public project history, that is especially true for areas like:

- **starships**
- **powercasting / point handling**
- **migration / legacy content support**
- **compatibility with newer DND5e versions**

Recent public releases and development notes show significant work in those areas, including vehicle-backed starship workflows, crew and routing support, power-point configuration, temp-max handling, DND5e 5.2.x fixes, and multiple migration/normalization passes. [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

That does **not** mean those systems are unreliable. It just means users should expect those areas to evolve more visibly than a static, unmaintained project would.

## Limitation: local content can outgrow simple documentation

The more custom your world becomes, the less any general wiki page can guarantee exact behavior.

This is especially true if you use:

- a lot of homebrew
- older migrated content
- custom item edits
- prerelease builds
- local development changes

The public project history now includes contributor-facing docs such as a local development guide and developer guide, which is a good sign that some usage paths naturally go beyond ordinary user documentation. [3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## When to update right away, and when to wait

There is no single right answer for every table, but here is a practical way to think about it.

### Update sooner if:

- you are comfortable testing changes
- you want access to newer features or fixes
- you are already tracking project updates closely
- you are willing to inspect older content after migration

Public release history shows meaningful new work in areas like starships, currencies, and later compatibility fixes, so for some users newer builds may be worth it. [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

### Wait a bit if:

- you are in the middle of an active campaign
- your world contains a lot of older content
- you rely heavily on custom homebrew
- you want the most predictable experience possible
- you do not have time to test after updating

That is simply good operational caution for any actively developed module.

## A safe update habit

A very practical habit is:

1. read the latest release notes
2. check the README for supported versions
3. back up your world
4. test important actors, items, and starships first
5. only then move fully into live play

That advice fits the public project history well because updates have touched multiple systems that matter during active play, including powers, sheets, weapons, images, starships, and migration behavior. [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## What to do if you are unsure whether your issue is compatibility-related

If you are not sure whether the problem is a compatibility problem, ask these questions:

1. Did this begin after updating Foundry, DND5e, or the module?
2. Does the problem affect one thing or many things?
3. Does newly created content behave better than older content?
4. Does a built-in example work while your custom or older example does not?
5. Does the latest README or release history mention the area that changed?

If the answer to several of those is “yes,” compatibility or migration is probably part of the story.

## Related pages

Depending on what you need, these pages may help next:

- [[Getting Started]]
- [[Troubleshooting]]
- [[FAQ]]
- [[Sheets & Features]]
- [[Starship Sheet Guide]]
- [[Weapon Properties Support]]
- [[Homebrew and Content Authoring]]
- [[Developer Guide]]

## Practical summary

If you want the shortest useful summary of this page, it is this:

- the SW5e Module is an **SW5E implementation for DND5e**, so compatibility is always layered across Foundry, DND5e, and the module itself. [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- the **README** and **Release Notes** are the best place to verify current supported versions. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)
- older content may behave differently because the project has real migration and normalization history across powers, items, references, images, and starships. [3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)
- “supported” does not always mean “fully automated in every situation.” Some support is structural, some is behavioral, and some is version-sensitive. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)
- if your campaign depends on stability, read the notes, back up first, and test before updating live. [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)