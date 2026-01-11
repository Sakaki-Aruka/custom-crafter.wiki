# Extra Elements
In CustomCrafter recipes, you can use the following elements to customize search logic and the crafting interface:
- CMatterPredicate
- CRecipePredicate
- CraftUIDesigner

---

# CMatterPredicate
## Intro
`CMatterPredicate` is a check function used to verify a `CMatter` beyond just the candidate type or quantity. It is a functional interface that defines a single `test` function, which accepts a context and returns a `Boolean`.

- [CMatterPredicate](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.matter/-c-matter-predicate/index.html)
- [CMatterPredicate.Context](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.matter/-c-matter-predicate/-context/index.html)

In `CMatter`, it is defined as follows:
```kotlin
val predicate: Collection<CMatterPredicate>?
```
This allows you to specify multiple custom conditions. If multiple conditions are provided, the check will only pass if all of them return `true`.

With the introduction of asynchronous search in version 5.0.17, this may be called from an asynchronous thread. You can determine whether it is being called from an async thread by checking the `isAsync` value in `CMatterPredicate.Context`.

## Impl
Implementation example (performing checks on enchantment elements; default implementation in `CEnchantMatterImpl`):
```kotlin
        val DEFAULT_ENCHANT_CHECKER = CMatterPredicate { ctx ->
            if (ctx.input.type.isAir) {
                return@CMatterPredicate true
            }
            val enchantMatter = ctx.matter as? CEnchantMatter
                ?: return@CMatterPredicate true

            if (enchantMatter.enchantComponents.isEmpty()) {
                return@CMatterPredicate true
            } else if (ctx.input.itemMeta.enchants.isEmpty()) {
                return@CMatterPredicate false
            }

            val sources: MutableMap<Enchantment, Int> = mutableMapOf()
            ctx.input.enchantments.entries.forEach { (type, level) -> sources[type] = level }
            ctx.input.itemMeta.enchants.entries.forEach { (type, level) -> sources[type] = level }
            return@CMatterPredicate enchantMatter.enchantComponents.all { component ->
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

---

# CRecipePredicate
## Intro
`CRecipePredicate` is a check function used to verify the recipe as a whole. It is a functional interface that defines a `test` function, which receives a `CRecipePredicate.Context` and returns a `Boolean`.

- [CRecipePredicate](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe-predicate/index.html)
- [CRecipePredicate.Context](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe-predicate/-context/index.html)   

In `CRecipe`, it is defined as:
```kotlin
val predicates: List<CRecipePredicate>?
```
This allows you to set multiple custom conditions.

As of version 5.0.17, due to asynchronous searching, this may be called from an async thread. You can verify this by checking the `isAsync` property in `CRecipePredicate.Context`.

---

# CraftUIDesigner
## Intro
[CraftUIDesigner](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.ui/-craft-u-i-designer/index.html) allows you to customize the crafting interface. You can configure the following elements:
- The title of the crafting screen.
- The slot index where the result is placed.
- The slot index and the item used for the "make" button (clicked to craft).
- The slot indices and the items used for empty/background slots.

All the above elements receive a context and return content, allowing you to customize the crafting screen on a per-player basis.

To apply changes, use [CustomCrafterAPI#setCraftUIDesigner](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/set-craft-u-i-designer.html).

## Impl
Implementation example (Default UI):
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