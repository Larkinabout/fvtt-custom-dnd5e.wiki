## Reorder Items
All items in a list can be reordered by dragging and dropping an item by the horizontal grip lines to the left of the item. Languages can also be nested by dropping the item onto another item.

## Show/Hide Items
All items in a list can be shown or hidden by clicking the checkbox to the left of the item.

# Abilities

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Abilities**.

## Create a New Ability
1. Click 'Create New'. _For our example, we'll add a Luck ability._
2. Enter a Key. _We'll use 'luc' to match the three-letter keys of the core abilities._
> [!NOTE]
> An auto-generated key is provided, but it's best to replace it with a simple three-letter key. 
3. Enter a Full Key. _We'll use 'luck' instead of the auto-generated one._
4. Enter a Label. _We'll use 'Luck'._
5. Enter an Abbreviation. _We'll use 'luc' to match our Key._
6. If the ability can be improved with an Ability Score Improvement (ASI), tick the Include for ASI checkbox. _We'll tick this so our players can improve their Luck with an ASI._
7. Select a Type. Either 'Mental' or 'Physical'. _Luck feels like a Mental ability._
8. Paste a journal entry's UUID into Reference. Otherwise, it can be left empty. _We'll add the journal entry from our My Rules compendium. It's UUID looks like this: 'Compendium.world.my-rules.JournalEntry.r04xTaCjv1UK6GJn.JournalEntryPage.pVHCdBd6kRX3zyyE'._
9. Click 'Save and Close'.

# Actor Sizes

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Actor Sizes**.

## Create a New Actor Size
1. Click 'Create New'. _For our example, we'll add a new Colossal size._
2. Enter a Label. _We'll enter 'Colossal'._
3. Enter an Abbreviation. _We'll enter 'Cl'._
4. Enter a Token Size. Otherwise, leave empty to default to 1. _We'll enter 5._
> [!NOTE]
> Token Size determines the token's size relative to a scene's Grid Size. For example: 1 would be one times the grid size, 4 would be four times the grid size.
5. Enter a Dynamic Token Scale. Otherwise, leave empty to default to 1. _We'll leave this empty._
6. Enter a Capacity Multiplier. _Colossal creatures can carry a lot, so we'll enter 5._
7. Click 'Save and Close'.

# Armor

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Armor**.

## Create a New Armor
1. Click 'Create New'. _For our example, we'll create a Great Helm._
2. Enter a Key. _We'll enter 'greathelm'._
3. Create a base item for the armor. _We'll create a base item within the 'My Items' compendium we have created._
> [!NOTE]
> Base armor details, including its Equipment Type (e.g., Light Armor, Medium Armor, Heavy Armor), are contained within an item stored within a compendium. To create a new armor, you will need to create an Item compendium and create a base item within it.
3. Paste the item's UUID. _Our UUID is 'Compendium.world.my-items.Item.hU51WZiTbOeYUbAf'._
> [!TIP]
> You can copy an item's UUID by opening up the item and left-clicking the passport icon in the window's header.
4. Click 'Save and Close'.

# Armor Calculations

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Armor Calculations**.

