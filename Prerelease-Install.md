# Prerelease Install

This is the SW5E 2.x prerelease track. Installing published SW5E 1.4.4 on Foundry v13 stays on [[Getting Started]]. Upgrading a 1.4.4 world is [[GM Upgrade Guide]].

## Applies to

The package that passed the Foundry 14 test is unpublished **2.0.0-prerelease.1**, used with Foundry **14.370**, dnd5e **exactly 6.1.1**, and lib-wrapper **1.13.5.1**.

**2.0.3 Alpha** is the upcoming line. It is not that tested package, and it is not downloadable yet. There is no public manifest or download URL for it. Do not install it from GitHub Releases.

The Foundry **Install Module** manifest `https://github.com/sw5e-foundry/sw5e-module/releases/latest/download/module.json` still installs stable **1.4.4** for Foundry v13 and dnd5e 5.2.5.

## Before you begin

Decide which track you are on.

- A live Foundry v13 campaign stays on stable **1.4.4**. Use [[Getting Started]].
- A test of the Foundry 14 line uses a copy of the world, Foundry **14.370**, and dnd5e **exactly 6.1.1**. Follow [[GM Upgrade Guide]] before you open that copy as GM.

Do not point a Foundry v13 world at this prerelease, and do not point a Foundry 14.370 world at stable 1.4.4 and expect the tested upgrade.

## Steps

1. Install Foundry **14.370**. This page does not claim Foundry 14.371.
2. Install dnd5e **6.1.1** exactly, and lib-wrapper **1.13.5.1**.
3. Install the tested prerelease only from the **2.0.0-prerelease.1** package a maintainer gave you. Do not paste the `releases/latest` manifest and expect 2.x. **2.0.3 Alpha** is not on Releases.
4. In Foundry’s module list, confirm the SW5E module version reads **2.0.0-prerelease.1** for that tested package, and that the module folder is the unpacked package, not a development checkout still set to `#{VERSION}#`.
5. Enable lib-wrapper and SW5E. Upgrade steps for an existing 1.4.4 world are on [[GM Upgrade Guide]], including the backup and the copy.

## Verify success

The module manager shows **2.0.0-prerelease.1**. dnd5e shows **6.1.1**. Foundry shows **14.370**.

A new empty world does not run world migration. With no actors, scenes, or items, and no migration stamp, a release build records the installed module version and stops. A world that already has documents is covered by [[GM Upgrade Guide]].

## If something goes wrong

If Foundry installed **1.4.4**, the manifest was the stable release. Remove that install from the Foundry 14 world and use the unpublished package instead. Do not continue an upgrade on the live campaign.

If the module version is `#{VERSION}#`, Foundry is loading a development checkout, not the tested package. The tested upgrade used the packaged version string **2.0.0-prerelease.1**.
