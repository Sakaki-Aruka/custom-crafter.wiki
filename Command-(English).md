# CustomCrafterAPI Command
CustomCrafter provides commands to easily retrieve and configure information from within the game or the console.

# Get Commands
## Permission
Requires the `cc.command` permission.  
By default, this is only available to players with OP (Operator) status.  

## Description
Retrieves and displays the settings for CustomCrafterAPI.  
Use the format: `cc get <property name>`.  
The available property names are as follows:  
- api-version
- is-stable
- is-beta
- authors
- result-give-cancel
- base-block
- base-block-side
- use-multiple-result-candidates-feature
- registered-recipe-names

# Set Commands
## Permission
Requires the `cc.command` permission.  
By default, this is only available to players with OP status.  

## Description
Configures the CustomCrafterAPI settings.  
If an invalid value is specified, the setting will not be updated, and a warning will be displayed.  

Use the format: `cc set <property name> <value>`.  
The available property names and values are as follows:  
- result-give-cancel: `true` or `false`
- base-block: Any valid Minecraft block
- use-multiple-result-candidate-feature: `true` or `false`
- base-block-side: An odd number of 3 or greater

# CraftUI Command

## Permission
Requires the `cc.craftui.command.open` permission.  
By default, no users are granted this permission.  
It must be configured using a permission management plugin such as LuckPerms.  

## Description
Use the format: `cc open <UI type>`.  
The available UI types are as follows:  
- craft: The crafting interface