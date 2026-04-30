# Starship Sheet Guide

This page’s starship workflow.This page explains how to use the **starship sheet** in the **SW5e Module for FoundryVTT**.

## The most important idea first

The starship sheet has **two different layers of navigation** that are easy to confuse at first:

- the **primary sheet tabs**
- the **SotG subtabs**

The **Ships of the Galaxy** area is the custom primary tab that represents the SW5e starship systems area. On that tab, there is a **second row of tabs across the top**. Those are the **SotG subtabs**.

The SotG subtabs are:

- **Overview**
- **Crew**
- **Actions**
- **Weapons**
- **Equipment**
- **Modifications**
- **Systems**

This matters because not everything on the starship sheet lives in the same place.

Some information lives inside the **SotG subtabs**, while other information lives in:

- the normal **DND5e primary tabs**, such as [[Cargo]], Effects, and Description
- the always-visible **sidebar**, which shows important ship information outside the SotG subtab area

A good way to think about the sheet is this:

- **SotG subtabs** are for the SW5e-specific ship workflow
- **core DND5e tabs** still exist for other supporting content
- the **sidebar** keeps important ship information visible at all times

## How to read the sheet

If you are brand new to the starship sheet, do not try to learn every part at once.

The easiest way to understand it is in this order:

1. look at the **sidebar** to understand the ship’s always-visible summary information
2. use the **Overview** subtab to understand the ship’s core stats and skills
3. use the **Crew** subtab to see who is assigned to the ship
4. use **Actions**, **Weapons**, and **Systems** when the ship becomes active in play
5. use **Equipment** and **Modifications** when managing the ship between encounters or during setup

That order usually makes the sheet feel much more understandable.

## What lives in the sidebar

The sidebar is always visible and is one of the most important parts of the sheet.

It holds key ship information that you may want to reference without changing subtabs. This includes things like:

- **travel speed**
- **stations**
- and other ship summary information

It is also important to understand that some ship details are referenced in subtab text as living in the sidebar rather than only in the Systems subtab. For example, things like **hull**, **shields**, **tier**, and **size** are treated as important ship identity and status information and are not meant to be thought of as existing only in one content panel.

If you are trying to get your bearings on a ship quickly, the sidebar is usually the best place to start.

## Overview

The **Overview** subtab is the ship’s core information area.

This is the place to begin when you want to understand the ship at a glance.

### Starship abilities

The Overview subtab includes the starship’s **six ability scores**.

In normal play, those abilities can be **rolled**.

When the sheet is in **Edit mode**, you can edit the ability scores directly.

That means the same area serves two purposes:

- during play, it helps you use the ship
- during setup, it helps you define the ship

If something seems uneditable, the first thing to check is whether you are in the correct sheet mode.

### Starship skills

The Overview subtab also includes the ship’s **skills list**.

These skills can be rolled during play. When the sheet is in **Edit mode**, the **gear icons** let you open the skill configuration for that entry.

When you are **not** in Edit mode, you will see the passive values instead.

That creates a very practical pattern:

- **play mode** is for using the sheet
- **Edit mode** is for configuring the ship

If you are trying to change a skill and only see a static value, that usually means you are looking at the ship outside of Edit mode.

## Crew

The **Crew** subtab is where the ship becomes a crewed vessel instead of just a set of numbers.

This area handles both **crew management** and **crew-role-related content**.

### Crew management

The Crew subtab includes:

- a count of assigned crew
- **Add Crew Member**
- a roster with portrait and name
- badges that identify each person’s current state or role

Those badges may include:

- **Pilot**
- **Active**
- **Crew**
- **Passenger**

The roster also includes actions that let you:

- set a pilot
- clear a pilot
- activate or deactivate a crew member
- remove a crew member

This is one of the most important areas on the sheet, because ship behavior is not only about the ship itself. It is also about **who is currently assigned to it** and how they are being treated by the ship workflow.

### Crew roles

The Crew subtab also includes **crew roles**, organized as grouped **deployment** or **venture feats**.

These are presented using the same kind of item-row style used elsewhere in the SotG area. Depending on context, those rows may include actions such as:

