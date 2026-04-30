# Weapon Properties Support

This page explains how the **SW5e Module for FoundryVTT** handles **weapon properties**.

If you are a GM, player, or homebrew author, this is one of the most useful “how does this actually behave?” pages in the wiki. Weapon properties matter because they often carry a large part of a weapon’s rules meaning in Star Wars 5e. A weapon is not just its damage die or its name. Many of the important differences between weapons live in their properties.

The SW5e Module includes support for SW5e-oriented weapon properties, but it is important to understand that **not every property works in exactly the same way**. Some properties mainly affect **display and rules clarity**. Some properties support **usable sheet behavior**. Some properties depend on the weapon being set up correctly in the first place.

## What this page covers

This page will help you understand:

- what “weapon property support” means in the SW5e Module
- the difference between **display support** and **behavior support**
- how numeric properties fit into the workflow
- which notable property behaviors the module has supported publicly
- why item setup matters
- how to troubleshoot property behavior that does not look right

If you are looking for general Foundry item-sheet help, drag-and-drop basics, or DND5e activity setup that is not specific to the SW5e Module, use the **Foundry Discord**, **Baileywiki**, or **Encounter Library** instead.

## The big idea

The safest way to think about weapon properties is this:

**Weapon properties are part rules text, part item data, and sometimes part automation.**

That matters because users often expect every property to behave the same way. In practice, the module has supported weapon properties in several different ways over time, including:

- SW5e property terminology and labels
- correct property values on compendium weapons
- support for **numeric item properties**
- automation for some specific behaviors such as **Keen** and **Reload**
- limited **Rapid/Burst** behavior tied to item action setup
- fixes for attack templates and property-label localization in later updates

