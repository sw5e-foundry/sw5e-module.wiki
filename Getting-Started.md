This page walks through the basics of installing, enabling, and verifying the **SW5E Module** in Foundry.

The goal is to get you from:

- **module downloaded**
- to
- **module enabled and working**
- with a quick understanding of what to check first

---

## Before you begin

Make sure your Foundry setup matches the module’s intended environment.

### Recommended checks
- You are using a **supported Foundry version**
- You are using a **supported DND5e version**
- You have the **SW5E content/system environment** the module expects
- You are testing in a world where you can safely verify new UI and behavior

If you are unsure whether your setup is supported, check the **Compatibility & Limitations** page.

---

## Installation

Install the module the same way you would install any other Foundry module.

### Typical install process
1. Open **Foundry Virtual Tabletop**
2. Go to **Add-on Modules**
3. Install the module using the appropriate package link or source
4. Return to your world setup
5. Enable the module in the world where you want to use it

---

## Enable the module in your world

After installation:

1. Launch the world you want to use
2. Open **Manage Modules**
3. Enable the **SW5E Module**
4. Save module settings
5. Allow Foundry to reload the world if prompted

---

## First launch checklist

After enabling the module, verify that the world loads cleanly and that the module is active.

### What to check first
- Foundry finishes loading without major startup errors
- Actor sheets still open normally
- Starship sheets still open normally
- Existing actors/items are still visible
- No obvious missing textures or broken sheet layouts appear immediately

If something looks wrong right away, jump to **Troubleshooting** before making content changes.

---

## What to test first

The fastest way to confirm the module is actually working is to test a few key areas.

---

## Character sheet quick check

Open a normal player character and check for expected module behavior.

### Things to look for
- Sidebar resources are behaving correctly
- Force / Tech / Superiority bars appear only when appropriate
- Character sheet UI changes are visible where expected
- No obvious duplicated sections or broken layouts appear

### Good first test characters
- A **Force user**
- A **Tech user**
- A **maneuver / superiority user**
- A **plain non-caster / non-maneuver character**

This helps verify that sidebar resource visibility rules are working correctly.

---

## Starship sheet quick check

Open a starship actor and confirm the custom sheet behavior is present.

### Things to look for
- The custom starship sheet loads normally
- Sidebar durability shows **Hull Points** and **Shield Points**
- The stock **Hit Points** block is not duplicated
- The **Systems** tab is structured correctly
- **Power Routing** is visible and behaves as expected
- SoTG subtabs are present and working

### Good first checks
- Toggle between **PLAY** and **EDIT**
- Open the **Overview** tab
- Open the **Systems** tab
- Confirm the sheet does not visibly duplicate sidebar stats in Systems

---

## Cybernetic Augmentations quick check

Open a valid non-droid actor and confirm the augmentation system appears where expected.

### Verify
- The **Cybernetic Augmentations** section appears on valid actors
- The manager opens correctly
- Installed augmentations display correctly if any are present
- Droids do **not** show the augmentations UI if they are routed to **Droid Customizations** instead

---

## Droid Customizations quick check

Open a droid-species actor and verify the droid system is available.

### Verify
- The **Droid Customizations** section appears on valid droid actors
- It does **not** appear on non-droid actors
- The manager opens correctly
- Motor slots / Parts / Protocols display correctly

---

## Maneuvers / Superiority quick check

Open a character who uses maneuvers and confirm the expected resource UI appears.

### Verify
- Superiority-related UI appears where expected
- The actor does **not** incorrectly show Force Points just because maneuvers exist
- Any sidebar superiority meter or maneuver support currently implemented is behaving correctly

---

## Weapon property support quick check

If you are testing combat items or weapons, do not assume every listed property is fully automated.

### Verify
- Properties appear correctly on items
- Behaviors you expect are actually supported
- For advanced property support questions, check:
  - **Weapon Properties Support**
  - **Weapon Properties Implementation Status**

Some properties are fully automated, some are partially supported, and some still require manual adjudication.

---

## Recommended first-user path

If the module loaded successfully, this is the recommended order for learning it:

1. **Feature Overview**
2. **Character Sheet Features**
3. **Starship Sheet Guide**
4. **Cybernetic Augmentations**
5. **Droid Customizations**
6. **Troubleshooting**

---

## If something is missing

If a feature you expected does not appear:

### Check these first
- Is the actor the correct type?
- Does the actor actually meet the feature’s visibility requirements?
- Is the feature gated to **PLAY** or **EDIT** mode?
- Is the actor missing the required item/class/species/resource?
- Is the feature intentionally limited to certain content types?

Examples:
- A maneuver user should not show **Force Points** unless they actually have **Force Powers**
- A droid should use **Droid Customizations**, not **Cybernetic Augmentations**
- Some starship controls behave differently in **PLAY** vs **EDIT**

---

## If something looks duplicated

The module suppresses or replaces some inherited stock sheet elements in order to provide SW5E-specific UI.

If you still see:
- duplicate Features sections
- duplicate durability surfaces
- duplicated stock vehicle controls on starships
- or repeated content across sidebar and main body

go to **Troubleshooting** and note:
- what actor type you opened
- what tab you were on
- whether you were in **PLAY** or **EDIT**
- whether the duplication appears only for some actors or all actors

---

## If you are using homebrew content

If you are testing custom items, systems, or effects:

### Read next
- **Homebrew / Content Authoring**
- **Active Effect Keys / Property Paths**
- **Weapon Properties Support**

A lot of module features depend on:
- specific flags
- item properties
- custom labels
- or supported data structure patterns

So homebrew compatibility often depends on how the content is authored.

---

## Good baseline test world

If you are trying to confirm the module is healthy after install, it helps to test with a small set of known actors:

- one **Force user**
- one **Tech user**
- one **maneuver user**
- one **droid**
- one **starship**

That gives you fast coverage across the module’s major systems.

---

## Next page

Once installation and first checks are complete, continue to:

# [Feature Overview](Feature-Overview)

That page gives you a guided map of the module’s major systems and what each one adds.
``