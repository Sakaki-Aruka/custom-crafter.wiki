# Search
When using CustomCrafter as a library, you can access its core functionality: the recipe search feature.

```kotlin
val player: Player
val searchResult: Search.SearchResult = Search.search(
  player.uniqueID,
  view, // CraftView
) ?: run {
  println("No matched recipes are there.")
}
```

By writing the code as shown above, you can obtain a `SearchResult` class containing the results of the search.

## CraftView
`CraftView` is a class required as an argument for recipe searches; it holds the input items and their specific arrangement.

---

## SearchResult
`SearchResult` is a class that represents the results obtained from `Search#search`.
The constructor cannot be used by the developer; you only interact with the instances provided as a result of a search.

You can use the `vanilla` method to get Minecraft vanilla search results (Nullable) and the `customs` method to retrieve custom recipe results.

```kotlin
val result: Search.SearchResult = ~~~

val vanilla: Recipe? = result.vanilla()
val customs: List<Pair<CRecipe, MappedRelation>> = result.customs()
```

The return value of the `customs` method, `List<Pair<CRecipe, MappedRelation>>`, is a list containing the recipes that match the input items and the mapping relationship within those recipes.

While Minecraft vanilla recipes return a single `Recipe` (referring to the Minecraft-side recipe) because one input set results in only one product, custom recipes return a list because it is possible for multiple recipes to match a single set of inputs.

# VanillaSearch
CustomCrafter supports searching for standard recipes in addition to custom ones.
By passing a `World` and a `CraftView` to `VanillaSearch#search`, a Nullable recipe is returned.

```kotlin
// #: cobblestone
// 
// ###
// # #
// ###
val view = CraftView(
  materials = CoordinateComponent.square(3).associateWith { ItemStack.of(Material.COBBLESTONE) },
  result = ItemStack.empty()
)
// You can get a furnace recipe.
val vanillaRecipe: Recipe = VanillaSearch.search(Bukkit.getWorlds().first(), view) ?: return
val furnace: ItemStack = vanillaRecipe.result
```