# ResultSupplier
In CustomCrafter, the supplying of the resulting product is handled by the [ResultSupplier interface](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.result/-result-supplier/index.html).
Like CRecipe, this is an interface, and a default implementation, [ResultSupplierImpl](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.impl.result/-result-supplier-impl/index.html), is provided.
You can create and use a custom class that implements ResultSupplier if you wish to include additional fields.

ResultSupplier has a field function named `f`, and this function accepts a ResultSupplier.Context and returns a `List<ItemStack>`.
The returned `List<ItemStack>` is integrated before being provided via `CRecipe.getResults`, etc.

Furthermore, the `list` in `Context` is a mutable list containing all items provided by other ResultSuppliers that have been executed up to this point, allowing you to delete specific items.

---

Example Code 1
```kotlin
val result = ResultSupplierImpl { context ->
    if (context.crafterID == UUID.fromString("069a79f4-44e9-4726-a5be-fca90e38aaf5")) {
        // only for Notch
        listOf(ItemStack(Material.ENCHANTED_GOLDEN_APPLE))
    }  else emptyList()
}
```

---
Example Code 2

If you want to provide a specified ItemStack only once per craft, ignoring `shiftClicked` and `calledTimes` in the `Context`, you can use [ResultSupplierImpl#single](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.impl.result/-result-supplier-impl/-companion/single.html).
```kotlin
val result = ResultSupplierImpl.single(
    ItemStack(Material.ENCHANTED_GOLDEN_APPLE)
)
```

Example Code 2-1
```kotlin
val result = ResultSupplierImpl.single(
    ItemStack(Material.ENCHANTED_GOLDEN_APPLE)
)

val recipe: CRecipe = CRecipeImpl(
    name = "better golden apple recipe",
    items = mapOf(
        CoordinateComponent(0, 0) to CMatterImpl.single(Material.APPLE),
        CoordinateComponent(1, 0) to CMatterImpl.single(Material.GOLD_INGOT)
    ),
    results = listOf(result),
    type = CRecipeType.NORMAL
)
```
For the recipe above, if the input items are as follows and the player crafts while holding Shift:
```kotlin
val input: Map<CoordinateComponent, ItemStack> = mapOf(
    CoordinateComponent(0, 0) to ItemStack(Material.APPLE, 64),
    CoordinateComponent(1, 0) to ItemStack(Material.GOLD_INGOT, 32)
)
```
The `shiftClicked` and `calledTimes` in ResultSupplier.Context will be:
- `shiftClicked` = true
- `calledTimes` = 32

However, because the ResultSupplier created by `ResultSupplierImpl#single` ignores `shiftClicked` and `calledTimes`, the item provided will be one ENCHANTED_GOLDEN_APPLE with an amount of 1.

---

Example Code 3

To construct a process that provides items while considering the number of calls based on `shiftClicked` and `calledTimes` from `Context`, you can use [ResultSupplierImpl#timesSingle](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.impl.result/-result-supplier-impl/-companion/times-single.html).
```kotlin
val result = ResultSupplierImpl.timesSingle(ItemStack(Material.ENCHANTED_GOLDEN_APPLE))
```
If you replace the `result` in Example Code 2-1's recipe with the one from Example Code 3 and provide the same input, ResultSupplier will consider `shiftClicked` and `calledTimes`, providing one ENCHANTED_GOLDEN_APPLE with an amount of 32.

# Context
The class that holds information provided to the ResultSupplier.
It cannot be initialized by the user side.  

[ResultSupplier.Context](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.result/-result-supplier/-context/index.html)

## ResultSupplier.Context
- `recipe: CRecipe`: The CRecipe that possesses this ResultSupplier.
- `crafterID: UUID`: The ID of the player attempting to create this recipe.
- `relation: MappedRelation`: The mapping between the recipe placement and the input item placement.
- `mapped: Map<CoordinateComponent, ItemStacK>`: The arrangement of input items and the actual item entities (ItemStack).
- `shiftClicked: Boolean`: Whether the player crafted while holding Shift.
- `calledTimes: Int`: Only when `shiftClicked = true`, the minimum number of crafts possible is assigned.
- `list: List<ItemStack>`: A list of items provided by other ResultSuppliers up to the point this ResultSupplier is executed.
- `isMultipleDisplayCall: Boolean`: Whether or not this call was made by the "all candidates display system."