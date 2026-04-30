Droid Customizations are the module’s body-modification system for **droid actors**.

This system is separate from **Cybernetic Augmentations** and is designed specifically for droid characters. If an actor is routed as a droid, that actor should use **Droid Customizations**, not augmentations.

This page explains:

- who uses Droid Customizations
- where the UI appears
- how motor slots work
- how Parts and Protocols behave
- what is currently supported
- what is still partially manual or GM-guided

---

## What Droid Customizations are

Droid Customizations represent installed upgrades, modifications, and internal systems on a droid body.

The module treats them as an **actor-level customization system**, which allows it to track:

- installed customizations
- motor slot capacity
- Parts and Protocols counts
- install/remove workflows
- droid-specific limits and upgrades

This is not intended to be the same system as standard equipment or inventory.

---

## Who uses Droid Customizations

Droid Customizations are intended for **droid actors**.

### Current routing model
The module currently determines droid-host eligibility using the actor’s **species**.

If the actor’s species is one of the droid classifications, the actor should use **Droid Customizations**.

### Important distinction
- **Droid actors** → **Droid Customizations**
- **Non-droid actors** → **Cybernetic Augmentations** (if otherwise valid)

If you are on a normal humanoid or non-droid character and do not see Droid Customizations, that is usually expected.

---

## Where the UI appears

For valid droid actors, the sheet should include a **Droid Customizations** section.

### Typical behavior
- a summary block appears on the actor sheet
- a **Manage** action opens the Droid Customizations manager
- installed customizations and capacity information are visible there

The exact placement may vary depending on the current sheet version, but it is intended to feel like a native actor-sheet subsystem rather than a random extra item list.

---

## What the summary shows

The sheet summary is designed to give a droid player or GM a quick view of the customization state.

### Common information shown
- total installed customizations
- current motor slots used / available
- Parts count and limit
- Protocols count and limit
- current customization state at a glance

This allows users to see whether the droid is at capacity without opening deeper configuration every time.

---

## Motor slots

Motor slots are the primary capacity system for Droid Customizations.

### What they do
A droid starts with a limited number of motor slots and can expand that capacity through upgrades.

### In practice
Motor slots determine how many customizations the droid can support overall.

### What to expect
The manager should make it clear:
- how many slots the droid currently has
- how many are used
- how many remain available

---

## Parts and Protocols

Droid Customizations are divided into two broad categories:

- **Parts**
- **Protocols**

### Why this matters
These categories do not just exist for flavor. They are part of the customization limit system.

### Parts
Parts represent physical/structural or hardware-like droid upgrades.

### Protocols
Protocols represent software, logic, behavioral, or integrated systems functions.

### Limits
The module tracks how many of each category the droid currently has and compares that to the actor’s allowed limits.

---

## Installation

The system supports installing Droid Customization items onto a valid droid actor.

### Installation workflow typically includes
- choosing a valid customization item
- checking whether the actor is a valid droid host
- checking motor slot capacity
- checking category limits (Parts / Protocols)
- adding the customization to the actor’s installed state

### Important note
The install workflow is structured and validated, but that does **not** necessarily mean every lore or edge-case rule is fully automated.

Some situations may still require GM judgment.

---

## Removal

Installed customizations can also be removed.

### What to expect
- installed entries appear in the manager
- removal is performed through the manager workflow
- the actor’s customization state updates when removal succeeds

If a confirmation step appears, that is intentional and helps prevent accidental changes.

---

## Motor upgrades

The system supports upgrading a droid’s motor slot capacity.

### Why this matters
Droids are not intended to have unlimited customization capacity from the start.

### What users should expect
- the manager can show current motor slot total
- upgrade targets may be available
- upgrade cost/time information may be shown depending on the current implementation
- upgrading increases the number of available customization slots

---

## How customizations are identified

The module can identify Droid Customization content through module-recognized item metadata and routing rules.

### In practice, this may include
- dedicated item flags
- custom label routing
- existing item data used to identify a customization as a valid droid item

This matters most for:
- compendium content
- homebrew content
- migration/compatibility behavior

For homebrew guidance, see:

# Homebrew-Content-Authoring

---

## Current support

The Droid Customizations system currently focuses on:

- droid-specific UI
- install/remove flow
- actor-level storage
- motor slots
- Parts / Protocols limits
- customization visibility and management

### This means the system is useful today for
- tracking what is installed
- validating limits and capacity
- managing upgrades
- supporting droid-specific customization workflows

---

## What may still be partial

Not every possible Droid Customization edge case is guaranteed to be fully automated.

Depending on the system version, some areas may still be:

- partially automated
- display/tracking focused
- GM-guided for unusual edge cases

### Examples of possible partial areas
- very custom content behavior
- edge-case item interactions
- unusual homebrew combinations
- any customization logic that goes beyond currently implemented capacity/management rules

Always check the current implementation notes if you are relying on advanced automation assumptions.

---

## Common questions

**Why do I not see Droid Customizations on this actor?**  
Usually because the actor is not currently being routed as a droid.

**Why do I see Cybernetic Augmentations instead?**  
Because the actor is being treated as a non-droid body-modification host.

**Why can’t I install this customization?**  
Common reasons include:
- invalid actor type
- no available motor slots
- Parts/Protocols limits reached
- content not authored in a recognized way

**Why is this droid at capacity?**  
Because the current installed Parts/Protocols and motor slots already meet or exceed the actor’s current limits.

---

## Troubleshooting checklist

If Droid Customizations are not behaving as expected, check:

- Is the actor actually a droid?
- Is the actor using the droid routing path rather than augmentation routing?
- Does the item qualify as a Droid Customization?
- Does the actor have available motor slots?
- Are Parts or Protocol limits already reached?
- Is the issue a current automation gap rather than a data problem?

If needed, continue to:

# Troubleshooting

---

## Related pages

- #Cybernetic-Augmentations
- #Character-Sheet-Features
- #Homebrew-Content-Authoring
- #Troubleshooting
- #Compatibility-&-Limitations