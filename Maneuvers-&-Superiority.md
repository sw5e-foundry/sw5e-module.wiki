This page explains how **Maneuvers** and **Superiority Dice** are presented and tracked in the SW5E Module.

It focuses on:

- how maneuver-related resources appear on the sheet
- how superiority is tracked
- when superiority UI appears
- what is currently automated versus only displayed/tracked
- what users should expect from the current implementation

---

## What Maneuvers are in this module

Maneuvers are treated as a supported character subsystem with their own resource tracking and sheet presentation.

The module is designed to help maneuver users by making superiority-related information easier to see and manage, especially compared to a stock sheet that might otherwise prioritize unrelated resource bars.

---

## Superiority Dice

Superiority Dice are the main resource used by many maneuver-driven characters.

What they represent
They track how many maneuver dice the actor currently has available, how many the actor can have in total, and what die size is used.

Typical display
A superiority display may be shown in a compact format such as:

- `0 / 3d6`

This should be read as:
- current superiority dice available
- maximum superiority dice
- die size

---

## Where superiority appears

The module may show superiority-related information in one or more places depending on the current implementation:

- the **sidebar resource area**
- the **Maneuvers** view/tab
- maneuver-specific summary areas
- actor-specific resource tracking surfaces

Design goal
The actor should see the resource they actually use, instead of seeing a misleading unrelated resource bar.

For example:
- a maneuver-focused character should not show **Force Points** just because some value path exists
- that actor should instead show **Superiority Dice** if superiority is the real active resource

---

## Sidebar behavior

One of the module’s goals is to make sidebar resource visibility smarter.

Desired behavior
- maneuver/superiority users should show **Superiority Dice**
- Force users should show **Force Points**
- Tech users should show **Tech Points**
- a resource bar should only appear when it actually applies to the actor

Why this matters
Without that refinement, a maneuver-only actor can end up looking like a caster simply because of an unrelated resource path.

---

## Maneuver-related sheet content

The module may also display maneuver-related information in the main actor sheet.

Typical examples
- superiority summary
- maneuver categories
- related attack/save information
- grouped maneuver displays
- superiority usage information

This depends on the actor type, current UI pass, and which maneuver-specific views are enabled in the current module version.

---

## How superiority is tracked

The module tracks superiority through the actor’s superiority resource data.

Typical tracked values include
- current superiority dice
- maximum superiority dice
- die size
- supporting bonus/override values where applicable

This allows the UI to reflect:
- how many dice are left
- how strong those dice are
- whether the actor is at full or depleted superiority

---

## Editing superiority

Depending on the current implementation, the superiority resource may support quick editing in the same style as other sidebar resources.

Typical behavior
- users can view the current superiority state quickly
- current value may be editable
- max/die configuration may be available in a deeper config path if supported

Important note
Editing support may exist in layers:
- simple current-value editing first
- deeper override/config behavior later

So if you only see current-value interaction, that may be intentional.

---

## Current support

The Maneuvers / Superiority system currently aims to support:

- visibility of superiority resources
- superiority tracking
- actor-sheet-friendly presentation
- maneuver-related summary information
- better resource alignment than a generic stock setup

This means the module is useful for
- knowing whether a character actually has superiority
- tracking current/max superiority
- understanding maneuver-related resources at a glance

---

## What may still be partial

Not every part of maneuver gameplay is guaranteed to be fully automated.

Some parts may currently be:
- fully tracked
- partially automated
- or primarily represented for visibility/reference

Examples of areas that may still vary
- every edge-case interaction of a maneuver
- custom superiority modifications from unusual homebrew
- all Active Effect interactions unless specifically supported
- complete automation of every maneuver consequence

For advanced effect/property work, see:

# Active-Effect-Keys-Property-Paths

---

## Active Effects and superiority

If you are trying to modify superiority through effects or homebrew, the module may expose superiority-related property keys for that purpose.

Examples of things users often want
- increase superiority dice max
- change die size
- add temporary or bonus superiority values

For a property-path reference, see:

# Active-Effect-Keys-Property-Paths

For implementation status and caveats, check the developer-side documentation where applicable.

---

## Common questions

**Why do I see Force Points on a maneuver character?**  
Ideally, you should not unless the actor also actually has Force Powers. If you do, check current sidebar resource visibility behavior.

**Why don’t I see Superiority Dice?**  
Possible reasons include:
- the actor does not currently qualify for superiority display
- superiority max/current values are not populated
- the actor is not actually using a maneuver-based subsystem
- the current implementation expects maneuver items/resources to exist first

**Why does superiority show differently than Force/Tech?**  
Because superiority is a distinct resource system and may not share every exact UI behavior with powercasting.

**Can I change superiority with effects or homebrew?**  
Potentially yes, but you should check the documented property paths and caveats first.

---

## Troubleshooting checklist

If superiority or maneuver UI is not behaving as expected, check:

- Does the actor actually use maneuvers?
- Does the actor have superiority resources defined?
- Does the actor have maneuver items?
- Is the actor incorrectly showing Force/Tech resources instead?
- Is the issue a display problem, a visibility-rule problem, or a deeper mechanics problem?

If needed, continue to:

# Troubleshooting

---

## Related pages

- #Character-Sheet-Features
- #Active-Effect-Keys-Property-Paths
- #Troubleshooting
- #Compatibility-&-Limitations