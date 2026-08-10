# Starship Combat, Conditions, and System Damage

> TLDR
> 
> - starship combat state now lives across the Effects tab, the sidebar, and the token HUD
> - System Damage is a real escalating penalty system
> - Destruction Saves matter when the ship is at Hull 0
> - Used, Slowed, and Cover are visible starship-facing statuses, not just hidden flags
> - 1.3.9 adds flat Damage Reduction from Starships of the Galaxy, with sidebar display and an optional automation setting
> - In the 1.4.0 feature set: optional Hull/Shield token bars; Role Override movement baselines; Power Routing and Slowed each apply once to Space/Turn

This page explains the combat-state side of starships in the SW5E Module.

If you are a GM and want a direct answer to how System Damage, Destruction Saves, starship conditions, Damage Reduction, and token HUD statuses work together, start here.

## What this page covers

This page will help you understand:

- what System Damage means
- how Destruction Saves work
- how starship conditions are represented
- what Used, Slowed, and Cover mean in the UI
- how flat Damage Reduction works
- what the token HUD is showing versus what the sheet is showing

## The big idea

The current starship workflow does more than show ship stats.

It also tracks and presents a starship’s combat state through:

- the Effects tab
- the sidebar
- the token HUD

That means starship combat state is no longer a hidden or purely manual layer. It is part of the active supported workflow.

## System Damage

System Damage is one of the most important starship systems.

At a high level, rising System Damage represents a ship becoming less reliable and more dangerous to operate.

### What the levels do

- Level 1+: disadvantage on starship skill and ability checks
- Level 2+: slowed movement contribution
- Level 3+: outgoing attack and save disadvantage
- Level 4+: effective Hull, Shield, and Regen caps
- Level 5+: Used latch behavior
- Level 6: catastrophic helper state

You do not need to memorize every detail immediately, but you should know that System Damage is a real gameplay state, not just a note on the side.

## Where System Damage appears

You will usually see System Damage in places such as:

- the sidebar pips
- starship state displays
- token HUD icon sync when System Damage is above 0

If a player asks “why is this ship suddenly performing worse?”, System Damage is one of the first things a GM should check.

## Destruction Saves

Destruction Saves are part of the current starship destruction workflow.

### When they matter

The Destruction Save tray appears when the ship is at Hull 0.

### What the roll uses

The roll uses the stock DND5e D20 roll configuration dialog rather than a completely custom SW5E-only roller.

### Practical outcomes to remember

- a failure can push the ship deeper into trouble
- a natural 1 increases the danger further by incrementing System Damage
- a natural 20 restores Hull to 1 and resets the counters
- three successes stabilize the ship

This is the kind of system where the user-facing lesson is more important than memorizing every exact internal step: a ship at Hull 0 is still in an active, escalating state, not just “at zero and done.”

## Flat Damage Reduction

1.3.9 replaces the older armor-based ion, lightning, and necrotic resistance modeling with flat Damage Reduction from Starships of the Galaxy.

### What flat DR means in play

When flat DR automation is enabled:

- effective DR is subtracted from total attack damage against the starship
- if DR would reduce the damage to 0, the attack still deals a minimum of 1 damage
- DR is intended for attack damage, not as a general “ignore every damage source forever” switch

### Where the DR value comes from

Effective DR can come from:

- equipment and plating Active Effects
- a manual sidebar override, which takes precedence when set

### Where users see it

- Play mode shows Damage Reduction on the sidebar only when effective DR is greater than 0
- Edit mode shows a numeric field for the manual override
- clearing the Edit field removes the override and returns to equipment-based DR
- In the 1.4.0 feature set, PLAY presentation uses a left-aligned DR label with a right-aligned value aligned with Max Fires/Round

### Hull / Shield token resources

Optional Token / Prototype Token resource bars for **Starship Hull** and **Starship Shields** are documented on [[Starship Sheet Guide]] and [[Attribute and Active Effect Keys|Active Effect Keys]] (`sw5e.starshipHull` / `sw5e.starshipShields`). Chat-card / stock Hit Points damage continues to use dnd5e shield-first handling.

### Movement, Slowed, and Power Routing

