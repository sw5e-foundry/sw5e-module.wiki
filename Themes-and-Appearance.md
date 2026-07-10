# Themes and Appearance

> TLDR
> 
> - SW5E themes are manual
> - the available modes are SW5E Light, SW5E Dark, Underworld Alloy, and `Off`
> - `Off` returns supported surfaces closer to stock Foundry and DND5e styling
> - not every Foundry surface is themed equally, and that is expected
> - 1.3.9 adds Advancement Manager theming, release packaging for parchment assets, and further Light/Dark/Underworld polish

This page explains how SW5E themes and appearance settings work in the SW5E Module.

If you are a player or GM and want to know why the module looks the way it does, which theme modes exist, or why changing Foundry’s own interface theme did not change the SW5E sheet theme, start here.

## What this page covers

This page will help you understand:

- which SW5E theme modes are available
- how the manual theme setting works
- what parts of the UI are intentionally themed
- what `Off` does
- what to check if icons, controls, or dialogs look wrong

## The most important idea first

The SW5E theme choice is manual.

That means the module does not automatically follow Foundry’s own `Interface` or `Applications` Light or Dark setting.

If you want to change the SW5E appearance, change the SW5E module setting directly.

## Available theme modes

The current theme choices are:

- SW5E Light
- SW5E Dark
- Underworld Alloy
- Off

## What each mode means

### SW5E Light

This is the brighter SW5E presentation layer for supported sheets and dialogs.

### SW5E Dark

This is the darker SW5E presentation layer for supported sheets and dialogs.

### Underworld Alloy

This is a distinct SW5E visual style.

### Off

`Off` disables the SW5E theme override and lets supported surfaces fall back closer to stock Foundry and DND5e styling.

This is useful if you prefer the standard platform appearance or are trying to isolate whether a visual issue is in the SW5E theme layer or a stock surface.

## What parts of the UI are intentionally themed

The SW5E theme system focuses on supported SW5E-facing surfaces such as:

- actor sheets
- item sheets
- starship sheets
- chat and roll-card surfaces
- supported dialogs and config apps
- the dnd5e Advancement Manager level-up wizard
- journal or datapad-adjacent surfaces that the module explicitly scopes

This is the important expectation to keep:

- some surfaces are heavily themed
- some surfaces mainly receive readability and contrast fixes
- some purely stock Foundry or DND5e surfaces are only lightly touched or not restyled at all

## Why not every surface looks equally “SW5E”

That is intentional.

The module is layered on top of DND5e and Foundry, not a completely separate shell. In practice, that means some parts of the UI remain close to stock behavior while other parts receive stronger SW5E visual treatment.

This is especially normal for:

- stock roll dialogs
- some configuration windows
- some inventory or system-native controls

## What improved in 1.3.9

1.3.9 is mostly a polish and packaging pass for themes, not a new theme mode.

Practical improvements include:

- Advancement Manager theming across SW5E Light, Dark, and Underworld
- parchment and logo theme assets included in the release package so packaged installs do not 404 those files
- Light and Dark surface gradient and opacity adjustments
- Underworld header watermark and button-icon contrast improvements
- Active Effect config and checkbox token scoping
- starship sidebar and control-icon polish in SW5E Light

If an older packaged install was missing parchment backgrounds, updating to a current 1.3.9 package is the first thing to try.

## Manual theme changes in practice

If you change the SW5E theme setting, the module reapplies theme classes to supported surfaces and rerenders themeable applications.

In practical terms, that means:

- open supported sheets and dialogs should generally update to the selected SW5E theme
- if a surface still looks stale, a browser reload is a good next step

## Common confusion

“I changed Foundry from Dark to Light, but the SW5E sheet stayed the same.” That is expected. The SW5E theme choice is manual.

“I want Foundry’s normal look back.” Set the SW5E theme mode to `Off`.

“Why does one dialog look more themed than another?” Because not every Foundry or DND5e surface is themed to the same degree.

“Why does the level-up wizard look different now?” Because 1.3.9 themes the Advancement Manager more completely across SW5E Light, Dark, and Underworld.

“Why were parchment backgrounds missing before?” Older packages could omit theme asset files. Current 1.3.9 packaging includes them.

## Light troubleshooting

If the module’s appearance does not look the way you expected, try these checks first:

- confirm which SW5E theme mode is actually selected
- switch to another SW5E theme and back again to verify the setting change took effect
- use `Off` to see whether the issue belongs to the SW5E theme layer or a stock surface
- reload the browser session if an already-open sheet still looks stale
- compare the issue on another supported sheet or dialog
- if parchment or logo assets are missing, confirm you are on a current packaged release rather than an incomplete local copy

If the problem is specifically about a supported surface that should clearly be themed, continue to Troubleshooting.

## Where to go next

Use the next page based on what you need:

- Sheets & Features for the broader player-facing sheet context
- Troubleshooting if the appearance still looks wrong
- Compatibility & Limitations if you want the version and expectation context

---

SW5e Module Wiki Start here: Home · Getting Started · Feature Overview · Sheets & Features

Popular topics: Blaster Reload and Ammo Use · Themes and Appearance · Starship Sheet Guide · Powercasting Configuration and Overrides

Need help? Troubleshooting · FAQ · Compatibility & Limitations

Working on the module? Developer Guide · Developer Reference · Local Setup and Workflow · Testing & Contribution

For general FoundryVTT help, please use the Foundry VTT Discord, Baileywiki’s Foundry VTT playlist, or Encounter Library’s Foundry VTT Basics playlist.
