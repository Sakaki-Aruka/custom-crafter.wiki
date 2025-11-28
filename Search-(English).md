# Search
When utilizing CustomCrafter as a library, you can use the core recipe search functionality.

```kotlin
val player: Player
val searchResult: Search.SearchResult = Search.search(
    player.uniqueID,
    view, //CraftView
) ?: run {
    println("No matched recipes are there.")
}
```
```kotlin
val player: Player
val searchResult: Search.SearchResult = Search.search(
    player,
    array, // Array<ItemStack>
) ?: run {
    println("No matched recipes are there.")
}
```

By writing the code as shown above, you can obtain the `SearchResult` class, which contains the search results.

## CraftView
`CraftView` is the argument class required for recipe searching, holding the input items and their placement.
It cannot be initialized by the user side using a constructor and can only be obtained through the following methods:

---

Pass the CustomCrafter crafting inventory to `CraftView#fromInventory`.  
[CraftView#fromInventory](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.objects/-craft-view/-companion/from-inventory.html)  
```kotlin
// Get a CraftView instance from CraftView#fromInventory
val gui: Inventory = CustomCrafterAPI.getCraftingGUI()
// Put items or something
val view = CraftView.fromInventory(gui) ?: return
```
Note that the return value from the method obtaining it from an Inventory is nullable.

## SearchResult
[`SearchResult`](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.search/-search/-search-result/index.html) is the class that represents the result of a search obtained via [`Search#search`](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.search/-search/search.html).
It cannot be constructed by the user side; you can only operate on the instance provided as the result of the search.

You can get the Minecraft vanilla search result (Nullable) using the `vanilla` method, and the custom recipe search results using the `customs` method.
```kotlin
val result: Search.SearchResult = ~~~

val vanilla: Recipe? = result.vanilla()
val customs: List<Pair<CRecipe, MappedRelation>> = result.customs()
```
The return value of the `customs` method, `List<Pair<CRecipe, MappedRelation>>`, is a list showing the matching recipe and the corresponding relationship (`MappedRelation`) within that recipe.

Because Minecraft vanilla recipes only yield one product for one input, a single `Recipe` (referring to the Minecraft-side recipe here) is returned.
However, since multiple custom recipes may match a single input, the result is returned as a list.

# VanillaSearch
CustomCrafter supports searching for normal (vanilla) recipes in addition to custom recipes.
Passing a `World` and an `Inventory` to [`VanillaSearch#search`](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.search/-vanilla-search/search.html) returns a nullable recipe.
The `Inventory` required at this time must be the CustomCrafter GUI.
```kotlin
val gui: Inventory = CustomCrafterAPI.getCraftingGUI()
val cobblestone = ItemStack(Material.COBBLESTONE)
for (x in (0..<3)) {
    for (y in (0..<3)) {
        if (x == 1 && y == 1) continue
        gui.setItem(x + y*9, cobblestone)
    }
}
// You can get a furnace recipe.
val vanillaRecipe: Recipe = VanillaSearch.search(Bukkit.getWorlds().first(), gui) ?: return
val furnace: ItemStack = vanillaRecipe.getResult()
```