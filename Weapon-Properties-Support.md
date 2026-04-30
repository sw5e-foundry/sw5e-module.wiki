This page explains the **current support status** of SW5E weapon properties from a **user-facing** perspective.

This page is intentionally simpler than the deeper developer reference.

It focuses on:

- what users can expect from weapon properties in play
- which properties are actually automated
- which ones are only partially supported
- which ones still require manual / GM adjudication

For a deeper technical breakdown, developers should also use:

# Weapon-Properties-Implementation-Status

---

## Important rule of thumb

A weapon property appearing on an item does **not automatically mean** the property is fully automated.

In this module, weapon properties can currently fall into several categories:

- present in item data/config only
- supported by stock DND5e behavior
- approximated through compendium-authored activities
- partially automated by module logic
- fully runtime-automated
- manual / GM adjudication required

Why this matters
A property may:
- be visible on the weapon
- be editable on the item sheet
- even have a localized label

and still **not** be fully enforced in play.

---

## What is currently strongest in automation

Some weapon properties are better supported than others.

Most clearly automated example
- **Keen**

This is one of the clearest examples of a weapon property with real dedicated runtime support in the module.

Partial runtime support
The module also provides some **reload/ammo-related UX support** for certain weapon setups, especially for properties and behaviors tied to things like:
- **Reload**
- **Power Cell**
- **Slug Cartridge**

However, this does **not** necessarily mean a complete universal SW5E reload engine exists yet.

---

## What “partially supported” often means

For many weapon properties, current support means one of the following:

**Config / data support**
The property exists in configuration and can be placed on an item.

**Stock DND5e support**
The property may behave correctly only to the extent that stock DND5e already understands a similar mechanic.

**Compendium-authored support**
The property may “work” only because a specific weapon item was authored with its own custom activities.

For example, some weapons may have authored activities that make a firing mode usable without the module having a generic property engine for that mode.

**Manual / GM adjudication**
The property is visible and documented, but players and GMs still need to apply the actual rule text manually.

---

## The biggest current gap: firing modes

The largest gap between “property exists” and “property really works” is usually the **firing-mode family**.

This includes:

- **Auto**
- **Burst**
- **Rapid**
- **Penetrating**

Why this matters
These properties are some of the most gameplay-relevant and some of the least likely to be fully supported by stock behavior alone.

Practical implication
A weapon may show these properties and may even have authored item activities for them, but that does **not** automatically mean the module has a full generic runtime rules engine enforcing:
- mode exclusivity
- ammo spend
- save DC logic
- target declaration
- rider effects
- strength-gating rules
- cover interactions
- and all related edge cases

So users should treat these as **high caution** properties unless the specific item or current implementation notes say otherwise.

---

## Reload / ammo family

The other major support area is the **reload/ammo family**.

This includes:

- **Reload**
- **Power Cell**
- **Slug Cartridge**

Current expectation
There may be practical support for:
- reload-style UX
- magazine or ammo item handling
- qualifying weapon interaction patterns

But caution
This is not the same as saying every SW5E reload/ammo rule is fully automated for all weapon/item combinations.

So users should assume:
- some reload workflows are supported
- some item types are wired more completely than others
- full universal SW5E ammo automation may still be incomplete

---

## Standard weapon-style properties

Some standard-style properties may work to the extent that stock DND5e supports comparable concepts.

Examples may include:
- **Finesse**
- **Thrown**
- **Reach**
- **Versatile**
- **Light**
- **Two-Handed**

Important caution
A property matching a familiar core DND5e keyword does **not** necessarily mean the SW5E-specific interpretation is fully identical.

So even if a property appears to work, the exact SW5E wording may still require manual checking in edge cases.

---

## Properties that may still be mostly descriptive/manual

Many properties are still best treated as descriptive/manual unless you have specific reason to believe your item/content path supports more.

These often include properties such as:

- **Disguised**
- **Hidden**
- **Fixed**
- **Interlocking**
- **Double**
- **Luminous**
- **Special**
- some requirement-style properties
- some special firing-mode interactions

What that means in practice
The property may be:
- visible on the weapon
- useful for filtering or reference
- meaningful for item authoring

but the actual game effect may still need to be enforced by:
- player judgment
- GM adjudication
- or item-specific authored activities

---

## Item-specific authored support

Some weapons may appear more functional than others because they were authored with special activities.

Example pattern
A weapon might include:
- a standard attack activity
- a separate **Burst Attack**
- a separate **Rapid Attack**

Why that matters
In that case, the item may feel supported in play, but the support is coming from:
- the specific item’s authored activities

not from:
- a fully generic weapon property runtime engine

This is especially important when comparing two weapons with the same listed properties:
- one may work better simply because it was authored more completely

---

## What users should assume

If you are using a weapon with special properties, the safest assumptions are:

You can usually trust:
- the property label itself is visible
- the item knows it has that property
- the sheet may show authored actions if the item includes them

You should verify before relying on it:
- whether the property is fully automated
- whether the property only works through an authored activity
- whether ammo/reload behavior is fully enforced
- whether the SW5E-specific rule text is implemented or still manual

---

## Best pages to check if you are unsure

If you are not sure whether a property is really supported, check:

- #Weapon-Properties-Implementation-Status
- #Troubleshooting
- #Compatibility-&-Limitations

If you are building custom weapons, also check:

- #Homebrew-Content-Authoring

---

## Common questions

**If a property appears on the weapon, does that mean it works automatically?**  
No. Visibility/config support does not always equal runtime automation.

**Why does one Burst weapon feel supported while another does not?**  
Often because one item has authored activities and the other does not.

**Does Reload mean the full ammo workflow is automated?**  
Not necessarily. There may be reload UX support without a complete universal rules engine behind it.

**Can I trust standard properties like Finesse or Thrown?**  
Sometimes, but always remember that stock DND5e support and SW5E-specific rule text are not always identical in every edge case.

---

## User-facing summary

The simplest summary is:

- some properties are **fully or partly functional**
- many are **present but not fully automated**
- item authoring matters a lot
- firing modes are the biggest current caution area
- reload/ammo support exists, but may not cover every case

If you are relying heavily on weapon property automation, especially for advanced combat behavior, check the implementation-status page before assuming full rules support.

---

## Related pages

- #Weapon-Properties-Implementation-Status
- #Homebrew-Content-Authoring
- #Troubleshooting
- #Compatibility-&-Limitations