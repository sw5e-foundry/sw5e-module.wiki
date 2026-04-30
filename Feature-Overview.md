This page gives a high-level tour of the major systems and improvements provided by the **SW5E Module**.

It is designed to answer a simple question:

> **What does this module actually add, and where do I see it in play?**

This page is intentionally broad. For detailed instructions, use the linked feature pages in the rest of the wiki.

---

## At a glance

The SW5E Module focuses on improving the SW5E experience in Foundry by adding or refining:

- **Character sheet resource and UI improvements**
- **Starship sheet enhancements**
- **Cybernetic Augmentations**
- **Droid Customizations**
- **Maneuvers / Superiority support**
- **Powercasting and sidebar resource behavior**
- **Weapon property support**
- **SW5E-themed UI polish and presentation**

Some systems are fully automated, some are partially automated, and some are intentionally still documented as requiring **manual / GM adjudication**.

---

## Character sheet features

The module adds or refines several actor-sheet behaviors to better support SW5E character play.

### Examples
- Resource bars that appear only when they make sense
- Better visibility for Force, Tech, and Superiority-style resources
- Character-sheet layout improvements
- Better support for SW5E-specific mechanics than the stock baseline

### Typical use cases
- A Force user sees Force-related resources
- A maneuver user sees superiority-related resources
- A character without a relevant system does not see unrelated resource clutter

For more detail, see:

# Character-Sheet-Features

---

## Starship sheet enhancements

The starship sheet is one of the most heavily customized parts of the module.

### Major improvements include
- Cleaner starship sheet layout
- SW5E-appropriate **Hull Points** and **Shield Points** presentation
- Improved sidebar behavior
- Better **PLAY vs EDIT** distinctions
- Refined **Systems** tab hierarchy
- **Power Routing** as an operational control
- Removal/suppression of inherited stock vehicle UI that does not fit SW5E starships

### What this means in practice
The module tries to make the starship sheet feel like a true SW5E starship interface instead of a lightly modified stock vehicle sheet.

For more detail, see:

# Starship-Sheet-Guide

---

## Cybernetic Augmentations

The module includes an actor-level **Cybernetic Augmentations** system for appropriate non-droid actors.

### Current support includes
- augmentation management UI
- install/remove flow
- actor-level augmentation tracking
- slot/capacity logic
- derived/effective side effects
- GM override support

### Intended purpose
This system is for actors who use **cybernetic augmentations**, not droid customization.

For more detail, see:

# Cybernetic-Augmentations

---

## Droid Customizations

The module also includes a separate **Droid Customizations** system for droid actors.

### Current support includes
- droid-specific customization UI
- install/remove flow
- motor slot tracking
- parts/protocol limits
- motor upgrades
- sheet integration and summary display

### Important distinction
This is **not** the same system as Cybernetic Augmentations.

In general:
- **organic / non-droid actors** use **Cybernetic Augmentations**
- **droid actors** use **Droid Customizations**

For more detail, see:

# Droid-Customizations

---

## Maneuvers & Superiority

The module supports **Maneuvers** and related superiority-style resources.

### Current support may include
- maneuver-focused UI
- superiority dice tracking and display
- sidebar resource visibility refinements
- interaction with actor-sheet resource presentation

### Important note
Support for maneuvers and superiority may not be identical to Force/Tech systems, so always check the dedicated page for what is currently automated versus what is only displayed or tracked.

For more detail, see:

# Maneuvers-&-Superiority

---

## Powercasting and sidebar resource behavior

The module refines how sidebar resource bars and powercasting-related UI are presented.

### Typical goals of this system
- only show relevant resource bars
- avoid showing unrelated resources on the wrong actors
- better align actor sidebar behavior with how the actor is actually built and played

### Examples
- Force Points should not appear just because an actor happens to have an unrelated value path populated
- maneuver users should not be mistaken for Force users
- resource bars should better reflect real actor use

This work overlaps with:
- character sheet features
- maneuvers/superiority
- powercasting behavior

---

## Weapon property support

The module recognizes and documents many SW5E weapon properties, but support varies.

### Important distinction
A weapon property may be:
- present in item configuration
- editable on the item sheet
- partially supported by stock DND5e behavior
- approximated by compendium-authored activities
- or not truly automated at all

### In other words
“Appears on the item” does **not** always mean:
> “the property is fully implemented in gameplay code”

For more detail, see:

# Weapon-Properties-Support

And for deeper technical detail, developers should use:

# Weapon-Properties-Implementation-Status

---

## Homebrew / content authoring support

The module can support homebrew content, but compatibility depends on how that content is authored.

### Common compatibility factors
- correct item flags
- correct labels or custom labels
- supported property data
- use of the correct actor/item paths
- awareness of which systems are automated versus manual

### Examples
Homebrew content often matters most for:
- augmentations
- droid customizations
- weapon properties
- Active Effects
- custom resources or item behaviors

For more detail, see:

# Homebrew-Content-Authoring

---

## UI and theme polish

The module also includes SW5E-themed UI improvements where practical.

### Examples may include
- resource bar styling
- starship sheet visual cleanup
- item row consistency
- themed pause assets or custom UI presentation
- suppression of inherited stock UI that conflicts with SW5E presentation

These changes are generally intended to make the module feel more cohesive and less like a stock sheet with extra patches layered on top.

---

## What is fully automated vs partially supported?

One of the most important things to understand about this module is that not every feature exists at the same level of automation.

### In general, features fall into categories like:
- **Fully automated**
- **Partially automated**
- **UI/display-only**
- **Compendium-authored support**
- **Manual / GM adjudication required**

This is especially important for:
- weapon properties
- edge-case item behaviors
- advanced starship interactions
- some homebrew scenarios

If you want exact support status for a system, always check the dedicated feature page.

---

## Best pages to read next

Depending on what you care about most:

### If you are a player
Start with:
- #Character-Sheet-Features
- #Maneuvers-&-Superiority
- #Cybernetic-Augmentations
- #Droid-Customizations

### If you are a GM
Start with:
- #Starship-Sheet-Guide
- #Cybernetic-Augmentations
- #Droid-Customizations
- #Weapon-Properties-Support
- #Troubleshooting

### If you are building homebrew
Start with:
- #Homebrew-Content-Authoring
- #Active-Effect-Keys-Property-Paths
- #Weapon-Properties-Support

### If you are a developer
Start with:
- #Developer-Overview
- #Architecture-Map
- #Data-Model-&-Flags
- #Weapon-Properties-Implementation-Status

---

## Summary

The SW5E Module is not just one feature — it is a collection of systems and UI improvements designed to make SW5E play in Foundry feel more complete, more coherent, and more appropriate to the setting.

Its strongest areas include:
- starship sheet refinement
- actor resource/UI improvements
- augmentation/customization systems
- maneuver/superiority support
- practical UX cleanup for SW5E-specific gameplay

Its current limitations are usually in areas where:
- stock DND5e assumptions do not fully map to SW5E
- a feature exists in data/config but is not yet fully automated
- or a mechanic is intentionally left to manual play for now

For detailed instructions on any one system, continue into the specific wiki page for that feature.