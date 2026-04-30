This page explains how to use the **starship sheet** in the SW5E Module.

The starship sheet is one of the most heavily customized parts of the module. It is designed to feel more like a real **SW5E starship interface** and less like a lightly modified stock vehicle sheet.

This guide focuses on:

- what appears on the starship sheet
- what each area is for
- what changes between **PLAY** and **EDIT**
- what is currently operational, informational, or configuration-oriented

---

## What this page covers

The starship sheet includes:

- a **custom sidebar**
- a **cleaned-up durability display**
- **SoTG subtabs** for major ship sections
- a refined **Systems** tab
- **Power Routing** as an operational control
- improved separation between:
  - ship state
  - operations
  - installed features
  - reference information

This page explains how those pieces fit together.

---

## Starship sheet philosophy

The starship sheet is built around a simple idea:

> **Sidebar = persistent ship state**  
> **Main tabs = focused ship content and management**

That means the module tries to avoid showing the same information in multiple places unless there is a strong reason.

### Practical examples
- Hull and Shield information belong in the sidebar
- duplicated stat blocks should not also clutter the Systems subtab
- operational controls should stand out from passive information
- the main content area should be used for real ship interaction, not duplicate identity chrome

---

## The sidebar

The sidebar is meant to act as the ship’s **persistent status panel**.

### Typical information found there
- ship identity
- core ship state
- durability
- fuel
- other persistent at-a-glance values

The sidebar is intended to remain useful no matter which main tab you are on.

---

## Hull Points and Shield Points

The module presents starship durability using **SW5E language**:

- **Hull Points**
- **Shield Points**

### Important distinction
The sheet is designed so users do **not** need to think in terms of inherited stock **Hit Points** wording for starships.

Instead:
- **Hull Points** represent the ship’s main integrity
- **Shield Points** represent the protective buffer that absorbs damage before hull

### In practice
If the starship sheet is behaving correctly, the user should see:
- one clear durability surface
- no confusing duplicate stock HP block
- a consistent SW5E durability presentation

---

## PLAY vs EDIT mode

The starship sheet uses both **PLAY** and **EDIT** modes.

### General rule
- **PLAY mode** = operation and use
- **EDIT mode** = setup, configuration, and management

Not every section behaves the same in both modes.

---

## What PLAY mode is for

PLAY mode is for active use at the table.

### In PLAY mode, you should expect:
- operational controls to remain available where appropriate
- setup/configuration content to become non-editable
- readonly/reference information to stay visible
- the sheet to emphasize what the crew can actually operate right now

A key example is:

### **Power Routing**
Power Routing is intentionally treated as an **operational control**, so it remains usable in PLAY mode.

---

## What EDIT mode is for

EDIT mode is for changing ship setup and management data.

### In EDIT mode, you should expect:
- ship configuration content to become editable
- management controls to be visible
- install/remove/configuration workflows to become available where appropriate
- reference sections to remain visible but less important than editable setup areas

---

## Main tab structure

The main starship sheet uses a custom tab structure to organize ship information more clearly.

### Common subtabs include:
- **Overview**
- **Crew**
- **Features**
- **Equipment**
- **Modifications**
- **Systems**

These tabs are intended to be the **primary navigation model** for the starship sheet.

---

## Overview

The **Overview** tab is intended to be the ship’s high-level summary.

### What belongs here
- starship core summary information
- starship abilities / core stat cards
- information that helps you understand the ship at a glance

### What has been intentionally removed from Overview
To reduce duplication, Overview should not repeat identity information already visible in the sidebar.

This means the module may suppress duplicate content such as:
- ship image
- ship name
- size bubble
- routing chip/bubble
- other repeated identity chrome

### Why
The Overview tab should not just be a second copy of the sidebar.
It should feel like a real summary page.

---

## Core abilities

The starship Overview includes a **Core Abilities** section.

### Presentation
Abilities are displayed using a card style similar to the character sheet:

