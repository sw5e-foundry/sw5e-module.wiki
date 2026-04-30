# FAQ

This page answers some of the most common questions about the **SW5e Module for FoundryVTT**.

If you are looking for a quick answer before reading a full guide, this is the right place to start. If you need more detail, follow the links to the more complete wiki pages.

## General

**What is the SW5e Module?**  
The SW5e Module is an implementation of **Star Wars 5e** content and workflows for **FoundryVTT** using the **DND5e system**. It builds on DND5e rather than replacing it with a completely separate game system. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Does this module replace FoundryVTT or the DND5e system?**  
No. FoundryVTT is still the platform, and DND5e is still the underlying system. The SW5e Module adapts that system to support Star Wars 5e play more naturally. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Who is this wiki for?**  
This wiki is mainly written for **GMs**, but it is also meant to help players, homebrew authors, and contributors use the module more effectively.

**Is this wiki a full FoundryVTT tutorial?**  
No. This wiki focuses on **SW5e Module behavior**. For general Foundry help, use the **Foundry Discord**, **Baileywiki**, or **Encounter Library**.

## Installation and setup

**Where do I check compatibility?**  
Check the project **README** and **Release Notes** first. Those are the best places to confirm which Foundry and DND5e versions are supported by the release you are using. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)

**Should I use the latest release or work-in-progress code?**  
Most users should use the latest public release unless they specifically want to test new or unfinished work. The public release history includes both stable releases and prerelease updates, so it is worth checking which kind of build you are using. [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)

**How do I install the module?**  
The public README describes installation through the Foundry module installer using the latest release manifest URL, and it also notes a manual install path for users who need it. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**What should I do if the wiki does not match what I see on screen?**  
Check your versions first. A difference between your Foundry version, DND5e version, and module version is one of the most common reasons a guide may not exactly match your world. Public release history shows that behavior has changed over time across several feature areas. [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## Sheets and features

**Why do the sheets feel different from normal DND5e?**  
Because the module helps DND5e sheets support **Star Wars 5e** concepts more naturally. That includes SW5e terminology, powers, resource behavior, maneuvers, and other gameplay-facing features. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)

**Does the module support Force powers and Tech powers?**  
Yes. Public project history shows extensive work around SW5e powercasting, Force and Tech terminology, power point handling, powerbook organization, and power-related UI behavior. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

**Does the module support Force Points and Tech Points?**  
Yes. Public release history includes support and later fixes for Force/Tech point display and editing behavior, including UI and save-behavior improvements. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

**Does the module support maneuvers?**  
Yes. The public changelog shows maneuver support and later work on superiority-related behavior, maneuver compatibility handling, and maneuver item-type support. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

**If something looks wrong on a sheet, is it always a module bug?**  
No. Sometimes the issue is the actor setup, the attached item data, version compatibility, or older migrated content rather than the sheet alone. Public history includes fixes for both visible UI behavior and underlying data/content issues. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## Weapon properties

**Does the module support weapon properties?**  
Yes, but not every property works in exactly the same way. Public history shows support for SW5e item properties, numeric item properties, and selected property automation such as **Keen** and **Reload**, along with limited **Rapid/Burst** behavior in certain item-action setups. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

**Are weapon properties fully automated?**  
Not always. Some support is about correct labels, correct data, or editable values, while some support affects actual behavior. Later updates also fixed localized property labels and weapon templates on attacks. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

**Why is my custom weapon not behaving like I expected?**  
Often, that comes down to item setup. Public history shows fixes for compendium weapons with wrong properties, numeric property editing, and action/template behavior, which is a good reminder to compare your custom item to a working built-in example first. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## Starships

