# SW5e Module Wiki

Welcome to the **SW5e Module for FoundryVTT** wiki.

This wiki is here to help you understand how to **use the SW5e Module**, what it adds to the **DND5e system**, and where to look when you need help. Whether you are a GM setting up a campaign, a player learning the sheets, a homebrew author building custom content, or a developer contributing to the project, this wiki is meant to give you a clear place to start.

This documentation is written with a mixed audience in mind. Some readers will already be comfortable with FoundryVTT, data models, and module workflows. Others may be opening a virtual tabletop for the first time. The goal of this wiki is to meet both groups in the middle: clear enough for newer users to follow, but useful enough that experienced users do not feel like they are reading around the real answer.

## What this wiki covers

This wiki focuses on **SW5e Module behavior**.

That means this documentation is mainly about:

- how the module fits into a FoundryVTT game that uses the **DND5e system**
- what SW5e-specific features the module adds or changes
- how to use the module’s supported sheets and workflows
- how to approach starships, powers, weapon properties, body modifications, and other module-supported features
- how to troubleshoot common SW5e Module issues
- how to create content or contribute to development

## What this wiki does not cover

This wiki is **not** meant to be a full guide to FoundryVTT itself.

If you need help with **Foundry core functionality** such as scenes, tokens, permissions, journals, compendiums, user roles, or setup basics, use one of these community resources:

- **FoundryVTT Discord**
- **Baileywiki**
- **Encounter Library** on YouTube

Those are better places for general Foundry learning. This wiki stays focused on the SW5e Module so it remains easier to navigate and easier to maintain.

## Before you begin

Before following any guide in this wiki, check the project **README** and **Release Notes** for the most current compatibility information.

The current project direction targets:

- **FoundryVTT v13.x**
- **DND5e system v5.2.5**

If something in the wiki does not match what you are seeing in your world, the first thing to check is whether your **Foundry version**, **DND5e system version**, and **module release version** match the current supported release.

## What changed in 1.3.8

Version **1.3.8** is a major user-facing release. If you are returning to the module after an older build, these are the most likely topics you will want first:

- [[Starship Sheet Guide]] for the current **Core | Inventory | Features | Effects | Description** starship workflow
- [[Starship Combat, Conditions, and System Damage]] for **System Damage**, **Destruction Saves**, and starship status behavior
- [[Blaster Reload and Ammo Use]] for the supported blaster **Reload** workflow, private Reload cards, and magazine-style ammo use
- [[Themes and Appearance]] for **SW5E Light**, **SW5E Dark**, **Underworld Alloy**, and `Off`
- [[Sheets & Features]] for actor-sheet changes such as powercasting configuration, body-mod systems, and gameplay-facing controls

## Popular questions

If you are here because something changed and you want the shortest path to the answer, start with one of these:

- **How do I reload a blaster?** → [[Blaster Reload and Ammo Use]]
- **Why did I get a private Reload card in chat?** → [[Blaster Reload and Ammo Use]]
- **Where did the Crew tab go on starships?** → [[Starship Sheet Guide]]
- **How do System Damage and Destruction Saves work?** → [[Starship Combat, Conditions, and System Damage]]
- **How do I change the SW5E theme?** → [[Themes and Appearance]]
- **How do I configure powercasting abilities on a character?** → [[Powercasting Configuration and Overrides]]

## Start here

If you are new to the module, these pages are the best place to begin:

- [[Getting Started]]  
  Learn what the module is, what you need before installing it, and what to expect after enabling it.

- [[Feature Overview]]  
  Get a guided tour of the module’s major features before diving into the details.

- [[Sheets & Features]]  
  Learn how the module supports SW5e concepts on actor and item sheets.

## Guides by audience

### For GMs

If you are running a game, these pages will be the most useful:

- [[Getting Started]]
- [[Feature Overview]]
- [[Sheets & Features]]
- [[Starship Sheet Guide]]
- [[Blaster Reload and Ammo Use]]
- [[Themes and Appearance]]
- [[Troubleshooting]]
- [[Compatibility & Limitations]]

### For Players

If you are mainly using the module during play, start here:

- [[Sheets & Features]]
- [[Blaster Reload and Ammo Use]]
- [[Themes and Appearance]]
- [[Weapon Properties Support]]
- [[FAQ]]

### For Homebrew Authors

If you want to create or adapt custom SW5e content:

- [[Homebrew and Content Authoring]]
- [[Weapon Properties Support]]
- [[Powercasting Configuration and Overrides]]
- [[Active Effect Keys]]
- [[Compatibility & Limitations]]

### For Developers and Contributors

If you want to understand the project structure or help improve the module:

- [[Developer Guide]]
- [[Developer Reference]]
- [[Local Setup and Workflow]]
- [[Testing & Contribution]]

## Wiki contents

### Start Here

- [[Home]]
- [[Getting Started]]
- [[Feature Overview]]

### Using the Module

- [[Sheets & Features]]
- [[Starship Sheet Guide]]
- [[Starship Combat, Conditions, and System Damage]]
- [[Blaster Reload and Ammo Use]]
- [[Themes and Appearance]]
- [[Weapon Properties Support]]
- [[Powercasting Configuration and Overrides]]
- [[Cybernetic Augmentations]]
- [[Droid Customizations]]
- [[Maneuvers & Superiority]]
- [[Homebrew and Content Authoring]]

### Support

- [[Troubleshooting]]
- [[FAQ]]
- [[Compatibility & Limitations]]

### Development

- [[Developer Guide]]
- [[Developer Reference]]
- [[Local Setup and Workflow]]
- [[Testing & Contribution]]
- [[Active Effect Keys]]

## A good way to use this wiki

If you are not sure where to begin, this is a simple path that works for most GMs:

1. Read [[Getting Started]]
2. Skim [[Feature Overview]]
3. Use [[Sheets & Features]] as your first practical guide
4. Move to [[Starship Sheet Guide]] if your game uses starships
5. Use [[Blaster Reload and Ammo Use]] if your table uses reloadable blasters
6. Use [[Troubleshooting]] when something does not behave the way you expect

You do not need to read the entire wiki front to back. Most pages are written so you can jump in where you need help.

## A note on expectations

The SW5e Module builds on the **DND5e system** rather than being a system itself. Because of that, some behavior you see will come from:

- the module
- the DND5e system
- Foundry core

This wiki will try to make that distinction clear whenever it matters. When a question is really about the SW5e Module, the guide should explain it directly. When a question is really about Foundry or general DND5e behavior, the guide will point you to the right external resource instead of pretending this wiki should teach everything.

## Need help?

If you are having trouble, try these in order:

1. Check the relevant page in this wiki
2. Review [[Troubleshooting]]
3. Check the project **README** or **Release Notes**
4. If the issue is really about FoundryVTT core behavior, use the **Foundry Discord**, **Baileywiki**, or **Encounter Library**

## Welcome

If you are here to run Star Wars 5e in Foundry, you are in the right place.

Use this wiki as a guide, not a wall of rules. Start with the pages that match what you are trying to do, and come back to the rest when you need it.