- roll
- edit
- delete
- **Manage in ...** when integrated with another management flow

If you want to understand what a crew member contributes to ship play, this is one of the most useful areas to inspect.

## Actions

The **Actions** subtab is backed by the `features` section internally, but for users it appears as **Actions**.

This is where you will find **Starship Actions**.

The section is presented with:

- **Operations** as the kicker
- **Starship Actions** as the title

This area is used for combat- or operation-related maneuver items, grouped into cards.

If the ship has no actions in this area, the sheet shows an **empty state** instead of pretending content is there when it is not.

A practical way to think about this subtab is:

- if you are trying to do something active with the ship in play
- and it is not a weapon attack
- this is one of the first places you should check

## Weapons

The **Weapons** subtab is where the ship’s **mounted starship weapons** are shown.

These are presented as a grouped list, and the section copy frames them as the ship’s **weapon systems** and **hardpoints**.

This is the subtab you are most likely to use during combat when the ship is attacking directly through installed weapons.

If something that should be a mounted ship weapon is missing, this is a good place to verify whether it has actually been added and grouped the way you expected.

## Equipment

The **Equipment** subtab is used for the ship’s equipment inventory in the SW5e sense.

This includes grouped starship equipment such as:

- armor
- kits
- other ship equipment

This subtab is useful when you are managing the ship’s loadout or checking what supporting equipment is installed on the vessel outside of direct weapon systems.

## Modifications

The **Modifications** subtab is where installed ship modifications are shown.

These are grouped and presented separately from standard equipment so that you can distinguish between:

- what the ship has as equipment
- and what has been installed as a ship modification

If your table uses custom builds, upgrades, or ship-tuning workflows, this is an area you will probably return to often.

## Systems

The **Systems** subtab is where the ship’s operational systems information comes together.

This is one of the most important subtabs for GMs, because it mixes active settings, editable values, derived display values, and grouped installed features.

### Power routing

The Systems subtab includes **Power Routing**.

This is shown as a dropdown bound to the ship’s routing value.

Power routing is notable because it may remain usable in play when broader editing rules still allow you to edit the actor. In other words, it does not always behave exactly like a normal “only in Edit mode” field.

If a user is unsure why routing still seems editable while other fields do not, that is usually because routing follows its own control rules within the starship systems workflow.

### Fuel

The Systems subtab also includes **Fuel** values:

- current
- capacity
- cost

These are tied to **sheet Edit mode** for changing values.

That means if you want to update those numbers directly, you should expect to do it while the sheet is in Edit mode.

This is a good example of the general rule on the starship sheet:

- some fields are operational and remain more directly usable
- other fields are clearly part of setup and maintenance

### Derived stats

The Systems subtab also shows **read-only derived stats**:

- turning speed
- space speed

These are display-only values.

That means you should treat them as results the sheet is showing you, not fields you are expected to type into directly.

If a user is looking for where to “edit” turning speed or space speed, the answer is usually that they should instead look for the underlying values or ship setup that produce those results.

### Classification and installed features

The Systems subtab also includes **Classification & installed features**.

This area shows grouped items such as:

- size-related content
- passive starship features
- other installed ship features that help define what the ship is

This section is useful when you want to understand the ship’s identity and passive support features without digging through every other part of the sheet.

It is also helpful for remembering that not all important ship information is found in the same kind of place. Some values live in the sidebar, some live in the Systems subtab, and some are represented as grouped items.

## What is not part of the SotG subtabs

This is worth stating clearly, because it can confuse new users.

The following are **not** SotG subtabs:

- **Cargo** from the inventory side of the sheet
- **Effects**
- **Description**
- the always-visible **sidebar**

Those areas still matter, but they are not the second-row SotG navigation.

Also, on integrated starship vehicle sheets, the stock **Features** tab is hidden so that starship feats and ship-facing features live under the **SotG workflow** and sidebar structure instead of being split awkwardly across stock DND5e areas.

## Edit mode vs play mode

One of the easiest ways to reduce confusion on the starship sheet is to remember the difference between **using** the ship and **editing** the ship.

In general:

