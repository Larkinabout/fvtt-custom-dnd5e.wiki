- [Macro Activity](Activities#macro-activity)
- [Move Activity](Activities#move-activity)
- [Swap Activity](Activitiesy#swap-activity)
- [Targeting Prompt](Activities#targeting-prompt)

Add custom activity types for features, items and spells, and a targeting prompt that ensures targets are selected before activities proceed.

![Custom D&D 5e Move Activity](https://github.com/Larkinabout/fvtt-custom-dnd5e/blob/main/.github/readme/custom-dnd5e-move-activity.gif)

# Macro Activity

The Macro activity executes a macro when the activity is used. Macros can be configured to run automatically or via a chat card button, and receive context including the actor, token, item, targets and usage configuration.

# Move Activity

The Move activity enables forced movement of targeted tokens on the map. Valid movement positions are highlighted based on direction (push, pull, or any) and distance constraints. Supports gridded and gridless scenes, respects wall collision, and handles multiple targets in sequence.

# Swap Activity

The Swap activity swaps the caster's token position with a target token. Supports range validation, target type restrictions (ally, enemy, willing), size limits, and an optional designated actor. Can be configured as a teleport (instant) or animated movement.

# Targeting Prompt

When enabled, the Targeting Prompt intercepts activity usage and prompts the user to select targets on the map before the activity proceeds. A cursor indicator shows the current and required target count. The prompt activates for standard activities with individual target data, as well as Move and Swap activities.

<p align="right">(<a href="#activities">back to top</a>)</p>