In other words, weapon properties are supported, but the support is **not just one thing**. It is a mix of data quality, UI support, and selected gameplay behavior. [1](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)[2](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

## What “weapon property support” means

When this wiki says the module supports weapon properties, that can mean a few different things.

It may mean the module helps the game **recognize and display** the property correctly. It may mean the module supports **editing a property value** on the sheet. It may mean the module includes **specific behavior** for a property during use. Or it may simply mean the module includes **compendium content and labels** that make SW5e weapon data more accurate and easier to use.

A good way to avoid confusion is to ask:

- is this property supposed to be **visible**?
- is it supposed to be **editable**?
- is it supposed to **change behavior**?
- or is it mostly there to **tell the player how the weapon works**?

Those are different kinds of support, and the answer will not always be the same for every property.

## Display support vs behavior support

This is the single most important distinction on this page.

**Display support** means the property appears correctly, uses the right label, and helps communicate the weapon’s rules meaning. The module has supported SW5e item property labels and later added localization handling so those labels are prepared correctly before use. The project also includes a dedicated **Weapon Properties** journal pack, which reinforces that some property support is meant to help users reference the rules clearly, not only automate them. [1](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)[2](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)[3](https://github.com/sw5e-foundry/sw5e-module/blob/master/module.json)

**Behavior support** means the property affects how the weapon behaves on the sheet or during use. Public changelog history shows concrete examples of this, including **Keen property automation**, **Reload Property automation**, and limited **Rapid/Burst** ammo-cost handling when the item action is set to **saving throw**. [1](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)

That means a property being present on a weapon does **not automatically mean** it will receive full mechanical automation in every context.

## Numeric properties

Some SW5e weapon properties are not just on-or-off tags. They also carry a **value**.

The module’s public changelog shows early support for **Numeric Item Properties** and later notes that the **UI for editing numeric item properties** was fixed so those values could once again be changed correctly. That is important because it tells us the module does not treat every property as a simple checkbox. Some properties are expected to carry usable numbers and be editable on the item. [1](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)

From a practical standpoint, this means:

- if a property includes a number, the value matters
- editing that value is part of the intended workflow
- if the number cannot be edited or looks wrong, that may be a sheet/UI problem rather than a problem with the property concept itself

## Notable property behaviors the module has supported

The public project history gives us a few examples that are worth naming directly.

**Keen** has been called out as automated in the public changelog. [1](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)

**Reload** has also been called out as automated, although public history later notes that the Reload system was temporarily removed in one update path. That means users should be careful about assuming the exact behavior is identical across all releases without checking the current README or release notes. [1](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)

**Rapid** and **Burst** have had limited automation support: when the item action is set to **saving throw**, the base ammo cost is set to the Rapid/Burst value. That is a very useful clue for users, because it tells you the property behavior depends partly on **how the item action is configured**, not just on the property existing on the weapon. [1](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)

These examples are helpful because they show the general rule of the page:

- some properties are mostly descriptive
- some properties have special support
- some behaviors only work when the item is configured in the expected way

## Item setup matters more than many users expect

A weapon property can only help you if the weapon itself is set up in a way the module can use.

That means if a property is not behaving the way you expected, the problem may not be the property by itself. The issue may be:

- the property is missing
- the property value is wrong
- the weapon action is set incorrectly
- the item came from older content and needs review
- the release you are using changed how that property is handled

The public changelog gives strong support for this way of thinking, because several fixes over time were about the **quality of the underlying item data**, not just the visible sheet. For example, compendium weapons were fixed so they would no longer have the **wrong properties due to their descriptions**, and later work fixed **weapon templates on attacks** and localized property labels more reliably. [1](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)[2](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

A practical lesson follows from that:

**When a property looks wrong, always check the item before assuming the module is broken.**

## Compendium weapons and reference material

The module includes several equipment and weapon-related packs, including packs for **Blasters**, **Lightweapons**, **Vibroweapons**, **Starship Weapons**, and a **Weapon Properties** journal pack. That tells users two important things:

- the module expects you to work with structured SW5e weapon content
- the module includes a rules-reference layer for weapon properties in addition to the weapons themselves

For many groups, that means the best starting point is not building a weapon from scratch. It is often easier to start with a known compendium weapon or property reference, then adjust from there if needed. [3](https://github.com/sw5e-foundry/sw5e-module/blob/master/module.json)

## What this means for homebrew authors

If you are creating custom SW5e weapons, do not think of properties as only flavor text.

Properties are part of the weapon’s usable data. A custom weapon that lists the right property name but uses the wrong setup underneath may look correct while still behaving incorrectly. Public project history supports this cautious approach because property support has included **label handling**, **numeric value editing**, **automation for selected properties**, and **fixes for bad compendium property data**. [1](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)[2](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

A good homebrew workflow is:

- start from an existing SW5e weapon when possible
- confirm the property list is correct
- check whether a property expects a numeric value
- check the action setup if the property affects use behavior
- test the weapon before putting it into a live game

That will save time and reduce false bug reports.

## Common misunderstandings

**“If a property appears on the weapon, it must be fully automated.”**  
Not necessarily. Some properties are mainly about correct display, labels, and rules clarity. Others have specific behavior support. [1](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)[2](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

**“A property problem always means the sheet is broken.”**  
Not always. It may be an item-data issue, a numeric-value issue, or an action-setup issue. The public history of fixes for wrong compendium properties and attack template behavior supports that. [1](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)[2](https://github.com/sw5e-foundry/sw5e-module/compare/1.2.7...1.2.9)

**“Rapid and Burst should always just work on their own.”**  
Public changelog wording suggests their limited automation depends on the item action being set to **saving throw**. If the action is configured differently, you should not assume the same behavior path applies. [1](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)

**“Reload always behaves the same way in every version.”**  
Be careful there. Public changelog history shows both **Reload Property automation** and a later note that the Reload system was temporarily removed, which means version differences matter. [1](https://github.com/sw5e-foundry/sw5e-module/blob/master/README.md)

## Light troubleshooting

If a weapon property is not behaving the way you expect, try these checks first:

- confirm that your **Foundry version**, **DND5e version**, and **SW5e Module version** are compatible by checking the README and Release Notes
- confirm that the weapon actually has the property you think it has
- check whether the property expects a **numeric value**
- check whether the weapon’s **action setup** matches the behavior you expect
- compare the item to a known compendium weapon if possible
- if the issue involves attack area/template behavior, remember that the project has had fixes in that area, so version differences may matter
- use [[Troubleshooting]] if the issue continues

## A simple testing habit that helps a lot

If you are unsure whether a problem is with the property or with the item, do this:

1. find a similar weapon from a module compendium
2. compare the properties side by side
3. compare the action setup side by side
4. test the compendium weapon first
5. then test your edited or homebrew version

That process often tells you very quickly whether the issue is:

- a property-support limitation
- a setup mistake
- or a real bug worth reporting

## Where to go next

Use the next page based on what you need:

- [[Sheets & Features]] if you want the broader actor and item-sheet context
- [[Homebrew / Content Authoring]] if you are creating custom weapons or gear
- [[Troubleshooting]] if property behavior still does not look right
- [[FAQ]] if you want quick answers to common questions
- [[Starship Sheet Guide]] if the item in question is part of a ship workflow rather than ordinary character equipment

## Practical summary

If you want the shortest useful summary of this page, it is this:

The SW5e Module supports weapon properties in **more than one way**.

Some support is about:

- correct labels
- correct compendium data
- reference material
- editable numeric values

Other support is about behavior, including examples like:

- **Keen**
- **Reload**
- limited **Rapid/Burst** handling when the weapon is set up correctly

If a property is not working the way you expected, check the **item setup** first, then check **version compatibility**, and only then assume you have found a module bug.