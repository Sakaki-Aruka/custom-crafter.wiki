# CustomCrafter
CustomCrafter is a recipe plugin that provides recipes ranging from 1x1 to 6x6.
It offers many unprecedented features, such as simple recipes that only refer to standard Minecraft item types, as well as the ability to use data held by the input item, data held by the player, and even data from external databases for recipe determination.

# Acknowledgement
## choco-solver
This product includes software developed by the IMT Atlantique.

# Installation
CustomCrafter is used both as a plugin, which is placed in the server's `plugins` directory, and as a library that provides an API.
The jar file for use as a plugin can be obtained from the GitHub releases.
It can be used immediately without needing any prerequisite plugins or configuration files.

CustomCrafter as a library can be incorporated into your own plugin as a dependency via Maven Central.  
[Maven Central, custom-crafter-api](https://central.sonatype.com/artifact/io.github.sakaki-aruka/custom-crafter-api)

# Recipe in CustomCrafter
A recipe in this Wiki primarily refers to the **CRecipe** interface or a class that implements it, distinguishing it from original Minecraft recipes.
To provide a recipe to users, you need to define its constituent parts and register them with CustomCrafter.
The main parts that must be defined are the following three:
- Materials
- Result/Product
- Item Placement

(The **Result** refers to the item that can be obtained when the input items match the recipe.)

In addition to the elements above, other elements such as functions executed upon item creation are available, but the three elements listed must always be defined.

# Implementation of elements
For "Recipe" and the necessary "Materials," there are interfaces named **CRecipe** and **CMatter**, respectively, and standard implementations called **CRecipeImpl** and **CMatterImpl** corresponding to them. You can use these to create recipes that handle basic items, but it is also possible to implement more advanced processing by extending the interfaces and creating classes with unique fields.
For "Result/Product" and "Item Placement," classes named **ResultSupplier** and **CoordinateComponent** are provided, respectively, and these are used for assembly.

Links to the implementation pages for each element are here:
- [Material](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Material)
- [Item Placement / Recipe](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Recipe)
- [Result](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Result)

# Implementation of extra elements
As introduced in the section above, CustomCrafter provides various mechanisms that can be used for more advanced processing, such as during item creation.
Key examples include **CRecipeContainer**, a function executed upon item creation, and **CRecipeFilter**, which allows you to independently create the logic for determining whether items match.

Links to the implementation pages for each element are here:
- [Function executed upon item creation (CRecipeContainer)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements#crecipecontainer)
- [Item determination filter (CRecipeFilter)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements#crecipefilter)

# Events
In addition to the elements that constitute a recipe, CustomCrafter also provides various events.
Since these are classes that implement Bukkit's **Event**, you can create listeners in the same way you would when implementing a Minecraft event listener.
v5.0.8 provides the following events. The types of events may be added in future updates.
- [Recipe Registration](https://github.com/Sakaki-Aruka/custom-crafter/wiki/CustomCrafter-API#registerrecipe)
- [Recipe Unregistration](https://github.com/Sakaki-Aruka/custom-crafter/wiki/CustomCrafter-API#registerrecipe)
- [Just before Recipe Creation (Cancellable)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Events#precreatecustomitemevent)
- [Recipe Creation](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Events#createcustomitemevent)