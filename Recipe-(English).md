# CRecipe
In CustomCrafter, recipes are represented by implementation classes of the [CRecipe](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe/index.html) interface.

While the default implementation [CRecipeImpl](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.impl.recipe/-c-recipe-impl/index.html) is provided, you can also create your own custom classes implementing the following fields and methods for more complex processing.

## Fields
```kotlin
    val name: String
    val items: Map<CoordinateComponent, CMatter>
    val type: CRecipeType
    val containers: List<CRecipeContainer>?
    val results: List<ResultSupplier>?
```

### name
Used for display in certain features. While duplicate names are technically allowed, it is highly recommended to use unique names for better identifiability.

### items
This represents the arrangement of items using a combination of `CoordinateComponent` (which indicates coordinates in the 6x6 crafting area) and `CMatter` (the ingredients).

The coordinates range from (0, 0) at the top-left to (5, 5) at the bottom-right of the crafting area.
```
(0,0) (1,0) (2,0) (3,0) (4,0) (5,0)
(0,1) (1,1) (2,1) (3,1) (4,1) (5,1)
(0,2) (1,2) (2,2) (3,2) (4,2) (5,2)
(0,3) (1,3) (2,3) (3,3) (4,3) (5,3)
(0,4) (1,4) (2,4) (3,4) (4,4) (5,4)
(0,5) (1,5) (2,5) (3,5) (4,5) (5,5)
```

---

Note that a pattern like:
```
(0,0) (1,0) (0,1) (1,1) 
```
does not only match the top-left `x` area of the grid:
```
xxoooo
xxoooo
oooooo
oooooo
oooooo
oooooo
```
Instead, a match is determined as long as the relative arrangement is identical. Therefore, the following `x` area:
```
oooooo
oooooo
oooooo
oooooo
ooooxx
ooooxx
```
is also considered a match for the same four relative coordinates.

### type
Indicates the type of the recipe.
* `CRecipe.Type.SHAPED`: A shaped recipe. Requires the specific arrangement defined in `items`.
* `CRecipe.Type.SHAPELESS`: A shapeless recipe. In this case, the `CoordinateComponent` values in `items` can be arbitrary.

### results
A list of [ResultSupplier](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.result/-result-supplier/index.html) that provides the outputs for this recipe. 
Providing outputs via multiple `ResultSupplier` instances is permitted.

Since this element is optional, it can be set to `null`. In that case, the recipe will not provide any output to the crafter.

Details are available on the [Result page](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Result-(English)) of this Wiki.

### predicates
A list of [CRecipePredicate](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe-predicate/index.html) used to evaluate and judge the entire recipe as a whole.
Like `results`, this element is optional and can be set to `null`.

Details are available on the [Extra elements page](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements-(English)) of this Wiki.

---

# Default Implementation Class: CRecipeImpl
CustomCrafter provides `CRecipeImpl` as the standard implementation of the `CRecipe` interface.

Below are examples of how to assemble shaped and shapeless recipes.

## CRecipe.Type.SHAPED

```kotlin
val matter: CMatter = CMatterImpl.of(Material.STONE)
val shapedRecipe: CRecipe = CRecipeImpl(
  name = "shapedRecipe",
  items = mapOf(
    CoordinateComponent(0, 0) to matter,
    CoordinateComponent(1, 0) to matter, 
    CoordinateComponent(2, 0) to matter, 
    CoordinateComponent(0, 1) to matter,
    CoordinateComponent(2, 1) to matter,
    CoordinateComponent(0, 2) to matter,
    CoordinateComponent(1, 2) to matter,
    CoordinateComponent(2, 2) to matter
  ),
  type = CRecipe.Type.SHAPED
)
```

The following code assembles the same `CRecipe` as above using [CoordinateComponent#square](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.objects.recipe/-coordinate-component/-companion/square.html):

```kotlin
val shapedRecipe: CRecipe = CRecipeImpl(
  name = "shapedRecipe",
  items = CoordinateComponent.square(3)
      .map { c -> c to CMatterImpl.of(Material.STONE) }
      .toMap(),
  results = listOf(ResultSupplier.timesSingle(ItemStack(Material.COMMAND_BLOCK))),
  type = CRecipe.Type.SHAPED
)
```

You can also specify the `CMatter` arrangement using a list of strings:
([CoordinateComponent.recipeMapFromStringList()](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.objects.recipe/-coordinate-component/-companion/recipe-map-from-string-list.html))
```kotlin
val stringList: List<String> = listOf(
    "s,s,s",
    "s,,s",
    "s,s,s"
)
val relate: Map<String, CMatter> = mapOf(
    "s" to CMatterImpl.of(Material.STONE)
)
val recipeMap = CoordinateComponent.recipeMapFromStringList(stringList, relate)
val shapedRecipe: CRecipe = CRecipeImpl(
    name = "shapedRecipe",
    items = recipeMap
)
```

## CRecipe.Type.SHAPELESS
Shapeless recipes can be created more easily using the following methods:

### [CRecipeImpl.shapeless()](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.impl.recipe/-c-recipe-impl/-companion/shapeless.html)
This function constructs a recipe by passing a list of `CMatter` without having to bind them to specific coordinates.
```kotlin
// A shapeless recipe requiring 8 Cobblestones
val shapelessRecipe: CRecipe = CRecipeImpl.shapeless(
    name = "shapelessRecipe",
    items = List(8) { CMatterImpl.of(Material.STONE) }
)
```

### [CoordinateComponent.getN()](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.objects.recipe/-coordinate-component/-companion/get-n.html)
This function returns a list of `CoordinateComponent` of a specified length.
```kotlin
// A shapeless recipe requiring 8 Stones to create a Command Block
val shapelessRecipe: CRecipe = CRecipeImpl(
    name = "shapelessRecipe",
    items = CoordinateComponent.getN(8)
        .map { c -> c to CMatterImpl.of(Material.STONE) }
        .toMap(),
    results = listOf(ResultSupplier.timesSingle(ItemStack.of(Material.COMMAND_BLOCK))),
    type = CRecipe.Type.SHAPELESS
)
```

---

# Registering Recipes
To provide defined `CRecipe` instances to players, you must register them via [CustomCrafterAPI#registerRecipe](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/register-recipe.html).

As mentioned on the [Events page (GitHub Wiki)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Events-(English)), this registration process triggers a cancellable event. Therefore, it may fail if another plugin using CustomCrafterAPI cancels the event.

# Unregistering Recipes
Similarly, you can remove registered recipes using [CustomCrafterAPI#unregisterRecipe](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/unregister-recipe.html).

This function also triggers a cancellable event. If cancelled for any reason, the recipe will not be deleted and will remain available for use.

You can also unregister all recipes at once by calling [CustomCrafterAPI#unregisterAllRecipes](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/unregister-all-recipes.html).