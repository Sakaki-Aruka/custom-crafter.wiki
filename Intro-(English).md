# CustomCrafter
CustomCrafter is a recipe plugin that provides crafting grids ranging from 1x1 to 6x6. 
Beyond simple recipes that only refer to standard Minecraft item types, it offers many unprecedented features, such as using item NBT data, player data, or even data from external databases for recipe validation.

# Acknowledgement
This product includes software developed by the IMT Atlantique. 

# Important Notice
As of version 5.X.X, all releases of CustomCrafter are treated as experimental versions. 
Therefore, classes and functions may undergo significant changes in a single version update.

When using a plugin that implements CustomCrafter recipes, please ensure that the version you are using is compatible with the version of CustomCrafter installed on the server.

# Installation
CustomCrafter functions as both a plugin—placed in the server's `plugins` directory as a single JAR file—and a library that provides an API.

Note that CustomCrafter does not provide any recipes by itself. You will need to create your own plugin or install a recipe plugin created by a third party. This design is intended to ensure maximum flexibility for recipe creation.

The features provided by CustomCrafter standalone are as follows:
- Ability to craft vanilla recipes via the CustomCrafter interface.
- Ability to open the custom interface when clicking a workbench under appropriate conditions (enabled by default; toggleable via permissions).
- Commands to change various CustomCrafterAPI settings (requires administrator permissions by default).
- Commands to open the CustomCrafter interface (disabled by default; available via permission settings).

## Plugin
The JAR file for use as a plugin can be obtained from GitHub Releases, Modrinth, and other sources. 
Additionally, from version 5.0.15 onwards, the **MCKotlin** plugin is required for server execution.
- [MCKotlin on Modrinth](https://modrinth.com/plugin/mckotlin/version/DChEjX7z)

When using the plugin, please place both the CustomCrafter and MCKotlin JAR files into the `plugins` directory before starting the server. CustomCrafter will not load if the MCKotlin plugin is missing.

## Library  
### License
CustomCrafter is provided under the MIT License.   

### Dependency
As a library, CustomCrafter can be integrated into your plugin as a dependency via Maven Central. 
Link: [Maven Central (custom-crafter-api)](https://central.sonatype.com/artifact/io.github.sakaki-aruka/custom-crafter-api)  

Since CustomCrafter manages recipe registration and unregistration in a centralized location, it is intended to be provided at runtime. Therefore, you must set the dependency scope appropriately: `provided` for Maven or `compileOnly` for Gradle.

### API
CustomCrafter provides various APIs for extended recipes. By configuring them correctly, you can handle post-crafting processes or utilize only the search logic.

# Recipe in CustomCrafter
In this Wiki, "recipe" generally refers to the `CRecipe` interface or classes implementing it, and is distinguished from original Minecraft recipes. 
To provide a recipe to users, you must define its components and register them with CustomCrafter. 
The three primary components that must be defined are:
- Ingredients (Matter)
- Results
- Item Layout  

(The "Result" refers to the item obtained when the input items match the recipe.)

In addition to these elements, other features like functions executed during item creation are available, but the three elements listed above must always be defined.

# Implementation of Elements
There are interfaces for "Recipes" and "Ingredients"—`CRecipe` and `CMatter`, respectively. Standard implementations for these exist as `CRecipeImpl` and `CMatterImpl`. (In CustomCrafter, classes with the `Impl` suffix are generally the standard implementations.) 
While you can create recipes for basic items using these, you can also implement more advanced logic by extending the interfaces and creating classes with custom fields. 
For "Results" and "Item Layout," the classes `ResultSupplier` and `CoordinateComponent` are provided for assembly.

Links to implementation pages for each element:
- [Ingredients (Matter)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Material-(English))
- [Item Layout / Recipe](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Recipe-(English))
- [Results](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Result-(English))

# Implementation of Extra Elements
As introduced in the section above, CustomCrafter provides various mechanisms for more advanced processing during item creation and other stages. 
These allow you to set finer conditions for recipe searching or customize the crafting screen for each player.

Links to implementation pages for extra elements:
- [Functions executed during recipe search (CMatterPredicate)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements-(English)#cmatterpredicate)
- [Functions executed during item creation (CRecipeContainer)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements-(English)#crecipecontainer)
- [Crafting screen customization (CraftUIDesigner)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements-(English)#craftuidesigner)

# Events
CustomCrafter provides various events beyond the components that make up a recipe. 
Since these are classes that implement Bukkit's `Event`, you can create listeners in the same way you would for standard Minecraft event listeners. 
CustomCrafterAPI currently provides the following events, and more types may be added in future updates:
- [Recipe Registration](https://github.com/Sakaki-Aruka/custom-crafter/wiki/CustomCrafter-API-(English))
- [Recipe Unregistration](https://github.com/Sakaki-Aruka/custom-crafter/wiki/CustomCrafter-API-(English))
- [Pre-Item Creation (Cancellable)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Events-(English)#precreatecustomitemevent)
- [Item Creation](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Events-(English)#createcustomitemevent)