- abbreviation at the top
- modifier in the middle
- base score at the bottom

### Typical abilities shown
- STR
- DEX
- CON
- INT
- WIS
- CHA

### In PLAY mode
The cards are primarily read-only and summary-oriented.

### In EDIT mode
If ability editing is supported for the current implementation, the base score area may become editable.

### Important note
If ability values appear to drift, mutate unexpectedly, or behave strangely when switching modes, check **Troubleshooting**. The starship ability editing path has been an area that may require careful version-specific handling.

---

## Crew

The **Crew** tab is used for ship crew information and related role/group content.

### What to expect
Depending on the current implementation, Crew may show:
- crew role groupings
- crew-linked items
- assigned or role-based information
- ship crew references or controls

### Important note
Not every crew-related row behaves like a Cargo row or a Features row. Some crew-related displays may intentionally use different layouts if they represent roster/slot information instead of item lists.

---

## Features

The **Features** tab is the custom starship-facing location for ship feature content.

### What to expect
- grouped starship actions or feature items
- rows styled to match the module’s item-row system
- item interactions that may differ between PLAY and EDIT

### Why this tab matters
The module intentionally prefers these custom subtab surfaces over the large inherited stock middle “Features” section.

If the sheet is behaving correctly:
- the native middle Features block should not be your primary way to access starship content
- the custom tabs should be the real ship content system

---

## Equipment

The **Equipment** tab is for ship-relevant equipment items.

### What to expect
- list-based item presentation
- item rows in the same visual family as other ship content rows
- interactions appropriate to the item type and current sheet mode

This tab is meant to behave like part of the same system as:
- Features
- Modifications
- other item-heavy subtabs

---

## Modifications

The **Modifications** tab is for ship modification items and related content.

### What to expect
- grouped modification rows
- item interaction similar to the rest of the SoTG row system
- content focused on ship customization rather than generic inventory

---

## Systems

The **Systems** tab is one of the most important areas of the starship sheet.

It has been specifically refined to avoid redundancy and to better communicate what the user can actually do there.

---

## Systems tab structure

The Systems tab is intended to have a clear hierarchy, generally split into something like:

1. **Operations**
2. **Power State & Kinematics**
3. **Classification & Installed Features**

This hierarchy exists to help the user quickly understand:

- what is a live operational control
- what is supporting/reference information
- what is installed/configuration content

---

## Operations

The top of the Systems tab is meant to highlight **operational controls**.

### Main example: Power Routing
Power Routing is intentionally treated as the starship’s primary operational control.

### Why it is emphasized
It is:
- meaningful during play
- intentionally usable in PLAY mode
- not just another configuration field

### What to expect
The Systems tab should visually make Power Routing feel like:
- the most important active control in that area
- a live ship system decision
- something different from passive ship stats

---

## Power Routing

Power Routing controls how the ship prioritizes power use.

### What to expect
- it appears prominently in the Systems tab
- it remains usable in PLAY mode
- it saves/persists like a real ship control
- it should not be confused with a purely setup-only field

### Important note
The exact control style may evolve over time (for example dropdown vs other selector styles), but its role as an operational control is intentional.

---

## Power State & Kinematics

This middle Systems section is meant to show supporting ship state and movement-related information.

### Typical content
- **Fuel**
- **Fuel Cap**
- **Regeneration Cost**
- **Turning Speed**
- **Space Speed**

### Why it is secondary
This area is important, but it is not the same as active operation.
It should feel more like:
- ship state
- support/reference
- movement/kinematics information

than like the main operational control area.

---

## Fuel

Fuel is part of the starship’s persistent operating state.

### Typical fields
- Current Fuel
- Fuel Cap
- Regeneration Cost

### Behavior
Fuel fields are generally more setup/management-oriented than Power Routing.
That means they may behave differently in PLAY vs EDIT.

