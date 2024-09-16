## Reorder Items
All items in a list can be reordered by dragging and dropping an item by the horizontal grip lines to the left of the item. Languages can also be nested by dropping the item onto another item.

## Show/Hide Items
All items in a list can be shown or hidden by clicking the checkbox to the left of the item.

# Abilities

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Abilities**.

## Create a New Ability
1. Click 'Create New'.
2. Enter a Key.
> [!NOTE]
> An auto-generated key is provided, but it's best to replace it with a simple three-letter key. 
3. Enter a Full Key.
4. Enter a Label.
5. Enter an Abbreviation.
6. If the ability can be improved with an Ability Score Improvement (ASI), tick the Include for ASI checkbox.
7. Select a Type. Either 'Mental' or 'Physical'.
8. Paste a journal entry's UUID into Reference. Otherwise, it can be left empty.
> [!TIP]
> You can copy an item's UUID by opening up the item and left-clicking the passport icon in the window's header.
9. Click 'Save and Close'.

### Example
- Key: luc
- Full Key: luck
- Label: Luck
- Abbreviation: luc
- Include for ASI: True
- Type: Mental
- Reference: Compendium.world.my-rules.JournalEntry.r04xTaCjv1UK6GJn.JournalEntryPage.pVHCdBd6kRX3zyyE

# Actor Sizes

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Actor Sizes**.

## Create a New Actor Size
1. Click 'Create New'.
2. Enter a Label.
3. Enter an Abbreviation.
4. Enter Hit Die.
5. Enter a Token Size.
> [!NOTE]
> Token Size determines the token's size relative to a scene's Grid Size. For example: 1 would be one times the grid size, 4 would be four times the grid size.
6. Enter a Dynamic Token Scale. Otherwise, leave empty to default to 1.
7. Enter a Capacity Multiplier.
8. Click 'Save and Close'.

### Example
- Label: Colossal
- Abbreviation: Cl
- Hit Die: 20
- Token Size: 5
- Capacity Multiplier: 5

# Armor

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Armor**.

## Create a New Armor
1. Click 'Create New'.
2. Enter a Key.
3. Create a base item for the armor.
> [!NOTE]
> Base armor details, including its Equipment Type (e.g., Light Armor, Medium Armor, Heavy Armor), are contained within an item stored within a compendium. To create a new armor, you will need to create an Item compendium and create a base item within it.
3. Paste the item's UUID.
> [!TIP]
> You can copy an item's UUID by opening up the item and left-clicking the passport icon in the window's header.
4. Click 'Save and Close'.

### Example
- Key: greathelm
- UUID: Compendium.world.my-items.Item.hU51WZiTbOeYUbAf

# Armor Calculations

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Armor Calculations**.

