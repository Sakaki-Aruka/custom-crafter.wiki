# Search
When using CustomCrafter as a library, you can utilize the core recipe search functionality. 
Searching is performed via [Search#search](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.search/-search/search.html).

```kotlin
val player: Player = ~~~
val view: CraftView = ~~~
val searchResult: Search.SearchResult = Search.search(player.uniqueId, view)
```

By writing it as shown above, you can obtain a `SearchResult` class containing the search results.

Starting from version 5.0.17, it is also possible to perform searches asynchronously via [Search#asyncSearch](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.search/-search/async-search.html).
This function divides the search process for given recipes across multiple virtual threads.
It is ideal for recipes that include tasks like DB or Web API calls, which are difficult to complete within 1 tick (50ms) and would otherwise impact the game loop in traditional search processes.
This asynchronous search is used for all searches from the CustomCrafterAPI default crafting screen and the "all candidates" display feature.

```kotlin
val player: Player = ~~~
val view: CraftView = ~~~
val future: CompletableFuture<Search.SearchResult> = Search.asyncSearch(player.uniqueId, view)
val result: Search.SearchResult = future.get()
```

## CraftView
`CraftView` is an argument class required for recipe searching; it holds the input items and their arrangement.

---

## SearchResult
`SearchResult` is a class that represents the result of a search.

You can obtain the Minecraft vanilla search result (Nullable) using the `vanilla` method, and the custom recipe search results using the `customs` method.

```kotlin
val result: Search.SearchResult = ~~~

val vanilla: Recipe? = result.vanilla()
val customs: List<Pair<CRecipe, MappedRelation>> = result.customs()
```

The return value of the `customs` method, `List<Pair<CRecipe, MappedRelation>>`, is a list of recipes that match the input items along with the mapping relationship within those recipes.

Since Minecraft vanilla recipes only have one output for a single set of inputs, a single `Recipe` (referring to the Minecraft-side recipe) is returned.
However, because multiple custom recipes can potentially match a single set of inputs, custom results are returned as a list.

# VanillaSearch
CustomCrafter supports searching for standard vanilla recipes as well as custom ones.
By passing a `World` and `CraftView` to `VanillaSearch#search`, a Nullable recipe is returned.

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