### Practical expectation
- in PLAY mode, fuel is usually more reference-oriented
- in EDIT mode, fuel configuration/state editing is more likely to be available

---

## Turning Speed and Space Speed

These are supporting movement values shown on the sheet.

### Typical use
They are provided as ship movement references and are generally intended to be:
- visible
- easy to scan
- secondary to operational controls

### Important note
These values are part of the starship movement model and should not be confused with inherited stock vehicle travel abstractions that do not fit SW5E well.

---

## Classification & Installed Features

The lower Systems area is intended to separate installed/configuration-style ship content from active operations.

### Typical content
- Starship Size
- installed ship features
- classification/feature groupings

### Why this section is separate
This area should feel like:
- ship identity/configuration content
- installed systems/features
- structured reference

not like the active control surface.

---

## Item rows in starship tabs

Many starship subtabs use custom item rows.

### Current design goals
These rows should:
- feel visually consistent across subtabs
- align with the Cargo row family where practical
- support mode-aware controls
- avoid fake metadata columns where the data does not make sense

### Common interactions
Depending on the tab and mode, rows may support:
- use/post behavior
- open/edit item sheet
- context menu
- delete with confirmation
- find/focus actions

### Important note
Some rows are intentionally restricted in PLAY mode, especially in Systems/classification areas where the content is not meant to behave like an active operational control.

---

## Cargo vs other tabs

The Cargo tab and other starship subtabs may share visual language, but they are not always identical in behavior.

### Why
Cargo is a true inventory-like system.
Other tabs such as:
- Features
- Equipment
- Modifications
- Systems lists

may use similar rows without forcing irrelevant inventory columns like:
- price
- weight
- quantity
- charges

The goal is usually:
- same visual family
- similar control grammar
- not fake parity through meaningless columns

---

## Duplicated stock UI that has been suppressed

Part of the starship sheet refinement work involves suppressing inherited stock UI that does not fit SW5E well.

### Examples may include
- duplicated stock durability surfaces
- inherited stock travel fields
- large native middle Features sections
- repeated identity blocks that clash with custom subtabs

### Why this matters
The module is trying to establish one clear starship UX rather than forcing users to choose between:
- stock vehicle UI
- and custom SW5E UI
at the same time

---

## Travel-related UI

Be careful not to confuse the starship’s tactical movement information with inherited stock vehicle travel abstractions.

### Tactical movement values
These include:
- Space Speed
- Turning Speed

### Travel abstractions
Stock vehicle travel fields like:
- Travel Speed
- Travel Pace

do not always map cleanly to SW5E starship travel rules and may be hidden or treated differently depending on the current sheet design.

---

## PLAY vs EDIT summary for starships

### In PLAY mode
Expect:
- operational controls like Power Routing to remain usable
- passive/reference information to remain visible
- setup/configuration content to look intentionally non-operational
- some item interactions to be restricted depending on the tab/group

### In EDIT mode
Expect:
- configuration content to become editable
- management actions to appear
- item controls to expand
- setup fields to behave more like editable sheet inputs

---

## Troubleshooting starship sheets

If the starship sheet does not look or behave the way you expect, check:

- Are you in **PLAY** or **EDIT** mode?
- Is the issue in the **sidebar** or the **main tab area**?
- Is the issue in a **stock/inherited** area or a **custom SW5E** area?
- Is the issue about:
  - persistence
  - visibility
  - duplicated UI
  - mode gating
  - row interactions

### Common categories of issues
- duplicated stock UI still visible
- a control not saving
- a control visible in the wrong mode
- an item row behaving differently than expected
- sheet theming / visual layer issues
- starship ability values behaving unexpectedly

If needed, continue to:

# Troubleshooting

---

## Related pages

For more detail, continue to:

- #Character-Sheet-Features
- #Troubleshooting
- #Compatibility-&-Limitations
- #Developer-Overview
- #Sheet-Injection-&-UI-Ownership