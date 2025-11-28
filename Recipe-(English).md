# CRecipe
Recipes in CustomCrafter use classes that implement the [CRecipe interface](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe/index.html).

The default implementation class [CRecipeImpl](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.impl.recipe/-c-recipe-impl/index.html) is provided, but you can also use your own custom class that implements the following fields and methods if you need complex processing.

## Fields
```kotlin
    val name: String
    val items: Map<CoordinateComponent, CMatter>
    val type: CRecipeType
    val containers: List<CRecipeContainer>?
    val results: List<ResultSupplier>?
```
### name
Used for display in some features.
Duplication is not an issue, but using unique names is recommended for better identification.

### items
Represents the item placement using a combination of a CoordinateComponent, which indicates the coordinates within the 6x6 crafting area, and a Material (CMatter).

The crafting area uses coordinates where the top-left is (0, 0) and the bottom-right is (5, 5).
```
(0,0) (1,0) (2,0) (3,0) (4,0) (5,0)
(0,1) (1,1) (2,1) (3,1) (4,1) (5,1)
(0,2) (1,2) (2,2) (3,2) (4,2) (5,2)
(0,3) (1,3) (2,3) (3,3) (4,3) (5,3)
(0,4) (1,4) (2,4) (3,4) (4,4) (5,4)
(0,5) (1,5) (2,5) (3,5) (4,5) (5,5)
```

---

Note that the definition:
```
(0,0) (1,0) (1,0) (1,1)
```
is **not** considered a match only for the 'x' area in:
```
xxoooo
xxoooo
oooooo
oooooo
oooooo
oooooo
```
Instead, a match is recognized if the arrangement (shape) is identical.
Therefore, the 'x' area in:
```
oooooo
oooooo
oooooo
oooooo
ooooxx
ooooxx
```
is also considered to match the first four coordinates.

### type
Indicates the recipe type.
- `CRecipeType.NORMAL`: Shaped recipe. Requires the exact arrangement specified in `items`.
- `CRecipeType.AMORPHOUS`: Shapeless recipe. The CoordinateComponent values in `items` can be arbitrary in this case.

### results
A list of ResultSuppliers that provide the products of this recipe.
It is permitted to provide products using multiple ResultSuppliers.

This element is optional and can be set to null.
In that case, the recipe will not provide any products to the creator.

Details are available on the [Result page](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Result-(English)) of this Wiki.

### containers
Details are described on the [Implementation of extra elements](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements-(English)) page of this Wiki.

# Default implementation class of CRecipe
CustomCrafter provides CRecipeImpl, which implements the CRecipe interface.

Examples of assembling shaped and shapeless recipes are shown below.
## CRecipeType.NORMAL

```kotlin
val matter: CMatter = CMatterImpl.single(Material.STONE)
val normalRecipe: CRecipe = CRecipeImpl(
    name = "normalRecipe",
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
    type = CRecipeType.NORMAL
)
```

The following code assembles the same CRecipe as the one above.
([CoordinateComponent#square](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.objects.recipe/-coordinate-component/-companion/square.html))

```kotlin
val normalRecipe: CRecipe = CRecipeImpl(
    name = "normalRecipe",
    items = CoordinateComponent.square(3)
        .map { c -> c to CMatterImpl.single(Material.STONE) }
        .toMap(),
    results = listOf(ResultSupplier.timesSingle(ItemStack(Material.COMMAND_BLOCK))),
    type = CRecipeType.NORMAL
)
```

## CRecipeType.AMORPHOUS
([CustomCrafterAPI#getRandomNCoordinates](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/get-random-n-coordinates.html))
```kotlin
val amorphousRecipe: CRecipe = CRecipeImpl(
    name = "amorphousRecipe",
    items = CustomCrafterAPI.getRandomNCoordinates(8)
        .map { c -> c to CMatterImpl.single(Material.STONE) }
        .toMap(),
    results = listOf(ResultSupplier.timesSingle(ItemStack(Material.COMMAND_BLOCK))),
    type = CRecipeType.AMORPHOUS
)
```

# Register recipes
To make a defined CRecipe available to players through CustomCrafter, it must be registered via [CustomCrafterAPI#registerRecipe](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/register-recipe.html).

As the name suggests, this registers the recipe with CustomCrafter, and as mentioned on the [Events Wiki Page (GitHub Wiki)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Events-(English)), this is a cancellable event.
Therefore, it may not be completed if cancelled by another plugin using the CustomCrafterAPI.

# Unregister recipes
Similar to recipe registration, you can unregister a recipe using [CustomCrafterAPI#unregisterRecipe](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/unregister-recipe.html).

Since this function is also a cancellable event, if it is cancelled for any reason, the recipe will not be removed and will remain available.