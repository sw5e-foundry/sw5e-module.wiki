# Sheets & Features

This page explains the main **sheet-facing features** of the **SW5e Module for FoundryVTT**.

If you are a GM or player, this is one of the most important pages in the wiki. It is where the module becomes practical. Instead of talking about the project at a high level, this page focuses on how the module supports play on the sheets you actually use.

This page is mainly about **character sheets**, **NPC sheets**, **powers and resources**, **maneuvers**, and **item-facing support**. If you are looking for starship-specific guidance, use [[Starship Sheet Guide]].

## What this page covers

This page will help you understand:

- how the SW5e Module fits into sheet use on top of the DND5e system
- what kinds of SW5e features you are likely to see on character and NPC sheets
- how powers and power resources are supported
- how maneuvers and superiority-style play are supported
- how item and equipment behavior may differ from stock DND5e expectations
- what kind of questions belong here versus in outside Foundry resources

## Read this page with one idea in mind

The SW5e Module does **not** replace FoundryVTT, and it does **not** replace the DND5e system from the ground up.

Instead, it helps DND5e sheets behave in ways that better support **Star Wars 5e** play. That means some parts of the sheet experience are:

- standard DND5e behavior
- SW5e Module support layered onto DND5e
- or a mix of both

You do not need to know the technical side of that to use the module well, but it helps to remember that not every field or button you see is being created by the module itself.

## Shared sheet concepts

Before looking at specific sheet types, it helps to keep a few simple ideas in mind.

**The sheet is where gameplay becomes visible.**  
A lot of the SW5e Module’s value shows up in how information is presented and supported on actor and item sheets. This includes labels, resources, item behavior, and SW5e-specific expectations around play.

**Not every visible feature is equally automated.**  
Some parts of the module help with presentation and structure. Other parts go further and support expected gameplay behavior. In practice, that means you may sometimes see support that is mainly about clarity and correct setup, and other times see support that affects how a feature behaves in play.

**The module helps SW5e fit into DND5e.**  
That is why some parts of the sheet will feel very familiar to DND5e users, while other parts are clearly there to support Star Wars 5e concepts more naturally.

## Character sheets

For most groups, the character sheet is where the module feels most important.

On character sheets, the SW5e Module helps present Star Wars 5e concepts in a way that fits actual play better than default DND5e assumptions would on their own. This includes support for SW5e-friendly terminology, powers, related resources, item categories, and other gameplay-facing features that players and GMs rely on during sessions.

You do not need to think of the character sheet as “a completely different sheet.” It is more helpful to think of it as a DND5e-based sheet that has been adapted to better support SW5e use.

In day-to-day play, that usually means the module matters most in these areas:

- power use
- resource tracking
- item setup and item display
- maneuver-related play
- SW5e terminology and categorization

If you are a player, this is likely the sheet you will spend the most time with. If you are a GM, this is the sheet you will probably reference most when checking whether a feature is showing up in a way that makes sense.

## NPC sheets

NPC sheets follow the same general idea, but with a different play goal.

Players usually live on their own character sheets. GMs often move between several NPC sheets, sometimes quickly, and need them to stay readable and useful without a lot of extra setup. The SW5e Module helps support that by carrying SW5e concepts into NPC-facing workflows as well.

If you use Force-using or Tech-using NPCs, maneuver-driven stat blocks, or SW5e-specific equipment and features, the NPC sheet side of the module is especially important. It helps those actors feel like part of the same system instead of feeling like a partial workaround.

That said, NPC use still depends on how the actor and its items are set up. If something on an NPC sheet looks incomplete or behaves differently than expected, it is worth checking whether the actor has the right supporting content attached before assuming the module is broken.

## Powers and powercasting support

One of the clearest SW5e feature areas on sheets is **power support**.

The module helps support **Force powers** and **Tech powers** inside the DND5e framework so that powercasting workflows make more sense for Star Wars 5e play. This matters because powers are not just names on a list. For powers to feel usable in play, the sheet needs to support the right categories, the right resource expectations, and a workflow that feels natural for the system.

For most users, the practical takeaway is simple:

- powers should not feel like a completely manual add-on
- power use should connect to the sheet in a way that makes sense
- the module is there to reduce friction between SW5e rules expectations and DND5e structure

If you are building actors and powers are not appearing or behaving the way you expect, check the actor’s setup, item assignment, and version compatibility before digging deeper.

## Force Points and Tech Points

Powers are closely tied to **Force Points** and **Tech Points**, and these resources are a major part of sheet usability.

It is one thing to list powers on a sheet. It is another thing to make resource tracking feel practical during play. The SW5e Module supports these point-based resources so that power-using characters and NPCs are easier to run in actual sessions.

