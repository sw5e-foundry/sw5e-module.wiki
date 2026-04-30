# Active Effect Keys

This page is a quick-reference guide for building **Active Effects** on **actors** when using the **SW5E Module** with the **dnd5e** system.

Property paths below use Foundry's standard `system.*` notation on the **Actor** document.

**Use this page if you are:**

- building advanced homebrew effects
- creating enchantments or actor-side bonuses
- modifying SW5E-specific resources such as **superiority dice**, **Force points**, or **Tech points**
- contributing to the module and needing a fast actor-path reference

**This page is not:**

- a full dump of every `system.*` field in dnd5e
- a replacement for checking the exact schema in your shipped dnd5e version
- a beginner guide to Active Effects in general

## How Active Effects work

Each effect change usually has three parts:

- **Key** — the property path being targeted
- **Mode** — how the value is applied
- **Value** — the number or formula being applied

**Common modes:**

- **Add** — flat numeric bonus
- **Multiply** — scale a value
- **Override** — replace the value entirely
- **Upgrade / Downgrade** — special cases used by some dnd5e subsystems

**Best practice:** prefer fields that are **persisted on the actor** and already meant to accept overrides. Avoid targeting values that are purely **derived** during actor preparation unless you already know the system expects that.

## Practical mode guidance

**Use Add when:**

- increasing a max pool
- adding current points or dice
- applying a flat numeric bonus

**Use Override when:**

- setting a fixed die size
- forcing a known maximum
- replacing a value instead of stacking with it

**Use Multiply carefully:**

- only when you truly want scaling behavior
- be cautious with stacking effects

## Superiority

**Current superiority dice**

- **Key:** `system.superiority.dice.value`
- **Use for:** spend / recover / current-pool changes
- **Notes:** rest or recovery workflows may reset this value later

**Maximum superiority dice**

- **Key:** `system.superiority.dice.max`
- **Use for:** effects like “+2 maximum superiority dice”
- **Suggested mode:** **Add**
- **Notes:** this field may interact with progression and overrides already used by the module

**Temporary superiority dice**

- **Key:** `system.superiority.dice.temp`
- **Use for:** temporary dice support

**Per-level superiority bonus**

- **Key:** `system.superiority.dice.bonuses.level`
- **Use for:** formula-based level scaling
- **Notes:** evaluated during preparation

**Overall superiority bonus**

- **Key:** `system.superiority.dice.bonuses.overall`
- **Use for:** formula-based overall bonus
- **Notes:** evaluated during preparation

**Superiority die size**

- **Key:** `system.superiority.die`
- **Use for:** die size such as `6`, `8`, or `10`
- **Suggested mode:** **Override** for fixed results

**Maneuvers known cap**

- **Key:** `system.superiority.known.max`
- **Use for:** overriding the maximum maneuvers known where supported

**Superiority level**

- **Key:** `system.superiority.level`
- **Use for:** advanced cases only
- **Notes:** often tied to actor prep and class progression; avoid changing this unless you understand the full pipeline

**Superiority DC bonuses**

- **All:** `system.bonuses.superiority.dc.all`
- **Mental:** `system.bonuses.superiority.dc.mental`
- **Physical:** `system.bonuses.superiority.dc.physical`
- **General:** `system.bonuses.superiority.dc.general`

**Superiority warnings:**

- `system.superiority.dice.max` may be filled from progression when no explicit value exists
- derived display values should not be targeted unless they are known override points
- always test superiority changes on a copy of the actor first

## Force and Tech Points

**Force** and **Tech** point paths mirror each other.

### Force Points

**Current Force points**

- **Key:** `system.powercasting.force.points.value`

**Maximum Force points**

- **Key:** `system.powercasting.force.points.max`
- **Use for:** effects that increase the maximum pool

**Temporary Force points**

- **Key:** `system.powercasting.force.points.temp`

**Temporary Force max adjustment**

- **Key:** `system.powercasting.force.points.tempmax`

**Per-level Force point bonus**

- **Key:** `system.powercasting.force.points.bonuses.level`

**Overall Force point bonus**

- **Key:** `system.powercasting.force.points.bonuses.overall`

### Tech Points

Use the same path structure as Force points, but replace `force` with `tech`.

**Examples:**

- `system.powercasting.tech.points.value`
- `system.powercasting.tech.points.max`
- `system.powercasting.tech.points.temp`
- `system.powercasting.tech.points.tempmax`
- `system.powercasting.tech.points.bonuses.level`
- `system.powercasting.tech.points.bonuses.overall`

**Force / Tech warnings:**

- point totals are recalculated during actor preparation
- max values may interact with class progression and override fields
- test after level changes, rests, and actor updates

## Common actor keys

These are a few generic actor-side fields often useful in Active Effects.

**Maximum HP**

- **Key:** `system.attributes.hp.max`

**Temporary HP**

- **Key:** `system.attributes.hp.temp`

**Armor Class value**

- **Key:** `system.attributes.ac.value`
- **Notes:** can be version-sensitive in dnd5e

**Strength score**

- **Key:** `system.abilities.str.value`
- **Notes:** this is the **score**, not the modifier

**Strength-related bonus field**

- **Key:** `system.bonuses.abilities.str`
- **Notes:** confirm availability in your dnd5e version

**Athletics field**

- **Key:** `system.skills.ath.value`
- **Notes:** confirm exact behavior in your shipped schema

## Quick examples

**+2 maximum superiority dice**

- **Key:** `system.superiority.dice.max`
- **Mode:** `Add`
- **Value:** `2`

**+4 maximum Force points**

- **Key:** `system.powercasting.force.points.max`
- **Mode:** `Add`
- **Value:** `4`

**Set superiority die to d10**

- **Key:** `system.superiority.die`
- **Mode:** `Override`
- **Value:** `10`

**+1 current Tech point**

- **Key:** `system.powercasting.tech.points.value`
- **Mode:** `Add`
- **Value:** `1`

## Best practices

- Prefer documented, actor-persisted fields over guessed or purely derived values
- Use **Add** for flat bonuses and **Override** for fixed-value replacement
- Test on a copy of the actor before using the effect in a live game
- Re-check behavior after rests, leveling, migration-heavy updates, or class changes
- If the effect seems item-specific rather than actor-specific, confirm whether the change belongs on the item instead

## Upstream reference

- [DnD5e system documentation](https://github.com/foundryvtt/dnd5e)

Use the dnd5e docs for:

- schema verification
- Active Effect behavior
- migration notes
- version-specific path changes

## Related pages

- [[Homebrew and Content Authoring]]
- [[Developer Guide]]
- [[Developer Reference]]
- [[Testing & Contribution]]
- [[Troubleshooting]]

## Practical summary

If you only need the short version:

- use **persisted actor fields**
- be careful with **derived** values
- **superiority**, **Force points**, and **Tech points** are the most important SW5E-specific effect targets here
- always test effect behavior in the exact dnd5e version you ship with