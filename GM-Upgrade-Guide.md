# GM Upgrade Guide

This is the SW5E 2.x prerelease track. Stable SW5E 1.4.4 on Foundry v13 stays on [[Getting Started]].

## Applies to

Published SW5E **1.4.4** upgraded to **2.0.0-prerelease.1** on Foundry **14.370**, with dnd5e **exactly 6.1.1** and lib-wrapper **1.13.5.1**.

That is the combination that was tested. **2.0.3 Alpha** is the upcoming line. It is not this tested package, a built 2.0.3 ZIP has not passed this test, and it is not downloadable yet. This page does not cover Foundry **14.371**, Foundry 14.367 through 14.369, or a direct upgrade from SW5E **1.4.3**.

The prerelease is not published. Do not use `releases/latest`, and do not look for a 2.x manifest URL. That address still serves stable **1.4.4**, which is the Foundry v13 / dnd5e 5.2.5 release. How to recognize a copy you were given is on [[Prerelease Install]].

World migration runs for this prerelease. It does not repair Strike Fighter attack bonuses on ships already in the world. A T-65 imported fresh from the module pack gets the corrected +1 once.

## Before you begin

Back up every world. Upgrade a copy. Leave the live campaign closed until that copy succeeds.

Confirm the copy was made with published SW5E 1.4.4 and that its world migration stamp is **1.4.4** before the first GM login on the prerelease. The tested worlds were stamped `1.4.4`.

SW5E migration starts from the GM ready hook when `needsMigration()` is true. That check compares the world setting `moduleMigrationVersion` with the module flag `needsMigrationVersion`, which is the fixed string **2.0.0**. It does not compare the stamp with the installed package version.

- A GM, an existing stamp, and Foundry treating **2.0.0** as newer than that stamp is what requires migration. That is true for a stamp of `1.4.4`.
- A world with no stamp and no actors, scenes, or items does not migrate. A release build writes the installed module version onto that empty world and stops.
- A world with no stamp that already has actors, scenes, or items does migrate.
- A stamp for which **2.0.0** is not newer, including a stamp of `2.0.0`, does not migrate, even when the installed package version string is different.
- Players do not run this check.

## Steps

1. Back up the live world and keep that backup. Do not upgrade it in place.
2. Copy the published SW5E 1.4.4 world. Do the rest of these steps on the copy.
3. Use Foundry **14.370**, dnd5e **exactly 6.1.1**, and lib-wrapper **1.13.5.1**.
4. Install the unpublished **2.0.0-prerelease.1** package you were given. Confirm the module version in Foundry. [[Prerelease Install]] explains what that package is and what it is not.
5. Launch the copy and join as GM. Let dnd5e finish its own system migration. SW5E then runs from the ready hook when the check above says it is required. You do not click Repair and Force Migration after a successful automatic run.
6. Leave the live campaign closed until the copy passes the checks below.

Repair and Force Migration, under **Settings → SW5E Migration Tools**, is available again. It is a recovery action for a world that still needs migration. It is not a second required step after the automatic run succeeds.

The tested startup used the unmodified package and let the ready hook run. The tested manual button used a different untouched 1.4.4 restore, and only that test installation had the ready-hook call suppressed so the button could be clicked first. That suppression is not a GM step.

## Verify success

The GM notice reads: “SW5E Module Migration to version {version} completed successfully.” For the tested package, `{version}` is `2.0.0-prerelease.1`.

The world stamp becomes that installed module version. It is not left at `2.0.0`. Join as GM again. Migration should not run a second time.

On the tested 1.4.4 ships, success also meant the base X-Wing hull stayed in place, an unlinked custom hull pin stayed, a sibling token kept its own name, and an NPC item deleted on the token stayed deleted.

## If something goes wrong

Stop. Keep the backup, the Foundry log, and the browser console. Do not open the live world on this build.

Stop when you see either of these notices. Both return before the migration stamp is written:

- “SW5E Module Migration to version {version} completed with {count} document error(s). Affected documents were skipped and preserved where possible. See the browser console for details.”
- “SW5E Module Migration to version {version} could not complete. The migration version was not advanced. See the browser console for details.”

Do not click Repair and Force Migration on the live world to “finish” a failed copy. Fix or replace the copy first.
