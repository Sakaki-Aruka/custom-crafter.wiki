# Extra elements
In CustomCrafter recipes, you can use the following elements to customize search logic, crafting interfaces, and more:
- CRecipeContainer
- CMatterPredicate
- CraftUIDesigner

# CRecipeContainer
## Intro
`CRecipeContainer` holds functions that are executed during item creation.  
While `ResultSupplier` also runs functions at creation time, `CRecipeContainer` differs by allowing you to specify the provided elements and execution conditions in much finer detail.

The default implementation is [CRecipeContainerImpl](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.impl.recipe/-c-recipe-container-impl/index.html).

## Impl
`CRecipeContainer` contains a list of pairs consisting of a condition and a function to execute.
```kotlin
interface CRecipeContainer(
    val predicate: (CRecipeContainer.Context) -> Boolean,
    val consumer: (CRecipeContainer.Context) -> Unit
)
```

The `predicate` (condition) is executed; if the result is `true`, the `consumer` is executed. If it is `false`, the consumer is skipped. Both the predicate and consumer receive the same `Context` and return `Boolean` and `Unit` respectively.

- [CRecipeContainer (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe-container/index.html)
- [CRecipeContainer.Context (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe-container/-context/index.html)

```kotlin
// Example Code
val container = CRecipeContainerImpl(
    predicate = { ctx -> ctx.userID.toString() == "069a79f4-44e9-4726-a5be-fca90e38aaf5" }, // only 'Notch'
    consumer = { ctx ->
        Bukkit.getPlayer(ctx.userID)?.giveExpLevels(100)
    }
)
```


# CMatterPredicate
## Intro
`CMatterPredicate` is a checking feature used during `CMatter` validation for inspections other than item candidates or quantities. It holds a lambda function `predicate` that receives a context and returns a `Boolean`.

- [CMatterPredicate](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.api.interfaces.matter/-c-matter-predicate/index.html)
- [CMatterPredicate.Context](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.api.interfaces.matter/-c-matter-predicate/-context/index.html)

In `CMatter`, it is defined as:
```kotlin
val predicate: Set<CMatterPredicate>?
```
This allows you to specify multiple unique conditions. If multiple conditions are specified, the check is considered failed unless all of them return `true`.

## Impl
It contains a lambda function field that takes a `Context` as an argument and returns a `Boolean`.

Implementation Example (Checks for enchantment elements; default implementation in `CEnchantMatterImpl`):
```kotlin
        val DEFAULT_ENCHANT_CHECKER = CMatterPredicateImpl { ctx ->
            if (ctx.input.type.isAir) {
                return@CMatterPredicateImpl true
            }
            val enchantMatter = ctx.matter as? CEnchantMatter
                ?: return@CMatterPredicateImpl true

            if (enchantMatter.enchantComponents.isEmpty()) {
                return@CMatterPredicateImpl true
            } else if (ctx.input.itemMeta.enchants.isEmpty()) {
                return@CMatterPredicateImpl false
            }

            val sources: MutableMap<Enchantment, Int> = mutableMapOf()
            ctx.input.enchantments.entries.forEach { (type, level) -> sources[type] = level }
            ctx.input.itemMeta.enchants.entries.forEach { (type, level) -> sources[type] = level }
            return@CMatterPredicateImpl enchantMatter.enchantComponents.all { component ->
                enchantBaseCheck(sources, component)
            }
        }

        internal fun enchantBaseCheck(
            enchants: Map<Enchantment, Int>,
            required: CEnchantComponent
        ): Boolean {
            return when (required.strict) {
                EnchantStrict.ONLY_ENCHANT -> enchants.containsKey(required.enchantment)
                EnchantStrict.STRICT -> {
                    enchants.getOrDefault(required.enchantment, -1) == required.level
                }
            }
        }
```

# CraftUIDesigner
## Intro
[CraftUIDesigner](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.ui/-craft-u-i-designer/index.html) allows you to customize the crafting interface.
You can configure the following elements:
- Crafting screen title
- Slot number where the result is placed
- Slot number for the "craft" button and the item displayed there
- Slot numbers for background/empty slots and the items displayed there

All the above elements receive a context and return content, enabling you to customize the crafting screen for each individual player.

To apply changes, use [CustomCrafterAPI#setCraftUIDesigner](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/set-craft-u-i-designer.html).

## Impl

Implementation Example (Default UI):
```kotlin
        const val RESULT_SLOT = 44
        const val MAKE_BUTTON = 35

        override fun title(context: CraftUIDesigner.Context): Component {
            return "Custom Crafter".toComponent()
        }

        override fun resultSlot(context: CraftUIDesigner.Context): CoordinateComponent {
            return CoordinateComponent.fromIndex(RESULT_SLOT)
        }

        override fun makeButton(context: CraftUIDesigner.Context): Pair<CoordinateComponent, ItemStack> {
            return CoordinateComponent.fromIndex(MAKE_BUTTON) to ItemStack(Material.ANVIL).apply {
                itemMeta = itemMeta.apply {
                    customName(Component.text("Making items"))
                }
            }
        }

        override fun blankSlots(context: CraftUIDesigner.Context): Map<CoordinateComponent, ItemStack> {
            val blank = ItemStack.of(Material.BLACK_STAINED_GLASS_PANE).apply {
                itemMeta = itemMeta.apply {
                    displayName(Component.empty())
                    // An additional datum to prevent accidental menu operation
                    persistentDataContainer.set(
                        NamespacedKey("custom_crafter", UUID.randomUUID().toString()),
                        PersistentDataType.STRING,
                        UUID.randomUUID().toString()
                    )
                }
            }
            return (0..<54)
                .filter { it % 9 >= 6 }
                .minus(RESULT_SLOT)
                .minus(MAKE_BUTTON)
                .associate { CoordinateComponent.fromIndex(it) to blank }
        }
    }
```