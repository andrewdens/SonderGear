# Sonder Gear

Export your equipped gear from WoW Forever to the [Sonder planner](https://andrewdens.github.io/enchants/).

1. [Download SonderGear.zip](https://github.com/andrewdens/SonderGear/releases/latest/download/SonderGear.zip) and extract the SonderGear folder into Interface\AddOns in your WoW Forever installation.
2. Restart WoW and enable Sonder Gear. Outside combat, type `/sg` and copy the highlighted string.
3. Select your character in the planner, open **Import / export gear**, paste the string and click **Import gear**.

The string includes your character name, equipped item names and IDs, inventory types and permanent enchant IDs.

## Packaging

From the project root, run `tar -a -cf SonderGear.zip SonderGear` with bsdtar and attach the ZIP to a GitHub release.
