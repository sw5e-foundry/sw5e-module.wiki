# Home

Welcome to the **SW5E Module** wiki.

This wiki is the central guide for using, configuring, and contributing to the module. It is organized with **users first** in mind, so Game Masters, players, and server admins can quickly find what they need. A separate **Developer Guide** section is included for contributors, maintainers, and advanced homebrew authors.

---

## What this module does

The SW5E Module expands and refines the SW5E experience in Foundry with a focus on:

- **Character sheet improvements**
- **Starship sheet improvements**
- **Cybernetic Augmentations**
- **Droid Customizations**
- **Maneuvers / Superiority support**
- **Powercasting and resource UI**
- **Weapon property support and related mechanics**
- **UI polish and SW5E-themed presentation**

The goal is to provide a cleaner, more complete, and more SW5E-appropriate experience than the stock baseline while staying practical for real table use.

---

## Who this wiki is for

### Players
Use this wiki if you want to understand:
- what appears on your character sheet
- what new controls or resources are available
- how features like Maneuvers, Force Points, or custom systems behave

### Game Masters
Use this wiki if you want to understand:
- how to configure and use the module at the table
- how to manage starships, augmentations, and droid systems
- what is currently automated versus what still requires manual adjudication

### Homebrew Creators
Use this wiki if you want to understand:
- how to make content compatible with the module
- which property keys and flags matter
- where to look for support status and examples

### Developers / Contributors
Use the Developer Guide section if you want to understand:
- how the module is structured
- where data lives
- how sheet behavior is patched
- how to test, debug, and contribute

---

## Quick Start

If you are new to the module, start here:

1. **Getting Started**  
   Install the module, enable it, and verify that it is working.

2. **Feature Overview**  
   Get a quick tour of the module’s major systems and enhancements.

3. **Character Sheet Features**  
   Learn what changes on actor sheets and what the added resources/controls do.

4. **Starship Sheet Guide**  
   Learn how the custom starship sheet is organized and what each area is for.

---

## Wiki sections

---

# User Guide

These pages are for **players, Game Masters, and content creators**.

- **Getting Started**  
  Installation, setup, and first-use checklist.

- **Feature Overview**  
  Summary of the module’s major systems and improvements.

- **Character Sheet Features**  
  Sheet resources, custom controls, and behavior changes on actors.

- **Starship Sheet Guide**  
  Overview of the starship sheet, sidebar, subtabs, systems layout, and play/edit behavior.

- **Cybernetic Augmentations**  
  How augmentations work, who can use them, and how to manage them.

- **Droid Customizations**  
  How droid customization works, where it appears, and how motor slots, parts, and protocols behave.

- **Maneuvers & Superiority**  
  How maneuvers, superiority dice, and related resources are presented and tracked.

- **Weapon Properties Support**  
  What weapon properties are currently supported, partially supported, or manual-only.

- **Homebrew / Content Authoring**  
  How to make content that works well with this module.

- **Troubleshooting**  
  Common issues, expected behavior, and what to check first.

- **FAQ**  
  Quick answers to common user questions.

- **Compatibility & Limitations**  
  What versions are supported, what is intentionally partial, and what is still future work.

---

# Developer Guide

These pages are for **contributors, maintainers, and advanced tinkerers**.

- **Developer Overview**  
  High-level architecture and design philosophy.

- **Local Development Setup**  
  How to run and test the module locally.

- **Architecture Map**  
  Where major systems live in the codebase.

- **Data Model & Flags**  
  Actor flags, item flags, legacy data, and source-of-truth notes.

- **Sheet Injection & UI Ownership**  
  What the module owns, what it suppresses, and what still belongs to upstream systems.

- **Weapon Properties Implementation Status**  
  Current support matrix and future roadmap for weapon properties.

- **Active Effect Keys / Property Paths**  
  Reference paths for effects, resources, and custom mechanics.

- **Testing & Verification**  
  Recommended regression checks and QA patterns.

- **Contributing Guide**  
  Expectations for code, docs, and issue reporting.

- **Release / Changelog Process**  
  How updates are tracked, documented, and prepared for release.

---

## Recommended first reads

If you are not sure where to begin:

### For users
Start with:
- **Getting Started**
- **Feature Overview**
- **Starship Sheet Guide**
- **Troubleshooting**

### For developers
Start with:
- **Developer Overview**
- **Local Development Setup**
- **Architecture Map**
- **Data Model & Flags**

---

## Current philosophy

This module tries to strike a balance between:

- **usable at the table**
- **visually coherent**
- **SW5E-appropriate**
- **maintainable over time**

That means some systems are fully automated, some are partially automated, and some are intentionally documented as **manual / GM-adjudicated** until a robust implementation exists.

Where possible, this wiki will clearly tell you which is which.

---

## Need help?

If something is not behaving the way you expect:

1. Check **Troubleshooting**
2. Check **Compatibility & Limitations**
3. Check the relevant feature page
4. If you are working on homebrew or effects, check:
   - **Homebrew / Content Authoring**
   - **Active Effect Keys / Property Paths**
   - **Weapon Properties Implementation Status**

---

## Contributing

If you want to help improve the module:

- start with the **Developer Overview**
- read **Local Development Setup**
- review **Testing & Verification**
- and use the documentation pages as the source of truth before making changes

---

## Work in progress

This wiki is intended to grow alongside the module.

Some pages may begin as concise references and expand over time as systems stabilize, features are added, and examples are documented.