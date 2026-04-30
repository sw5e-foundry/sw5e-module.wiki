# Active Effect Keys

This page is a quick reference for building **Active Effects** on actors when using the **SW5E Module** with the **dnd5e** system.

These paths use Foundry’s usual `system.*` notation on the **Actor** document.

This page is mainly for:

- advanced homebrew authors
- GMs building custom effects
- contributors working with actor-side effect data
- anyone trying to modify SW5E-specific resources through Active Effects

If you only need player-facing help, this is probably not the right page to start with.

## What this page covers

This page focuses on **actor-side Active Effect property keys**, especially for:

- **Superiority**
- **Force points**
- **Tech points**
- a small set of other commonly used actor fields

This is **not** a complete dump of every `system.*` path in dnd5e. It is a curated reference for SW5E-on-dnd5e usage.

---

## How dnd5e effects work

Each Active Effect change usually has three main parts:

- a **key**  
  the property path you are targeting
- a **mode**  
  such as `ADD`, `MULTIPLY`, `OVERRIDE`, `UPGRADE`, `DOWNGRADE`, or `CUSTOM`
- a **value**  
  often a number or formula string evaluated with the actor’s roll data

In practice, you should prefer targeting fields that are:

- **persisted on the actor**
- intended to be changed or overridden
- already respected by the sheet or preparation pipeline

Be careful with **derived** values. Many of them are recomputed during actor preparation. If you target a purely derived value with an Active Effect, the change may:

- do nothing
- get overwritten on the next prepare
- or fight the system in unpredictable ways

---

## Effect modes

Here is the practical version of when to use each mode:

### Add

Use **Add** for flat bonuses to numeric values.

Common examples:

- `+2` to a maximum pool
- `+1` to a current resource
- `+4` to a points maximum

### Multiply

Use **Multiply** when you truly want to scale a value.

Be careful with stacking. Multipliers can get messy fast if multiple effects are applied.

### Override

Use **Override** when you want to replace a value entirely.

Common example:

- setting a die size to `10`

### Upgrade / Downgrade

These may be used in some dnd5e subsystems, but you should check your current dnd5e behavior before relying on them for SW5E-specific workflows.

---

## Superiority

The following keys are commonly relevant to **maneuvers** and **superiority dice**.

### `system.superiority.dice.value`

Use this for the **current** superiority dice remaining.

This is usually the most appropriate target for:

- spending dice
- recovering dice
- temporary current-pool adjustments

Keep in mind that rest hooks or other system workflows may reset this value later.

### `system.superiority.dice.max`

Use this for the **maximum** superiority dice.

This is often the right choice for effects like:

- “+2 maximum superiority dice”

In many cases, **Add** is the most natural mode here.

### `system.superiority.dice.temp`

Use this for **temporary superiority dice**.

### `system.superiority.dice.bonuses.level`

A formula-based bonus field evaluated during preparation.

Use this when the intended design is a **per-level** bonus to the superiority pool.

### `system.superiority.dice.bonuses.overall`

A formula-based bonus field evaluated during preparation.

Use this for a more general bonus to the superiority pool.

### `system.superiority.die`

Use this for the superiority **die size**.

Examples:

- `6`
- `8`
- `10`

If you want a fixed die size, **Override** is usually the safest mode.

### `system.superiority.known.max`

Use this for the maximum number of **maneuvers known**, where the sheet and preparation logic respect it.

### `system.superiority.level`

This is a more preparation-sensitive field.

It is often tied to class progression or related actor prep logic. Avoid overriding this unless you understand the actor’s preparation path and know that this field is the right target.

### `system.bonuses.superiority.dc.all`

Use this for a formula bonus to **all superiority save DCs**, where that bonus path is respected by the prep workflow.

### `system.bonuses.superiority.dc.mental`

Use this for superiority save DC bonuses specific to **mental** maneuvers.

### `system.bonuses.superiority.dc.physical`

Use this for superiority save DC bonuses specific to **physical** maneuvers.

### `system.bonuses.superiority.dc.general`

Use this for superiority save DC bonuses specific to **general** maneuvers.

### Superiority caveats

A few important things to remember:

- `system.superiority.dice.max` may be filled from progression when no explicit value is present
- an **Add** effect can still be appropriate, but you should test it on a copy of the actor
- some superiority-related display values are derived and should not be targeted directly unless you know they are meant to be overridden