In the 1.4.0 feature set, combat Space and Turn speeds use Role Override Active Effects on `system.attributes.movement.space` and `.turn` as the prepared baseline, then apply Power Routing once and Slowed once. Slowed does not compound on sheet re-derivation and does not change Travel Speed or Travel Pace.

### World setting

There is a world setting that toggles flat DR automation.

That means a table can:

- use the SotG flat DR workflow
- or turn the automation off if the table prefers a different house approach

This is intentional flexibility, not a missing feature.

### Content note

Newer Drake’s Shipyard ships use the `starship` AC calculation mode and the flat DR data shape. Older world-copied ships or armor may still need a refresh, re-import, or migration pass before they match a fresh compendium example.

## Starship conditions

Starship conditions are represented on the starship-only Effects surface.

Common conditions include:

- Blinded
- Disabled
- Ionized
- Invisible
- Shocked
- Slowed
- Stalled
- Stunned
- Tractored
- Used

These are not just decorative labels. They are part of the supported combat-state workflow.

## Slowed

Slowed is worth calling out separately because the UI exposes it as explicit levels.

In practical use, this means:

- Slowed is not just “on” or “off”
- the current slowed state can matter to movement and visible token status
- the HUD and the sheet can both reflect that state

## Used

Used is another important starship-facing status.

For most users, the practical meaning is:

- it is part of the visible operational state of the ship
- it can be shown in both the sheet workflow and the token HUD
- higher System Damage can interact with Used behavior

## Cover

Cover is also represented as part of the starship token-state experience.

This helps the token HUD reflect not only damage state, but also meaningful combat-facing status information.

## Token HUD behavior

The starship token HUD now participates directly in the supported combat-state workflow.

The HUD can display starship-only status icons such as:

- Used
- Slowed 1 through 4
- Cover
- System Damage display state

The important mental model is:

- the sheet is where you manage and understand the ship
- the token HUD is where you see and sometimes toggle fast combat-facing state

If the token icons look wrong, compare them to the ship’s Effects tab and sidebar state rather than judging the HUD in isolation.

## What the Effects tab is for

On a starship, the Effects tab is not only for generic Active Effects bookkeeping.

It is one of the most important starship combat-state surfaces because it helps present:

- starship-only conditions
- current combat-state controls
- related visibility into how the ship is functioning

## Common confusion

“Why is the token showing a System Damage icon?” Because the current workflow syncs starship combat-state visibility to the token HUD.

“Why did the ship get worse even though the sheet still opened normally?” Because the ship can remain usable while still carrying meaningful System Damage penalties.

“Why did the Destruction Save use a stock-looking d20 dialog?” Because that path intentionally uses the stock DND5e roll configuration dialog.

“Where do I manage these conditions?” Start on the starship Effects tab, then compare the token HUD if needed.

“Why don’t I see Damage Reduction in Play mode?” Because Play only shows the row when effective DR is greater than 0. Switch to Edit if you want to set or clear a manual override.

“Why is my old ship still showing ion or lightning resistance instead of flat DR?” Older copied content may still use the previous data shape. Compare it to a fresh Drake’s Shipyard example and refresh or re-import if needed.

## Light troubleshooting

If starship combat state is not behaving as expected, check:

- whether the actor is actually a current starship
- whether the issue is on the sheet, the token HUD, or both
- whether System Damage is already present
- whether the ship is at Hull 0 and therefore in the Destruction Save state
- whether the condition is a starship-specific one rather than a normal creature expectation
- whether flat DR automation is enabled, and whether a manual sidebar override is set

If needed, continue to Troubleshooting and Starship Sheet Guide.

## Where to go next

Use the next page based on what you need:

- Starship Sheet Guide for the broader sheet layout
- Troubleshooting if the combat state looks wrong
- Compatibility & Limitations if you are checking version and migration expectations

---

SW5e Module Wiki Start here: Home · Getting Started · Feature Overview · Sheets & Features

Popular topics: Blaster Reload and Ammo Use · Themes and Appearance · Starship Sheet Guide · Powercasting Configuration and Overrides

Need help? Troubleshooting · FAQ · Compatibility & Limitations

Working on the module? Developer Guide · Developer Reference · Local Setup and Workflow · Testing & Contribution

For general FoundryVTT help, please use the Foundry VTT Discord, Baileywiki’s Foundry VTT playlist, or Encounter Library’s Foundry VTT Basics playlist.