From a user standpoint, the important thing is not the technical model behind the sheet. The important thing is understanding that resource support is part of the intended SW5e workflow. If a Force- or Tech-using actor does not seem to be showing the expected resource behavior, that usually points to one of a few common causes:

- the actor is not configured the way you think it is
- the relevant powercasting support is not present on that actor
- your versions do not match the workflow the guide assumes
- a recent update changed how the current release presents those resources

If you run into trouble here, use [[Troubleshooting]] after checking the project’s README and Release Notes.

## Maneuvers and superiority-style support

The SW5e Module also supports **maneuvers** and related **superiority-style resource workflows**.

For groups that use maneuver-based classes, archetypes, or NPCs, this is a valuable part of the sheet experience. It helps those features live on the sheet in a more usable way instead of forcing everything into awkward manual tracking.

Not every group will interact with this feature often, but for tables that do, it can be one of the difference-makers between “the sheet technically holds the data” and “the sheet actually supports play.”

If you are not using maneuver-heavy content yet, you do not need to master this section immediately. Just know that the support is there and that it belongs to the intended SW5e sheet workflow.

## Items, equipment, and sheet-facing item behavior

The sheet experience is not only about actors. It is also shaped by the items attached to them.

The SW5e Module helps support SW5e-style item behavior and presentation, including equipment categories, weapon properties, and other item-facing features that matter in play. Some of this support is about showing the right kind of information in the right place. Some of it is about helping items behave in a way that matches SW5e expectations more closely.

A simple way to think about this is:

- if an item is meant to carry important SW5e rules information, the module is trying to help that information survive contact with the sheet
- if an item seems wrong, it may be a data/setup issue instead of a pure sheet issue
- item behavior is often easier to understand when you check both the actor sheet and the item itself

If you want a more focused breakdown of how SW5e weapon properties are handled, see [[Weapon Properties Support]].

## What belongs on this page, and what does not

This page is about **sheet use**.

That means it is a good place for questions like:

- Why does this actor sheet feel different from stock DND5e?
- Where do powers and related resources show up?
- Why do maneuvers matter on the sheet?
- How should I think about SW5e item behavior on an actor?

This page is **not** the best place for:

- full FoundryVTT tutorials
- scene or token setup
- user permissions
- compendium basics as a Foundry feature
- general DND5e support that is not specific to the SW5e Module
- starship-specific workflow details

For those topics, use outside Foundry resources or the more specific pages in this wiki.

## Common sheet confusion

A lot of sheet-related confusion comes from a few very normal misunderstandings.

**“I expected the module to change everything.”**  
It does not. The module helps DND5e support SW5e better, but you are still working inside the DND5e system.

**“I do not know whether this is a sheet issue or an item issue.”**  
That is common. If something looks wrong, check the attached item or feature data before assuming the sheet is at fault.

**“I expected every SW5e rule element to be fully automated.”**  
Some support is about structure, visibility, or playability rather than complete automation.

**“This actor is showing something I did not expect.”**  
Check the actor type, attached items, and version compatibility first. A surprising result is often caused by setup or a release change rather than a random failure.

**“I am trying to learn Foundry from this page.”**  
This page is only for the SW5e Module side of the experience. For Foundry core help, use the Foundry Discord, Baileywiki, or Encounter Library.

## Light troubleshooting

If a sheet is not behaving the way you expect, try these checks first:

- confirm that your Foundry version, DND5e version, and module version are compatible
- check the actor type you are working with
- confirm the relevant items or features are actually attached to the actor
- check whether the behavior belongs to the sheet, the item, or a separate workflow
- review [[Troubleshooting]] for common issues before reporting a bug

If the problem is specifically about starship sheets, go to [[Starship Sheet Guide]].

If the problem is specifically about weapon property behavior, go to [[Weapon Properties Support]].

## Where to go next

Use the next page based on what you need:

- [[Starship Sheet Guide]] if you are working with ship play or starship actors
- [[Weapon Properties Support]] if you want a clearer picture of property support on items
- [[Homebrew / Content Authoring]] if you want to build or adapt your own SW5e content
- [[Troubleshooting]] if something on a sheet does not look right
- [[FAQ]] if you want quick answers to common questions

## A practical summary

If you want the shortest useful summary of this page, it is this:

The SW5e Module helps actor and item sheets support **Star Wars 5e** play more naturally inside the **DND5e system**.

You will feel that most clearly in:

- character and NPC sheet use
- powers and point-based resources
- maneuvers and superiority-style play
- item behavior and SW5e-facing equipment support

Once you understand those four areas, the rest of the module becomes much easier to learn.