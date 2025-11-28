# CustomCrafterAPI Command
CustomCrafter provides commands that allow you to easily retrieve and set information from within the game or the console.

---

# Get Commands
Retrieves and displays the CustomCrafterAPI settings.
Use the format: `cc get <property-name>`.
The property names are as follows:
- api-version
- is-stable
- is-beta
- authors
- result-give-cancel
- base-block
- base-block-side
- use-multiple-result-candidates-feature
- registered-recipe-names

---

# Set Commands
Configures the CustomCrafterAPI settings.
If the specified value is incorrect, the setting will not be applied and a warning will be displayed.

Use the format: `cc set <property-name> <value>`.
The property names and values are as follows:
- result-give-cancel: `true` or `false`
- base-block: Any Minecraft block
- use-multiple-result-candidate-feature: `true` or `false`
- base-block-side: An odd number greater than or equal to 3