- **play mode** is for rolling, reading, and operating the ship
- **Edit mode** is for changing values, configuring skills, and maintaining ship data

Some parts of the sheet make this distinction very clearly:

- starship ability scores can be edited in Edit mode
- skill gear icons appear for configuration in Edit mode
- fuel values are meant to be changed in Edit mode
- passive values are shown when you are not editing

If something does not seem configurable, or if something you expected to roll looks static, checking the sheet mode is one of the best first troubleshooting steps.

## A simple way to learn the sheet

If the starship sheet feels overwhelming at first, use this learning path:

1. identify the **sidebar**
2. open **Overview**
3. review the ship’s abilities and skills
4. open **Crew**
5. verify pilot, crew, and passenger assignments
6. check **Actions** for operational ship maneuvers
7. check **Weapons** for mounted ship weapons
8. review **Systems** for routing, fuel, and derived stats
9. use **Equipment** and **Modifications** for longer-term ship management

You do not need to memorize the whole sheet in one sitting. Most users become comfortable once they understand which part of the ship workflow belongs to which subtab.

## Common starship confusion

**“I thought Cargo was one of the SotG subtabs.”**  
It is not. Cargo is part of the normal sheet structure, not the SotG second-row subtab navigation.

**“I cannot edit this value.”**  
Check whether the sheet is in Edit mode first.

**“I do not know where ship skills are configured.”**  
Go to **Overview** and use the **gear icons** in Edit mode.

**“I added crew, but the ship still does not feel set up correctly.”**  
Check the roster carefully for role state, such as Pilot, Active, Crew, or Passenger.

**“I expected starship features under the stock Features tab.”**  
On integrated starship vehicle sheets, the stock Features tab is hidden so the starship workflow can live under the SotG structure instead.

**“I do not know whether I should look in Systems or the sidebar.”**  
Use the sidebar for always-visible ship summary information. Use Systems for routing, fuel, derived ship movement values, and grouped installed ship features.

## Light troubleshooting

If a starship is not behaving the way you expected, try these checks first:

- confirm that your Foundry version, DND5e version, and SW5e Module version are compatible
- confirm that you are looking at the **SotG** starship workflow and not just a generic actor view
- check whether you are in **Edit mode** or normal play mode
- verify the crew roster, especially pilot and active status
- check whether you are looking in the correct place: sidebar, SotG subtab, or core DND5e tab
- review [[Troubleshooting]] if the issue continues

If you report a starship issue, it is especially helpful to include:

- your version information
- whether the ship is newly created or older content
- which subtab you were on
- whether the sheet was in Edit mode
- what you expected to happen
- what actually happened

## Where to go next

Use the next page based on what you need:

- [[Sheets & Features]] for the broader actor and sheet context
- [[Weapon Properties Support]] if you are working on property-driven item behavior
- [[Homebrew / Content Authoring]] if you want to build custom ship or SW5e content
- [[Troubleshooting]] if the starship sheet is not behaving correctly
- [[FAQ]] if you want quick answers to common questions

## Practical summary

If you want the shortest useful summary of this page, it is this:

The starship sheet is built around the **Ships of the Galaxy primary tab** and its **SotG subtabs**:

- Overview
- Crew
- Actions
- Weapons
- Equipment
- Modifications
- Systems

Alongside those, the sheet also uses:

- core DND5e tabs such as Cargo, Effects, and Description
- an always-visible sidebar for important ship summary information

Once you understand the difference between those areas, the starship sheet becomes much easier to read and use.

If your campaign includes space travel, ship crews, or starship encounters, this is one of the most important guides in the wiki. The starship sheet is not just a renamed actor sheet. It is a specialized workflow built to support **Ships of the Galaxy (SotG)** play inside the **DND5e system**.

This guide is written mainly for **GMs**, but players who interact with ship roles, ship weapons, ship actions, or deployment may also find it useful.

## What this page covers

This page will help you understand:

- what the **SotG** area of the starship sheet is
- where the **SotG subtabs** are and what each one does
- what information lives in the **sidebar**
- how crew assignment and deployment work
- where to find actions, weapons, systems, and modifications
- what to check if a ship does not behave the way you expected

