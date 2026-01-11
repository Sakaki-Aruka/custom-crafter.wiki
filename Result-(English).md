# ResultSupplier
The supply of crafted items in CustomCrafter is handled by [ResultSupplier](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.result/-result-supplier/index.html).
ResultSupplier is a functional interface and does not have a default implementation class provided by CustomCrafterAPI in the same way `CRecipe` has `CRecipeImpl`.
It defines a single function called `supply`, which accepts a `ResultSupplier.Context` and returns a `List<ItemStack>`.

If you need to include additional fields or logic, you can create and use a class that implements ResultSupplier.

---

Example Code 1
```kotlin
val result = ResultSupplier { context ->
    if (context.crafterID == UUID.fromString("069a79f4-44e9-4726-a5be-fca90e38aaf5")) {
        // only for Notch
        listOf(ItemStack(Material.ENCHANTED_GOLDEN_APPLE))
    } else emptyList()
}
```

---

Example Code 2

If you want to provide the specified ItemStack only once per craft, ignoring the `shiftClicked` and `calledTimes` values in the `Context`, you can use [ResultSupplier#single](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.result/-result-supplier/-companion/single.html).
```kotlin
val result = ResultSupplier.single(
    ItemStack(Material.ENCHANTED_GOLDEN_APPLE)
)
```

Example Code 2-1
```kotlin
val result = ResultSupplier.single(
    ItemStack(Material.ENCHANTED_GOLDEN_APPLE)
)

val recipe: CRecipe = CRecipeImpl(
    name = "better golden apple recipe",
    items = mapOf(
        CoordinateComponent(0, 0) to CMatterImpl.single(Material.APPLE),
        CoordinateComponent(1, 0) to CMatterImpl.single(Material.GOLD_INGOT)
    ),
    results = listOf(result),
    type = CRecipe.Type.SHAPED
)
```
If the following items are input for the recipe above and the player crafts while holding Shift:
```kotlin
val input: Map<CoordinateComponent, ItemStack> = mapOf(
    CoordinateComponent(0, 0) to ItemStack(Material.APPLE, 64),
    CoordinateComponent(1, 0) to ItemStack(Material.GOLD_INGOT, 32)
)
```
The `shiftClicked` and `calledTimes` values in `ResultSupplier.Context` will be as follows:
- `shiftClicked = true`
- `calledTimes = 32`

However, since a ResultSupplier created via `ResultSupplier#single` does not consider `shiftClicked` or `calledTimes`, the provided item will be a single ENCHANTED_GOLDEN_APPLE (amount: 1).

---

Example Code 3

To build a process that grants items while accounting for the `shiftClicked` and `calledTimes` values in the `Context`, you can use [ResultSupplier#timesSingle](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.result/-result-supplier/-companion/times-single.html).
```kotlin
val result = ResultSupplier.timesSingle(ItemStack(Material.ENCHANTED_GOLDEN_APPLE))
```

If you replace the `result` in Example Code 2-1 with the one from Example Code 3 and provide the same input, the ResultSupplier will provide 32 ENCHANTED_GOLDEN_APPLEs, as it now considers `shiftClicked` and `calledTimes`.

# Context
This class contains the information provided to the ResultSupplier.

## ResultSupplier.Context
- `recipe: CRecipe`: The `CRecipe` that owns this ResultSupplier.
- `crafterID: UUID`: The UUID of the player attempting to craft the recipe.
- `relation: MappedRelation`: The mapping between the recipe's layout and the input item arrangement.
- `mapped: Map<CoordinateComponent, ItemStack>`: The input item arrangement and the actual `ItemStack` instances.
- `shiftClicked: Boolean`: Whether the player held the Shift key while crafting.
- `calledTimes: Int`: Assigned the maximum possible craftable amount only when `shiftClicked = true`.
- `isMultipleDisplayCall: Boolean`: Whether the call originated from the "all candidates display" system.
- `isAsync: Boolean`: Whether this process is being executed asynchronously.

If `isAsync` is true, do not attempt to retrieve World or Player information within the ResultSupplier logic. The Bukkit API will throw an exception for accessing these from an asynchronous thread.

Since version 5.0.17, item creation from both the standard crafting screen and the candidates display screen is performed asynchronously, so `isAsync = true` will be the case in most scenarios. Please be very careful regarding this point when writing your processing logic.