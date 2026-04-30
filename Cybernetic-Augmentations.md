This page explains how **Cybernetic Augmentations** work in the SW5E Module from a user perspective.

Cybernetic Augmentations are handled as an **actor-level body modification system** for appropriate non-droid characters. They are separate from:

- normal equipment
- starship systems
- droid customization
- species editing

This page focuses on:
- who can use augmentations
- where the UI appears
- how installation/removal works
- what the current system supports
- what limitations still exist

---

## What Cybernetic Augmentations are

Cybernetic Augmentations represent installed body modifications on a character.

The module treats them as a dedicated system rather than as ordinary gear. This allows the sheet to track:

- installed augmentations
- body-slot usage
- augmentation count/capacity
- derived and effective side effects
- install/remove management flows

In practical use, augmentations are intended to feel like a distinct character progression/customization system, not just another item list.

---

## Who can use Cybernetic Augmentations

Cybernetic Augmentations are intended for **non-droid** actors.

### In general
- **organic / non-droid characters** use **Cybernetic Augmentations**
- **droid characters** use **Droid Customizations**

If you are on a droid actor and do not see the augmentations interface, that is usually intentional.

For droid-specific body modification support, see:

# Droid-Customizations

---

## Where the Augmentations UI appears

When the actor is a valid augmentation host, the sheet should display a **Cybernetic Augmentations** section and/or manager entry point.

### Typical behavior
- it appears on the actor sheet for valid actors
- it opens a dedicated manager UI
- the manager allows you to review installed augmentations and interact with the system

### If you do not see it
Check:
- whether the actor is actually a valid augmentation target
- whether the actor is being routed as a droid instead
- whether the sheet is in the appropriate state/mode for the interaction you expect

---

## What the augmentation manager does

The augmentation manager is the main interface for working with installed augmentations.

### Typical responsibilities
- viewing installed augmentations
- installing new augmentations
- removing augmentations
- checking capacity/body-slot constraints
- reviewing augmentation side effects

The exact layout may evolve over time, but the general purpose is to make augmentation management explicit and sheet-native.

---

## Installation

The module supports an install workflow for augmentations.

### In practice, this usually means:
- choosing an augmentation item
- validating whether the actor can receive it
- checking slot/capacity rules
- adding it to the actor’s installed augmentation state

### Important note
The module may support:
- normal install flow
- validation feedback
- and, in some cases, GM override behavior

That does **not** necessarily mean every lore/rules edge case is fully automated. Some install-related logic may still be intentionally partial or require GM judgment.

---

## Removal

Installed augmentations can also be removed through the augmentation system.

### What to expect
- installed entries are shown in the manager
- removal is available when appropriate
- the system updates the actor’s augmentation state when removal succeeds

### Important note
If a confirmation flow is present, that is intentional and helps prevent accidental destructive changes.

---

## Installed augmentations

The sheet/manager can display installed augmentations directly.

### Common information shown
- augmentation name
- installation state
- sometimes source/category metadata
- installed count/capacity impact
- any relevant summary/effect information already supported by the system

The exact details shown may vary depending on the current implementation pass.

---

## Body slots and capacity

Cybernetic Augmentations are not intended to be unlimited.

The augmentation system tracks some form of capacity/body-slot logic so that augmentation use has structure and limits.

### Why this matters
This prevents augmentations from behaving like:
- ordinary inventory clutter
- or infinitely stackable passive upgrades

Instead, the actor’s body-mod state is something the sheet can manage and validate.

---

## Derived and effective side effects

One of the major reasons augmentations are handled through a dedicated system is that they can affect the actor in ways beyond “just being installed.”

### The system may support things like
- derived side effects
- effective actor changes
- threshold-based behavior
- augmentations counting toward larger rules consequences

### Important note
Some side effects may be fully automated, while others may still be partly represented through:
- display
- state tracking
- or GM adjudication

So if a property appears on the sheet, do not automatically assume every edge case is fully enforced in code.

---

## GM overrides

The augmentation system may include GM-facing override/force behavior.

### Why this exists
Sometimes a GM may need to:
- bypass a validation edge case
- test a build
- support unusual content
- or resolve a custom/homebrew situation

### Important note
Overrides are powerful and should be used intentionally.
If something only works when forced, that may indicate:
- actor setup is incomplete
- the content is not authored correctly
- or the rule edge case is not fully automated

---

## Routing and droid distinction

One of the most important things to understand is that **Cybernetic Augmentations** and **Droid Customizations** are separate systems.

### If the actor is routed as a droid
You should expect:
- **Droid Customizations**
- **not Cybernetic Augmentations**

### If the actor is not routed as a droid
You should expect:
- **Cybernetic Augmentations**
- assuming the actor otherwise qualifies

This distinction is intentional and helps keep body modification rules clearer.

---

## Homebrew support

Homebrew augmentations can work with the module, but they need to be authored in a way the system recognizes.

### Common requirements may include
- the correct item type
- the correct custom label / routing signal
- the correct item flags or metadata
- data that matches the current augmentation workflow

If you are authoring homebrew content, continue to:

# Homebrew-Content-Authoring

And for technical property paths / effect keys, see:

# Active-Effect-Keys-Property-Paths

---

## What is currently supported vs not fully automated

The augmentation system is one of the more advanced systems in the module, but it is still important to distinguish between:

- **fully automated**
- **partially automated**
- **tracked/displayed only**
- **manual / GM adjudicated**

### In general, current support may include
- actor-level augmentation storage
- install/remove flow
- manager UI
- slot/capacity tracking
- derived/effective state handling

### But not every edge case is guaranteed
Always check the current implementation notes if you are depending on:
- highly specific rule interactions
- unusual homebrew augmentation chains
- or very advanced automation assumptions

---

## Common questions

### Why do I not see Cybernetic Augmentations on this actor?
Usually because:
- the actor is not a valid augmentation host
- or the actor is being routed as a droid and should use **Droid Customizations** instead

### Why does this actor show Droid Customizations instead?
Because the actor is being treated as a droid for body modification purposes.

### Why won’t an augmentation install?
Possible reasons include:
- invalid target actor
- capacity/body-slot rules
- content not authored in a compatible way
- a rule edge case that still requires GM adjudication

### Why does this only work with GM override?
Usually because validation is preventing a normal install path and the GM is bypassing it intentionally.

---

## Troubleshooting checklist

If something is not behaving as expected, check:

- Is this actor a valid non-droid augmentation target?
- Is the actor accidentally routed as a droid?
- Is the augmentation item authored in a way the module recognizes?
- Is the actor at slot/capacity limits?
- Is the feature you expect fully automated, partially automated, or manual-only?

If needed, continue to:

# Troubleshooting

---

## Related pages

For more detail, continue to:

- #Droid-Customizations
- #Character-Sheet-Features
- #Homebrew-Content-Authoring
- #Active-Effect-Keys-Property-Paths
- #Troubleshooting
- #Compatibility-&-Limitations