## Create a New Armor Calculation
1. Click 'Create New'.
2. Enter a Label.
3. Enter a Formula.
> [!TIP]
> For available properties, visit [Roll Formulas](https://github.com/foundryvtt/dnd5e/wiki/Roll-Formulas).
4. Click 'Save and Close'.

### Example
- Label: Intelligent Defense
- Formula: 10 + @abilities.dex.mod + @abilities.int.mod

# Armor Proficiencies

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Armor Proficiencies**.

> [!NOTE]
> The Armor Proficiencies configuration includes both Armor Proficiencies (Light, Medium, Heavy, and Shields) and Armor Types (Light Armor, Medium Armor, Heavy Armor, Shield, and Natural Armor). An Armor Proficiency groups one or more Armor Types together. For an Armor Type to show on a character sheet, it must be linked to an Armor Proficiency and a base item must exist with the matching Armor Type (see Create a New Armor). Similarly, an Armor Proficiency will only appear if it includes at least one Armor Type.

## Create a New Armor Type
1. Click 'Create New'.
2. Enter a Key.
3. Enter a Label.
4. If required, drag and drop the new Armor Type onto an Armor Proficiency.
5. Click 'Save and Close'.

### Example
- Key: buckler
- Label: Buckler
- Armor Proficiency: Shields

# Conditions

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Conditions**.

> [!WARNING]
> While core conditions are included to let users hide or edit their properties, proceed with caution—modifying these conditions may disrupt core functionality. For instance, the _Exhaustion_ condition cannot be hidden because it's essential for the character sheet to function properly.
>
> If issues arise from editing core conditions, you can restore the default settings. To reset all conditions to the core list, click the Reset to Default button in the Configure Conditions window. To reset a single condition, click the Edit button for that condition, then select Reset to Default in the Edit Condition window.

## Create a New Condition
1. Click 'Create New'.
2. Enter a Key.
3. Enter a Label.
4. Pick an Icon.
5. If desired, paste a journal entry's UUID into Reference.
> [!TIP]
> You can copy a journal entry's UUID by opening up the entry and left-clicking the passport icon in the window's header.

> [!NOTE]
> Reference can be left empty, but doing so causes the button on the character sheet to lose some styling. If you don't have a real reference, you can also just put any text to avoid the styling issue.
6. If required, tick Include on HUD.
> [!NOTE]
> This determines whether the condition will show in the Token HUD's status effects menu.
7. If required, tick Include on Sheet.
> [!NOTE]
> This determines whether the condition will show under Conditions on the character sheet.
5. Click 'Save and Close'.

### Example
- Key: starved
- Label: Starved
- Icon: my-icons/gluttony.svg
- Reference: Compendium.world.my-rules.JournalEntry.1TpkbEoS1K4WqKWX.JournalEntryPage.ObX4m75A6XRG1sG0
- Include on HUD: True
- Include on Sheet: True

# Currency

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Currency**.

> [!NOTE]
> New currencies cannot be created currently.

## Modify a Currency
* Hide a currency by unticking the checkbox.
* Rename a currency by editing the Label.
* Change the Conversion rate.

# Damage Types

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Damage Types**.

## Create a New Damage Type
1. Click 'Create New'.
2. Enter a Key.
3. Enter a Label.
4. If desired, enter an Icon.
5. If desired, copy and paste a journal entry's UUID into the Reference.
> [!TIP]
> You can copy a journal entry's UUID by opening up the entry and left-clicking the passport icon in the window's header.
6. Click 'Save and Close'.

### Example
- Key: laser
- Label: Laser
- Icon: my-icons/laser.svg
- UUID: Compendium.world.my-rules.JournalEntry.r04xTaCjv1UK6GJn.JournalEntryPage.uYSsqgtEa0krxnEs

# Encumbrance

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Encumbrance**.

# Item Action Types

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Item Action Types**.

## Create a New Item Action Type
1. Click 'Create New'.
2. Enter a Key.
3. Enter a Label.
4. Click 'Save and Close'.

### Example
- Key: cwak
- Label: Close Weapon Attack

# Item Activation Cost Types

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Item Activation Cost Types**.

## Create a New Item Activation Cost Type
1. Click 'Create New'.
2. Enter a Key.
3. Enter a Label.
4. Click 'Save and Close'.

### Example
- Key: year
- Label: Years

# Item Properties

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Item Properties**.

## Create a New Item Property
1. Click 'Create New'.
2. Enter a Label.
> [!NOTE]
> You can ignore the Abbreviation, Icon and Tag properties as they currently have no function for new Item Properties.
3. Tick or untick Physical.
4. If desired, paste a journal entry's UUID into Reference.
> [!TIP]
> You can copy a journal entry's UUID by opening up the entry and left-clicking the passport icon in the window's header.
5. Tick desired Item Types.
4. Click 'Save and Close'.

### Example
- Label: Aetherium
- Physical: True
- Reference: Compendium.world.my-rules.JournalEntry.r04xTaCjv1UK6GJn.JournalEntryPage.WIdCHQ6OBiFgt3OA
- Item Types: Container, Equipment, Loot, Tool, Weapon

# Item Rarity

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Item Rarity**.

## Create a New Rarity
1. Click 'Create New'.
2. Enter a Key.
3. Enter a Label.
4. Click 'Save and Close'.

### Example
- Key: epic
- Label: Epic

# Languages

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Languages**.

## Create a New Language
1. Click 'Create New'. 
2. Enter a Key.
3. Enter a Label.
4. If required, drag and drop the new Language into a language group. 
5. Click 'Save and Close'.

### Example
- Key: snaketongue
- Label: Snaketongue
- Group: Exotic Languages

# Max Level

Located in **Configure Settings** > **Custom D&D 5e**.

1. Edit the Max Level.
2. Click 'Save Changes'.

# Senses

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Senses**.

## Create a New Sense
1. Click 'Create New'.
2. Enter a Key.
3. Enter a Label.
4. Click 'Save and Close'.

### Example
- Key: devilsight
- Label: Devil Sight

# Skills

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Skills**.

## Create a New Skill
1. Click 'Create New'.
2. Enter a Key.
3. Enter a Full Key.
4. Enter a Label.
5. Enter an Ability.
6. If desired, enter the path to an icon.
7. If desired, paste a journal entry's UUID into Reference.
> [!TIP]
> You can copy a journal entry's UUID by opening up the entry and left-clicking the passport icon in the window's header.
8. Click 'Save and Close'.

### Example
- Key: eng
- Full Key: engineering
- Label: Engineering
- Ability: int
- Icon: my-icons/engineering.svg
- Reference: Compendium.world.my-rules.JournalEntry.r04xTaCjv1UK6GJn.JournalEntryPage.jQtlphFXMiHfRY9m

# Spell Schools

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Spell Schools**.

## Create a New Spell School
1. Click 'Create New'.
2. Enter a Label.
3. If desired, enter the path to an icon. Otherwise, leave empty.
> [!NOTE]
> The icon will appear on the character sheet against any spells with the Spell School.
4. If desired, paste a journal entry's UUID into Reference.
> [!TIP]
> You can copy a journal entry's UUID by opening up the entry and left-clicking the passport icon in the window's header.
5. Click 'Save and Close'.

### Example
- Label: Cartomancy
- Icon: my-icons/cartomancy.svg
- Reference: Compendium.world.my-rules.JournalEntry.r04xTaCjv1UK6GJn.JournalEntryPage.2H1TC6FJulrcA7jr

# Tools

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Tools**.

## Create a New Tool
1. Click 'Create New'.
2. Enter a Key.
3. Create a base item for the tool.
> [!NOTE]
> Base tool details, including its Tool Type (e.g., Artisan's Tools, Gaming Set, Musical Instrument), are contained within an item stored within a compendium. To create a new tool, you will need to create an Item compendium and create a base item within it.
3. Paste the item's UUID.
> [!TIP]
> You can copy an item's UUID by opening up the item and left-clicking the passport icon in the window's header.
4. Click 'Save and Close'.

### Example
- Key: sonicscrewdriver
- UUID: Compendium.world.my-items.Item.eiZn1BwVg4nGqHWS

# Weapons

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Weapons**.

## Create a New Weapon
1. Click 'Create New'.
2. Enter a Key.
3. Create a base item for the weapon.
> [!NOTE]
> Base weapon details, including its Weapon Type (e.g., Simple Melee, Simple Ranged, Martial Melee, etc.), are contained within an item stored within a compendium. To create a new tool, you will need to create an Item compendium and create a base item within it.
3. Paste the item's UUID.
> [!TIP]
> You can copy an item's UUID by opening up the item and left-clicking the passport icon in the window's header.
4. Click 'Save and Close'.

### Example
- Key: stiletto
- UUID: Compendium.world.my-items.Item.Hyd53SduzXC6DQy0

# Weapon Proficiencies

Located in **Configure Settings** > **Custom D&D 5e** > **Configure Weapon Proficiencies**.

> [!NOTE]
> The Weapon Proficiencies configuration includes both Weapon Proficiencies (Simple, Martial) and Weapon Types (Simple Melee, Simple Ranged, Martial Melee, Martial Ranged, Natural Weapons). A Weapon Proficiency groups one or more Weapon Types together. For a Weapon Type to show on a character sheet, it must be linked to a Weapon Proficiency and a base item must exist with the matching Weapon Type (see Create a New Weapon). Similarly, a Weapon Proficiency will only appear if it includes at least one Weapon Type.

## Create a New Weapon Type
1. Click 'Create New'.
2. Enter a Key.
3. Enter a Label.
4. If required, drag and drop the new Armor Type onto an Weapon Proficiency.
5. Click 'Save and Close'.

### Example
- Key: stiletto
- Label: Stiletto
- Weapon Proficiency: Simple Melee