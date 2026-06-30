# Active Effect Keys

This page is a quick-reference guide for building **Active Effects** on **actors** when using the **SW5e Module** with the **DND5e** system.

Property paths below use Foundry’s standard `system.*` and `flags.*` notation on the **Actor** document unless otherwise noted.

## Use this page if you are:

- building advanced homebrew effects
- creating enchantments or actor-side bonuses
- modifying SW5E-specific resources such as **superiority dice**, **Force points**, or **Tech points**
- applying 1.3.8-era power attack or power DC bonuses
- contributing to the module and needing a fast actor-path reference

## This page is not:

- a full dump of every `system.*` field in DND5e
- a replacement for checking the exact schema in your shipped DND5e version
- a beginner guide to Active Effects in general

## How Active Effects work

Each effect change usually has three parts:

- **Key**: the property path being targeted
- **Mode**: how the value is applied
- **Value**: the number or formula being applied

### Practical mode guidance

**Use Add when:**

- increasing a max pool
- adding current points or dice
- applying a flat numeric bonus

**Use Override when:**

- setting a fixed die size
- forcing a known maximum
- replacing a value entirely instead of stacking with it

**Use Multiply carefully:**

- only when you truly want scaling behavior
- be cautious with stacking effects

## Best-practice rule

Prefer fields that are **persisted on the actor** and already meant to accept overrides. Avoid targeting values that are purely **derived** during actor preparation unless you already know the system expects that.

## Superiority

### Current superiority dice

- **Key:** `system.superiority.dice.value`
- **Use for:** spend, recover, or current-pool changes

### Maximum superiority dice

- **Key:** `system.superiority.dice.max`
- **Use for:** effects like “+2 maximum superiority dice”
- **Suggested mode:** `Add`

### Temporary superiority dice

- **Key:** `system.superiority.dice.temp`

### Per-level superiority bonus

- **Key:** `system.superiority.dice.bonuses.level`

### Overall superiority bonus

- **Key:** `system.superiority.dice.bonuses.overall`

### Superiority die size

- **Key:** `system.superiority.die`
- **Suggested mode:** `Override`
- **Example value:** `10` for a d10

### Maneuvers known cap

- **Key:** `system.superiority.known.max`

### Superiority DC bonuses

- `system.bonuses.superiority.dc.all`
- `system.bonuses.superiority.dc.mental`
- `system.bonuses.superiority.dc.physical`
- `system.bonuses.superiority.dc.general`

## Force and Tech points

### Force points

- current: `system.powercasting.force.points.value`
- max: `system.powercasting.force.points.max`
- temp: `system.powercasting.force.points.temp`
- temp max: `system.powercasting.force.points.tempmax`
- level bonus: `system.powercasting.force.points.bonuses.level`
- overall bonus: `system.powercasting.force.points.bonuses.overall`

### Tech points

Use the same structure as Force points, replacing `force` with `tech`:

- `system.powercasting.tech.points.value`
- `system.powercasting.tech.points.max`
- `system.powercasting.tech.points.temp`
- `system.powercasting.tech.points.tempmax`
- `system.powercasting.tech.points.bonuses.level`
- `system.powercasting.tech.points.bonuses.overall`

## Power attack bonus keys

The current power bonus support includes actor-side bonus fields for power attack rolls.

### Cast-type bonus keys

- `system.bonuses.force.attack`
- `system.bonuses.tech.attack`

### Legacy or mode-specific attack bonus keys still used by the runtime

- `system.bonuses.mpak.attack`
- `system.bonuses.rpak.attack`

### What these are for

Use these when you want an effect to improve:

- Force power attack rolls
- Tech power attack rolls
- or specific melee/ranged power-attack cases

## Power save DC bonus keys

The current power bonus support also includes save DC bonus families.

### Broad cast-type DC keys

- `system.bonuses.force.dc`
- `system.bonuses.tech.dc`

### Ability-specific DC keys

These apply by casting ability:

- `system.bonuses.force.str.dc`
- `system.bonuses.force.dex.dc`
- `system.bonuses.force.con.dc`
- `system.bonuses.force.int.dc`
- `system.bonuses.force.wis.dc`
- `system.bonuses.force.cha.dc`

and the matching tech versions:

- `system.bonuses.tech.str.dc`
- `system.bonuses.tech.dex.dc`
- `system.bonuses.tech.con.dc`
- `system.bonuses.tech.int.dc`
- `system.bonuses.tech.wis.dc`
- `system.bonuses.tech.cha.dc`

### Save-target ability DC keys

These apply based on the **target’s saving throw ability** rather than the caster’s ability:

- `system.bonuses.force.save.str.dc`
- `system.bonuses.force.save.dex.dc`
- `system.bonuses.force.save.con.dc`
- `system.bonuses.force.save.int.dc`
- `system.bonuses.force.save.wis.dc`
- `system.bonuses.force.save.cha.dc`

and the matching tech versions:

- `system.bonuses.tech.save.str.dc`
- `system.bonuses.tech.save.dex.dc`
- `system.bonuses.tech.save.con.dc`
- `system.bonuses.tech.save.int.dc`
- `system.bonuses.tech.save.wis.dc`
- `system.bonuses.tech.save.cha.dc`

### Practical use

These are especially helpful for:

- class features that grant general power DC bonuses
- feats that improve only Force or only Tech powers
- powers that should get extra pressure against a specific target save ability

## Powercasting override flags

The current powercasting configuration workflow also exposes actor flag paths that can be targeted by advanced content when appropriate.

### Force-school override flags

- `flags.sw5e.powercastingOverrides.force.lgt.ability`
- `flags.sw5e.powercastingOverrides.force.lgt.pointsAbility`
- `flags.sw5e.powercastingOverrides.force.drk.ability`
- `flags.sw5e.powercastingOverrides.force.drk.pointsAbility`

### Universal Force override flags

- `flags.sw5e.powercastingOverrides.force.uni.mode`
- `flags.sw5e.powercastingOverrides.force.uni.ability`
- `flags.sw5e.powercastingOverrides.force.uni.pointsAbility`

### Related actor fields you may also see

- `system.powercasting.force.schools.lgt.attr`
- `system.powercasting.force.schools.drk.attr`
- `system.powercasting.force.schools.uni.attr`

### When to use caution

These override paths are powerful. They are best used when you deliberately want to change how an actor’s powercasting ability model works, not just to add a simple bonus.

## Common actor keys

A few generic actor-side fields are still useful in SW5E-oriented effects:

- max HP: `system.attributes.hp.max`
- temp HP: `system.attributes.hp.temp`
- AC value: `system.attributes.ac.value`
- Strength score: `system.abilities.str.value`

## Quick examples

### +2 maximum superiority dice

- **Key:** `system.superiority.dice.max`
- **Mode:** `Add`
- **Value:** `2`

### +4 maximum Force points

- **Key:** `system.powercasting.force.points.max`
- **Mode:** `Add`
- **Value:** `4`

### Set superiority die to d10

- **Key:** `system.superiority.die`
- **Mode:** `Override`
- **Value:** `10`

### +1 current Tech point

- **Key:** `system.powercasting.tech.points.value`
- **Mode:** `Add`
- **Value:** `1`

### +1 Force power save DC

- **Key:** `system.bonuses.force.dc`
- **Mode:** `Add`
- **Value:** `1`

### +1 against Dexterity save targets for Tech powers

- **Key:** `system.bonuses.tech.save.dex.dc`
- **Mode:** `Add`
- **Value:** `1`

## Best practices

- prefer documented, actor-persisted fields over guessed or purely derived values
- use `Add` for flat bonuses and `Override` for fixed-value replacement
- test on a copy of the actor before using the effect in a live game
- re-check behavior after rests, leveling, migration-heavy updates, or class changes
- if the effect seems item-specific rather than actor-specific, confirm whether the change belongs on the item instead

## Related pages

- [[Homebrew and Content Authoring]]
- [[Powercasting Configuration and Overrides]]
- [[Developer Guide]]
- [[Developer Reference]]
- [[Testing & Contribution]]
- [[Troubleshooting]]

## Practical summary

If you only need the short version:

- use **persisted actor fields**
- be careful with **derived** values
- **superiority**, **Force points**, and **Tech points** remain important SW5E-specific effect targets
- 1.3.8 also adds important **power attack**, **power DC**, and **powercasting override** paths
- always test effect behavior in the exact DND5e version you ship with