## Create a New Armor Calculation
1. Click 'Create New'. _For our example, we'll create an Intelligence-based calculation._
2. Enter a Label. _We'll enter 'Intelligent Defense'._
3. Enter a Formula. _We'll enter '10 + @abilities.dex.mod + @abilities.int.mod'_
> [!TIP]
> For available properties, visit [Roll Formulas](https://github.com/foundryvtt/dnd5e/wiki/Roll-Formulas).
4. Click 'Save and Close'.

# Currency

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Currency**.

> [!NOTE]
> New currencies cannot be created currently.

## Modify a Currency
* Hide a currency by unticking the checkbox. _Goodbye Electrum!_
* Rename a currency by editing the Label. _My world uses bottlecaps._
* Change the Conversion rate. _I like decimals in my conversions._

# Damage Types

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Damage Types**.

## Create a New Damage Type
1. Click 'Create New'. _For our example, we'll create a damage type for Lasers_.
2. Enter a Key. _We'll use 'laser'._
3. Enter a Label. _'We'll use 'Laser'._
4. If desired, enter an Icon.
5. If desired, copy and paste a journal entry's UUID into the Reference.
> [!TIP]
> You can copy a journal entry's UUID by opening up the entry and left-clicking the passport icon in the window's header.
6. Click 'Save and Close'.

# Encumbrance

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Encumbrance**.

# Item Action Types

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Item Action Types**.

## Create a New Item Action Type
1. Click 'Create New'. _For our example, we'll create a close-range attack._
2. Enter a Key. _We'll use 'cwak'._
3. Enter a Label. _We'll use 'Close Weapon Attack'._
4. Click 'Save and Close'.

# Item Activation Cost Types

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Item Activation Cost Types**.

## Create a New Item Activation Cost Type
1. Click 'Create New'. _For our example, we'll create a cost that takes years. That's dedication!_
2. Enter a Key. _We'll use 'year'._
3. Enter a Label. _We'll use 'Years'._
4. Click 'Save and Close'.

# Item Properties

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Item Properties**.

## Create a New Item Property
1. Click 'Create New'. _For our example, we'll create Aetherium, a magical crystal._
2. Enter a Label. _We'll use 'Aetherium'._
> [!NOTE]
> You can ignore the Abbreviation, Icon and Tag properties as they currently have no function for new Item Properties.
3. Tick or untick Physical. _We'll tick this as Aetherium has a physical presence like Adamantine and Silvered._
4. If desired, paste a journal entry's UUID into Reference.
> [!TIP]
> You can copy a journal entry's UUID by opening up the entry and left-clicking the passport icon in the window's header.
5. Tick desired Item Types. _Aetherium is usable in the construction of many things, so we'll tick: Container, Equipment, Loot, Tool and Weapon._
4. Click 'Save and Close'.

# Item Rarity

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Item Rarity**.

## Create a New Rarity
1. Click 'Create New'. _For our example, we'll create an Epic rarity._
2. Enter a Key. _We'll use 'epic'._
3. Enter a Label. _We'll use 'Epic'._
4. Click 'Save and Close'.

# Languages

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Languages**.

## Create a New Language
1. Click 'Create New'. _For our example, we'll create a Snaketongue language._
2. Enter a Key. _We'll enter 'snaketongue'._
3. Enter a Label. _We'll enter 'Snaketongue'._
4. If required, drag and drop the new Language into a language group. _Snaketongue is an exotic language, so we'll drop it onto the 'Exotic Languages' group._
5. Click 'Save and Close'.

# Max Level

Located in **Configure Settings** > **Custom D&D 5e**.

1. Edit the Max Level.
2. Click 'Save Changes'.

# Senses

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Senses**.

## Create a New Sense
1. Click 'Create New'. _For our example, we'll create Devil Sight._
2. Enter a Key. _We'll enter 'devilsight'._
3. Enter a Label. _We'll enter 'Devil Sight'._
4. Click 'Save and Close'.

# Skills

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Skills**.

## Create a New Skill
1. Click 'Create New'. _For our example, we'll create the Engineering skill._
2. Enter a Key. _We'll enter 'eng'._
3. Enter a Full Key. _We'll enter 'engineering'.
4. Enter a Label. _We'll enter 'Engineering'.
5. Enter an Ability. _We'll enter 'int'._
6. If desired, enter the path to an icon. _We'll leave this empty._
7. If desired, paste a journal entry's UUID. _Our's is 'Compendium.world.my-rules.JournalEntry.uYSsqgtEa0krxnEs.JournalEntryPage.jQtlphFXMiHfRY9m'.
> [!TIP]
> You can copy a journal entry's UUID by opening up the entry and left-clicking the passport icon in the window's header.
8. Click 'Save and Close'.

# Spell Schools

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Spell Schools**.

## Create a New Spell School
1. Click 'Create New'. _For our example, we'll create a Cartomancy school._
2. Enter a Label. _'We'll enter 'Cartomancy'._
3. If desired, enter the path to an icon. _Our's is 'my-icons/cartomancy.svg')
> [!NOTE]
> The icon will appear on the character sheet against any spells with the Spell School.
4. If desired, paste a journal entry's UUID. _Our's is 'Compendium.world.my-rules.JournalEntry.r04xTaCjv1UK6GJn.JournalEntryPage.2H1TC6FJulrcA7jr'._
> [!TIP]
> You can copy a journal entry's UUID by opening up the entry and left-clicking the passport icon in the window's header.
5. Click 'Save and Close'.

# Tools

# Weapons 