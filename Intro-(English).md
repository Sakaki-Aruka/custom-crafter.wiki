# CustomCrafter
CustomCrafter is a recipe plugin that supports crafting grids ranging from 1x1 to 6x6.  
It offers unprecedented functionality, moving beyond simple recipes that only reference standard Minecraft item types. You can utilize data held by input items, player-specific data, and even data from external databases to determine recipe validity.

# Acknowledgement
This product includes software developed by the IMT Atlantique. 

# Important notice
As of version 5.X.X, all versions of CustomCrafter are treated as experimental.  
Consequently, classes and functions may undergo significant changes in a single version update.

When using a plugin that implements CustomCrafter recipes, please ensure that the version you are using is compatible with the version of CustomCrafter installed on the server.


# Installation
CustomCrafter functions as both a plugin (by placing a single jar file in the server's `plugins` directory) and a library that provides an API.

Note that CustomCrafter does not provide any recipes on its own. You will need to create a separate plugin or install a recipe plugin created by a third party. This design is intended to ensure maximum flexibility for recipes.

The features provided by CustomCrafter as a standalone plugin are as follows:
- Ability to craft vanilla recipes through the dedicated CustomCrafter GUI.
- Ability to open the dedicated GUI when clicking a workbench under appropriate conditions (Enabled by default; toggleable via permission settings).
- Commands to change various CustomCrafterAPI configuration values (Requires administrator permissions by default).
- Command to open the dedicated CustomCrafter GUI (Disabled by default; available through permission settings).

## Plugin
The jar file used as a plugin can be obtained from GitHub Releases, Modrinth, etc.  
Additionally, from version 5.0.15 onwards, a plugin called MCKotlin is required to run on the server.
- [MCKotlin on Modrinth](https://modrinth.com/plugin/mckotlin/version/DChEjX7z)

To use it, please place both the CustomCrafter and MCKotlin jar files in the `plugins` directory before starting the server. If the MCKotlin plugin is missing, CustomCrafter will not load when the server starts.
 
## Library  
### License
CustomCrafter is provided under the MIT License.   

### Dependency
As a library, CustomCrafter can be integrated into your own plugin as a dependency via Maven Central.  
Link: [Maven Central (custom-crafter-api)](https://central.sonatype.com/artifact/io.github.sakaki-aruka/custom-crafter-api)  

Since CustomCrafter must manage the registration and unregistration of recipes in a single location, dependencies must be provided at runtime. Therefore, you must set the dependency scope appropriately.  
The appropriate scope is `provided` for Maven and `compileOnly` for Gradle.

### API
CustomCrafter provides various APIs for extended recipes.  
By configuring it correctly, you can handle post-recipe determination processing or utilize only the search functionality.

# Recipe in CustomCrafter
In this Wiki, a "recipe" generally refers to the `CRecipe` interface or a class that implements it, and is distinguished from original Minecraft recipes.  
To provide a recipe to users, you must define its constituent parts and register them with CustomCrafter.  
The three primary parts that must be defined are:
- Materials (Matter)
- Results
- Item Arrangement (Coordinates)

(A "Result" refers to the item that can be obtained when the input items match the recipe.)

In addition to the above elements, other components such as functions executed during item creation are available, but the three elements listed above must always be defined.

# Implementation of elements
For "Recipes" and their required "Materials," the interfaces `CRecipe` and `CMatter` exist, along with their standard implementations `CRecipeImpl` and `CMatterImpl`. (In CustomCrafter, classes with the `Impl` suffix are generally the standard implementations.) You can create recipes for basic items using these. However, by inheriting from the interfaces and creating classes with unique fields, you can implement more advanced processing.  
For "Results" and "Item Arrangement," the classes `ResultSupplier` and `CoordinateComponent` are provided for you to assemble.
  
Links to pages regarding the implementation of each element:
- [Material (Matter)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Material)
- [Item Arrangement / Recipe](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Recipe)
- [Result](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Result)

# Implementation of extra elements
As introduced in the section above, CustomCrafter provides various mechanisms that can be used for advanced processing during item creation and other stages.  
By using these, you can set finer conditions for recipe searches or customize the crafting GUI for each player.
  
Links to pages regarding the implementation of these elements:
- [Functions executed during recipe search (CMatterPredicate)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements#cmatterpredicate)
- [Functions during item creation (CRecipeContainer)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements#crecipecontainer)
- [Crafting GUI customization (CraftUIDesigner)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements#craftuidesigner)

# Events
In addition to the elements that make up a recipe, CustomCrafter provides various events.  
Since these classes implement Bukkit's `Event`, you can create listeners in the same way you would for standard Minecraft event listeners.  
CustomCrafterAPI provides the following events. The types of events may be expanded in future updates.
- [Recipe Registration](https://github.com/Sakaki-Aruka/custom-crafter/wiki/CustomCrafter-API)
- [Recipe Unregistration](https://github.com/Sakaki-Aruka/custom-crafter/wiki/CustomCrafter-API)
- [Immediately before recipe creation (Cancellable)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Events#precreatecustomitemevent)
- [Recipe Creation](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Events#createcustomitemevent)