---

## Force and Tech Points

**Force** and **Tech** point structures mirror each other.

That means if a Force key exists in this pattern, the Tech version usually follows the same structure with `force` replaced by `tech`.

### Force point keys

#### `system.powercasting.force.points.value`

Current **Force points**.

Use this for current-pool changes such as:

- spending points
- restoring points
- applying a temporary increase to the current value

#### `system.powercasting.force.points.max`

Maximum **Force points**.

This is usually the right place for effects that increase the maximum pool.

#### `system.powercasting.force.points.temp`

Temporary Force point pool.

#### `system.powercasting.force.points.tempmax`

Temporary adjustment to the Force point maximum.

#### `system.powercasting.force.points.bonuses.level`

Per-level formula bonus for Force points.

#### `system.powercasting.force.points.bonuses.overall`

Overall formula bonus for Force points.

### Tech point keys

Replace `force` with `tech` in the same path structure.

Examples:

#### `system.powercasting.tech.points.value`

Current **Tech points**.

#### `system.powercasting.tech.points.max`

Maximum **Tech points**.

#### `system.powercasting.tech.points.temp`

Temporary Tech point pool.

#### `system.powercasting.tech.points.tempmax`

Temporary adjustment to the Tech point maximum.

#### `system.powercasting.tech.points.bonuses.level`

Per-level formula bonus for Tech points.

#### `system.powercasting.tech.points.bonuses.overall`

Overall formula bonus for Tech points.

### Force and Tech caveats

Keep these in mind:

- point totals are recalculated during actor preparation
- maximum values may interact with class progression and overrides
- test after level changes and rests if your effect modifies point behavior

---

## Common actor keys

This is only a small subset of generic actor fields that are often useful in Active Effects.

For a full list, always check your current **dnd5e** system documentation and schema.

### `system.attributes.hp.max`

Maximum HP.

This interacts with preparation and may also be affected by other effects, class logic, or actor configuration.

### `system.attributes.hp.temp`

Temporary HP.

### `system.attributes.ac.value`

Armor Class value or AC-related field.

This can be version-sensitive in dnd5e, so verify it in the exact version you are shipping with.

### `system.abilities.str.value`

The **Strength score**, not the modifier.

Because this is the score itself, your mode choice matters a lot.

### `system.bonuses.abilities.str`

A bonus field for Strength-related checks or saves, if present in your dnd5e version.

### `system.skills.ath.value`

A skill field related to Athletics.

Always confirm skill key usage and structure in the exact dnd5e version you are targeting.

---

## Examples

### Add 2 maximum superiority dice

**Key:**
```text
system.superiority.dice.max
```

**Mode:**
```text
Add
```

**Value:**
```text
2
```

### Add 4 maximum Force points

**Key:**
```text
system.powercasting.force.points.max
```

**Mode:**
```text
Add
```

**Value:**
```text
4
```

### Set superiority die to d10

**Key:**
```text
system.superiority.die
```

**Mode:**
```text
Override
```

**Value:**
```text
10
```

### Add 1 current Tech point

**Key:**
```text
system.powercasting.tech.points.value
```

**Mode:**
```text
Add
```

**Value:**
```text
1
```

---

## Best practices

- Prefer fields that are **persisted** and clearly meant to be changed
- Avoid targeting purely **derived** display values unless you know the system expects that
- Use **Add** for flat numeric bonuses
- Use **Override** for fixed-value replacement
- Test on a copy of the actor before using the effect in a live game
- Re-check behavior after:
  - rests
  - leveling
  - class changes
  - migration-heavy updates

---

## Upstream references

- [DnD5e system documentation](https://github.com/foundryvtt/dnd5e)

Use the dnd5e docs for:

- Active Effect behavior
- data model details
- migration notes
- version-specific schema changes

---

## Related pages

- [[Homebrew and Content Authoring]]
- [[Developer Guide]]
- [[Developer Reference]]
- [[Testing & Contribution]]
- [[Troubleshooting]]

---

## Practical summary

If you want the shortest useful summary of this page, it is this:

- use documented **actor-side property paths**
- prefer **persisted** fields over purely derived values
- **Superiority**, **Force points**, and **Tech points** are the most important SW5E-specific effect targets here
- test carefully whenever you modify values that interact with actor preparation