**Does the module support starships?**  
Yes. Starships are a major supported workflow in the current project direction, with public release notes describing vehicle-backed starship handling, crew management, starship skills, sidebar/stat fixes, routing, and migration-related improvements. [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

**Where should I learn the starship sheet?**  
Use [[Starship Sheet Guide]]. That page explains the **Ships of the Galaxy** workflow, the **SotG subtabs**, the sidebar, crew management, and the systems-facing parts of the sheet.

**Why does the starship sheet feel different from a normal actor sheet?**  
Because it is meant to support a specialized starship workflow rather than act like a normal character sheet with a ship name on it. Public release history supports that, especially in areas like crew, routing, ship skills, and starship-specific sheet navigation. [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

**If a starship roll looks wrong, is the math broken?**  
Not necessarily. Public prerelease notes explain that ship rolls can depend on crew/deployment state and other ship-specific setup. That means a surprising result may be telling you something about the ship or crew setup rather than showing a random failure. [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)

## Homebrew and content authoring

**Can I create custom SW5e content?**  
Yes. The module package data shows a wide range of structured SW5e compendium content, including powers, weapons, armor, species, classes, maneuvers, starship content, and property-reference journals. That gives you many built-in examples to learn from. 

**What is the safest way to build homebrew?**  
Usually, start with the closest built-in example, duplicate it, change only what you need, and test it before using it live. This is especially helpful because the module already contains many structured SW5e content packs. 

**Should I build from scratch or copy an existing item?**  
Copying an existing item is usually safer. A working item already reflects the module’s expected structure more closely than a blank sheet will.

**How do I know if a homebrew problem is my content or the module?**  
If the built-in example works and your custom version does not, the issue is often in the content setup. Public history supports this because several fixes over time have involved content correctness, compendium normalization, item types, and property data—not just visible UI. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## Compatibility and limitations

**What versions does the module support right now?**  
Always check the current **README** and **Release Notes** for that answer. Public history shows that compatibility expectations have changed over time, including DND5e version support changes and later compatibility fixes. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

**Why does older content sometimes behave differently than new content?**  
Older content may have been created under an earlier workflow and then migrated forward. Public history includes multiple migration and normalization passes for content, item types, compendium references, images, and starship data. [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

**Does every SW5e rule element have full automation?**  
No. Some module support is about structure, terminology, display, or usability rather than complete rules automation. Public history around item properties is a good example of that mixed support model. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## Troubleshooting and support

**What should I check first when something goes wrong?**  
Start with versions, then ask whether the problem affects one thing or many things, and whether it started after an update. That approach lines up well with the kinds of issues shown in the public release history, including compatibility, migration, powercasting, weapon/property behavior, images, and starships. [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[1](https://github.com/rotty3000/foundryvtt-dnd5e)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

**Where should I go for help with module-specific problems?**  
Start with:
- [[Troubleshooting]]
- the relevant guide page in this wiki
- the project README and Release Notes

**Where should I go for Foundry core questions?**  
Use the **Foundry Discord**, **Baileywiki**, or **Encounter Library**.

**What should I include when reporting a bug?**  
At minimum, include:
- your Foundry version
- your DND5e version
- your SW5e Module version
- whether the problem affects one item/actor or many
- whether the content is new or older migrated content
- the steps needed to reproduce the issue

Public project docs and developer-facing notes now include guidance around local setup, testing, and how to ask for a change, which reinforces the value of giving clear reproduction details. [3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## Related pages

If you need more than a quick answer, go next to one of these pages:

- [[Getting Started]]
- [[Feature Overview]]
- [[Sheets & Features]]
- [[Starship Sheet Guide]]
- [[Weapon Properties Support]]
- [[Homebrew and Content Authoring]]
- [[Troubleshooting]]
- [[Compatibility & Limitations]]

## Practical summary

If you want the shortest useful summary of this page, it is this:

- the SW5e Module is an **SW5E implementation for DND5e** [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- use the **README** and **Release Notes** to confirm current compatibility [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)
- many issues are really about **versions, setup, content, or migration** rather than random breakage [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)
- if you get stuck, the best next page is usually [[Troubleshooting]] [2](https://github.com/sw5e-foundry/sw5e-module/compare/sw5e-foundry:91a041f...sw5e-foundry:8a0a11b.diff)[3](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)