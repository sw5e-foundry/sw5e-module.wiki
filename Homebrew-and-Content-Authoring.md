# Homebrew and Content Authoring

This page explains how to create and adapt **custom SW5e content** for use with the **SW5e Module for FoundryVTT**.

If you are a GM, this page is here to help you make good decisions before you start building your own classes, features, items, powers, NPC content, or ship-adjacent content. If you are a player or advanced user, this page can help you understand how to create homebrew that behaves more predictably inside the module.

This is **not** a developer page. You do not need to understand the codebase to use this guide. The goal here is practical: help you author content in a way that fits the module’s structure, respects the **DND5e system** underneath it, and avoids the most common content setup mistakes. The public README describes the project as an SW5E implementation for DND5e, which is the right starting point for understanding all homebrew work. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

## What this page covers

This page will help you understand:

- how to think about SW5e homebrew inside a DND5e-based module [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- when to start from existing content instead of building from nothing 
- what kinds of content the module already supports through compendium structure 
- how to avoid common homebrew setup mistakes
- when a problem is probably a content issue rather than a module bug
- when to stop using this page and move into the developer docs instead

## The most important idea first

The best way to build homebrew for the SW5e Module is to treat it as **SW5e content living inside a DND5e framework**, not as completely freeform custom data. The public project materials consistently frame the module that way, and the package metadata shows that the module is built around DND5e document types and compendium organization rather than inventing a separate standalone system structure. [1](https://github.com/rotty3000/foundryvtt-dnd5e)

That means good homebrew usually works best when it does one of these things:

- starts from an existing SW5e compendium item and modifies it
- follows the shape of a working item or feature that already exists
- uses the same kind of setup the module already expects for that content type

In plain English: **copy smart, then customize carefully**.

## What kinds of content you can author

The module package data shows a wide range of SW5e content areas represented as structured packs, including:

- classes and class features 
- species and species features 
- backgrounds, feats, invocations, fighting styles, and other feature-like content 
- Force powers and Tech powers 
- maneuvers 
- weapons, armor, equipment, consumables, explosives, and enhanced items 
- starship actions, starship armor, starship equipment, starship features, starship modifications, starship weapons, and starship actor content 
- rules-reference journals such as weapon properties and armor properties 

That is helpful because it tells you two things:

1. the module already has strong examples to learn from, and   
2. most good homebrew work should begin by finding the **closest existing example** before creating something from scratch. 

## Start from existing content whenever you can

This is the most important practical advice on the page.

Because the module includes structured compendium content for many SW5e categories, the safest and fastest authoring workflow is usually:

1. find the closest existing item, feature, or actor in the compendium  
2. duplicate it  
3. rename it  
4. change only what you actually need to change  
5. test it before using it in a live game

That approach is usually better than building from a blank item sheet, because existing content already tends to reflect the module’s expected data shape, terminology, and category usage. The module package data clearly shows there are many built-in SW5e packs designed to provide that kind of foundation. 

## Think in content types, not just ideas

When people create homebrew, they often start with a concept like:

- “I want a custom lightsaber form”
- “I want a new Tech power”
- “I want a species variant”
- “I want a ship upgrade”
- “I want a custom weapon with special properties”

That is a good creative starting point, but it is not yet a good authoring starting point.

A better next question is:

**What kind of thing is this supposed to be inside the module?**

The package data shows that the module organizes content into meaningful types and packs, such as powers, feats, maneuvers, weapons, starship gear, and actor content. If you choose the wrong kind of item for the thing you are trying to create, the result may look correct on the surface while still behaving poorly in play. 

So before you begin editing, decide whether your idea is really:

- a power
- a feature
- a maneuver
- a weapon
- a piece of equipment
- a starship item
- or something else already represented in the module structure

That one decision will prevent many future problems.

## Homebrew works best when it respects existing workflows

The SW5e Module has publicly documented support in areas like:

- powercasting and SW5e power terminology [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)
- maneuvers and superiority-style support [1](https://github.com/rotty3000/foundryvtt-dnd5e)
- weapon properties, numeric property values, and selected property automation [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)
- starship-facing content and starship packs [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

That means homebrew content should be authored with those existing workflows in mind.

For example:

- if you are making a custom power, start from a real power rather than a generic item [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)
- if you are making a custom maneuver, start from a maneuver and not a normal feat [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)
- if you are making a custom weapon, check its property setup carefully because property support depends on more than just display text [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)
- if you are making starship content, use starship-facing examples from the starship packs rather than ordinary character gear as your model 

In short: **use the right shape for the job**.

## Good authoring habits for GMs

If you only remember a few things from this page, make them these:

### 1) Build from the closest real example

This is almost always the safest route because the module already ships with many structured content packs across weapons, powers, features, classes, species, maneuvers, and starship content. 

### 2) Change one layer at a time

If you duplicate a working item, avoid changing everything at once. Change the name first. Then the description. Then the mechanical fields you actually need. Then test it.

This makes troubleshooting much easier, because if something breaks, you will know what change likely caused it.

### 3) Test in a controlled world if possible

If you are doing a lot of homebrew work, a test world is safer than a live campaign world. The public README also now includes local development guidance and notes about safe edit locations and pack workflows, which reinforces the general idea that controlled testing matters. [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

### 4) Compare against a known-good item

If your custom content behaves strangely, compare it to a similar item from the module compendiums. This is one of the fastest ways to find whether the problem is your content setup or a genuine issue.

## Creating custom powers

The module has public support for SW5e **powercasting**, Force and Tech terminology, and compendium-backed Force and Tech powers. The package data includes dedicated **Force Powers** and **Tech Powers** packs, and the project history shows extensive work around powercasting support and power-related UI behavior. [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

Because of that, the safest path for custom powers is:

- duplicate a real Force or Tech power
- keep the power in the same broad content family
- update the text and mechanics carefully
- test it on a real actor that already uses powers

This is better than inventing a power-like item from a blank item sheet, because powercasting support is one of the places where the module clearly expects specific item behavior. [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## Creating custom maneuvers

The package data includes a dedicated **Maneuvers** pack, and public project history shows active support around maneuvers and superiority-style workflows, including compatibility handling for module-type aliases and superiority pool synchronization. [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

That tells us two useful things:

- maneuvers are a first-class content type in the module’s world, and [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)  
- custom maneuvers should begin from existing maneuvers, not from generic features. [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

If you create a maneuver as the wrong kind of thing, it may display or organize incorrectly later even if the description text looks fine.

## Creating custom weapons and gear

The module includes structured packs for **Blasters**, **Lightweapons**, **Vibroweapons**, **Armor**, **Consumables**, **Explosives**, **Enhanced Items**, and more. Public changelog history also shows repeated work on item properties, numeric property values, weapon templates on attacks, and compendium weapon correctness. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

So for custom weapons and gear:

- start from the nearest existing item family 
- check the property setup carefully [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)
- do not assume the description alone is enough to make the item behave correctly [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)
- if a property has a numeric value, make sure that value is actually present and sensible [1](https://github.com/rotty3000/foundryvtt-dnd5e)

If you need a deeper property-specific explanation, use [[Weapon Properties Support]].

## Creating custom starship content

The package data includes dedicated content categories for **Starship Actions**, **Starship Armor**, **Starship Equipment**, **Starship Features**, **Starship Modifications**, **Starship Weapons**, and starship actor content. Public project history also shows heavy recent work around starships, routing, crew deployment, and starship sheet structure. [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

That means starship homebrew should follow the same rule as everything else on this page:

**start from starship content, not from ordinary character content.**

If you are creating ship features, weapons, or modifications, work from existing starship examples so you stay inside the starship workflow instead of forcing ship ideas into ordinary item patterns. [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## Common homebrew mistakes

These are some of the most common problems people run into.

**“I created the right idea, but as the wrong kind of item.”**  
This is probably the most common issue. The module clearly distinguishes between powers, maneuvers, weapons, feats, starship items, and other content categories. 

**“I typed the rules into the description, so I thought that was enough.”**  
Descriptions matter, but structured item data matters too. Public history around weapon properties, powercasting support, and compendium fixes shows that the module depends on more than text alone. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

**“I built from scratch, and now I do not know what is wrong.”**  
Starting from a working example usually gives you a better baseline than starting from a blank item.

**“I changed too many things at once.”**  
That makes troubleshooting much harder. Incremental changes are easier to test.

**“I thought this page would teach me how to edit compendium source files or code.”**  
That belongs in the developer documentation, not this guide. The project also now includes a contributor-focused developer guide in its docs, which is a better place for deeper codebase work. [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## How to tell whether the problem is your content or the module

If your homebrew item is not behaving correctly, ask these questions in order:

1. Did I start from the correct kind of base content?  
2. Did I change only what I needed to change?  
3. Does a similar built-in item behave correctly?  
4. Is the issue happening on one custom item, or on all items of that kind?  
5. Did I recently update versions?  

That checklist works well because the public project history shows that the module does evolve over time, including fixes to powercasting behavior, properties, compendium normalization, attack templates, starships, and migration logic. [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

If the built-in version works and your custom version does not, the problem is often in the content setup. If both fail in the same way, you may have found a real module issue.

## Light troubleshooting

If your custom content is not behaving the way you expected, try these checks first:

- confirm your **Foundry**, **DND5e**, and **SW5e Module** versions are compatible by checking the README and Release Notes [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)
- compare your content to the nearest built-in compendium example 
- make sure you created the right kind of content item for what you are trying to build 
- if the content uses properties, check the property setup carefully [1](https://github.com/rotty3000/foundryvtt-dnd5e)[2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)
- if the content is a power, test it on a real power-using actor [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)
- if the content is starship-related, compare it to built-in starship content rather than to ordinary actor items [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)
- use [[Troubleshooting]] if the issue continues

## When to move to the developer docs

This page is for creating content **within** the module’s expected workflows.

If you need to:

- change how the module behaves
- alter templates or sheet structure
- adjust compendium source files directly
- rebuild packs
- understand repo layout or contributor workflow

then this page has taken you as far as it should. Move to:

- [[Developer Guide]]
- [[Developer Reference]]
- [[Testing & Contribution]]

The public project history confirms there is now contributor-focused developer documentation and local setup guidance intended for that deeper level of work. [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)

## Where to go next

Use the next page based on what you need:

- [[Weapon Properties Support]] if you are working on custom weapons or property-driven gear
- [[Sheets & Features]] if you need broader sheet context for how content appears in play
- [[Starship Sheet Guide]] if your homebrew is starship-focused
- [[Troubleshooting]] if custom content is not behaving correctly
- [[Developer Guide]] if your work is moving beyond normal content authoring

## Practical summary

If you want the shortest useful summary of this page, it is this:

The best SW5e homebrew workflow is:

1. find the closest built-in example   
2. duplicate it   
3. change only what you need [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)  
4. test it before using it live [2](https://www.reddit.com/r/sw5e/comments/17udptd/any_issues_with_running_sw5e_on_foundry_vtt_i/)  

If you do that consistently, your content is much more likely to behave the way you expect inside the SW5e Module.