This page explains the major **character sheet enhancements** provided by the SW5E Module.

It is written from a **user-first** perspective and focuses on:

- what appears on the sheet
- when it appears
- what can be interacted with
- and what is currently automated versus simply displayed

If you are looking for deeper technical details, use the **Developer Guide** pages instead.

---

## What this page covers

The SW5E Module refines character sheets in several ways, including:

- smarter **sidebar resource visibility**
- support for **Force**, **Tech**, and **Superiority-style** resources
- expanded support for **Maneuvers**
- support for **Cybernetic Augmentations**
- support for **Droid Customizations**
- improved sheet behavior for SW5E-specific systems

Not every actor will show every system. Most features only appear when they are actually relevant to the actor.

---

## Resource bars in the sidebar

One of the most noticeable changes on character sheets is the sidebar resource area.

The module tries to make sure the sidebar shows the **resources the actor actually uses**, instead of showing unrelated bars that do not apply to that character.

### Examples
- A **Force user** should show **Force Points**
- A **Tech user** should show **Tech Points**
- A **maneuver/superiority user** should show **Superiority Dice**
- A character without a given system should generally **not** show a resource bar for that system

This helps keep the sidebar more useful and less cluttered.

---

## Force Points

### When they appear
The **Force Points** bar should appear for actors who actually use **Force Powers**.

### What it is for
It tracks the actor’s available Force resource pool and allows quick reference (and, where supported, quick editing) from the sidebar.

### What to expect
- real Force users should see it
- characters who do not use Force powers should not see it just because some unrelated value exists in the data
- if the bar appears unexpectedly, check the actor’s powers and casting setup

---

## Tech Points

### When they appear
The **Tech Points** bar should appear for actors who actually use **Tech Powers**.

### What it is for
It tracks the actor’s available Tech resource pool and behaves similarly to Force Points.

### What to expect
- Tech-focused characters should see it
- non-Tech characters should not see it unless they truly use Tech powers
- NPC behavior may differ slightly if a stat block uses prepared caster-level data rather than a full item list

---

## Superiority Dice

### When they appear
The **Superiority Dice** bar should appear for actors who meaningfully use **Maneuvers / Superiority**.

### What it is for
It provides a sidebar-friendly way to track:
- current superiority dice
- maximum superiority dice
- die size (if shown in the current implementation)

### Example display
A common format may look like:

- `0 / 3d6`

This means:
- **0** dice currently available
- **3** dice maximum
- each die is a **d6**

### Why it matters
This keeps maneuver users from having to rely on an unrelated resource bar like Force Points when the actor is actually using a superiority-based system.

---

## Hit Points and durability resources

Character sheets continue to show their normal durability resources, such as:

- **Hit Points**
- **Hit Dice**

These should continue behaving as expected unless a specific subsystem modifies them.

The module’s main changes are generally about **additional SW5E-specific resources**, not replacing the standard core character durability display.

---

## Maneuvers

The module supports **Maneuvers** and superiority-style resource tracking in the character-sheet experience.

### What this usually means
- maneuver-related UI appears when the actor uses maneuvers
- superiority resources may be shown in the sidebar
- maneuver categories, save values, and related summary information may be visible on relevant sheet tabs

### Important note
Not every part of Maneuver behavior is necessarily automated to the same degree. Some parts may be:
- fully tracked
- partially automated
- or primarily displayed for convenience

For full detail, see:

# Maneuvers-&-Superiority

---

## Cybernetic Augmentations

For valid non-droid actors, the module adds support for **Cybernetic Augmentations**.

### What users will see
- an augmentation section on the character sheet when appropriate
- a manager UI for install/remove and review
- installed augmentation display
- visibility and usability rules based on actor type/routing

### Important distinction
Cybernetic Augmentations are intended for **non-droid** body modification workflows.

For more detail, see:

# Cybernetic-Augmentations

---

## Droid Customizations

For droid actors, the module uses **Droid Customizations** instead of Cybernetic Augmentations.

### What users will see
- a droid-specific customization section
- install/remove support
- motor slot tracking
- parts/protocol limits
- droid-specific customization UI

### Important distinction
If an actor is routed as a droid, the actor should use **Droid Customizations**, not Cybernetic Augmentations.

For more detail, see:

# Droid-Customizations

---

## Sheet sections that appear only when relevant

A recurring design principle in this module is:

> **Only show the UI the actor actually needs.**

That means some sheet elements only appear when the actor has the relevant content, progression, or resource type.

### Examples
- Force Points should not appear for a maneuver-only actor
- Droid Customizations should not appear on a normal humanoid character
- Cybernetic Augmentations should not appear on droid-routed actors
- Superiority Dice should not appear on an actor who does not use maneuvers/superiority

This helps reduce clutter and makes the sheet easier to understand at a glance.

---

## PLAY vs EDIT behavior

Some parts of the sheet behave differently depending on whether the sheet is in **PLAY** mode or **EDIT** mode.

### General rule of thumb
- **PLAY mode** emphasizes use, reference, and operational interaction
- **EDIT mode** emphasizes setup, configuration, and management

### Practical examples
Depending on the system:
- a resource may still be usable/adjustable in PLAY
- a configuration panel may only be editable in EDIT
- some list controls or item actions may change between modes

If something is visible but not editable, check whether the sheet is currently in the correct mode.

---

## What is automated vs what is just displayed?

Not every visible sheet feature is equally automated.

Some features are:
- **fully automated**
- **partially automated**
- **display-only**
- or still require **manual / GM adjudication**

### Good rule to remember
If a feature appears on the sheet, that does **not always** mean every edge case for that feature is mechanically enforced by code.

This is especially true for:
- weapon properties
- advanced maneuver/property interactions
- some homebrew content
- some hybrid or partially-authored item behaviors

For more detail, see:
- #Weapon-Properties-Support
- #Compatibility-&-Limitations

---

## Common questions

### Why do I not see Force Points?
Usually because the actor does not actually have **Force Powers** or is not being treated as a Force user by the module’s current visibility rules.

### Why do I see Superiority Dice instead of Force Points?
Because the actor appears to be a **maneuver/superiority user** rather than a Force user.

### Why do I see Droid Customizations instead of Augmentations?
Because the actor is being routed as a **droid**.

### Why does a section only appear on some characters?
Because many module features are intentionally **conditional** and only show when relevant.

---

## Troubleshooting checklist

If a character sheet feature does not look right, check:

- Is the actor the correct type?
- Does the actor actually have the relevant powers/items/resources?
- Is the actor in **PLAY** or **EDIT** mode?
- Is this a Force user, Tech user, maneuver user, droid, or standard character?
- Is the feature fully automated, or only partially supported?

If needed, continue to:

# Troubleshooting

---

## Related pages

For more detail, continue to:

- #Maneuvers-&-Superiority
- #Cybernetic-Augmentations
- #Droid-Customizations
- #Weapon-Properties-Support
- #Troubleshooting
- #Compatibility-&-Limitations
``