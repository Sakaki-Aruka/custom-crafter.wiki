# Extra elements
CustomCrafter recipes allow you to set detailed conditions for recipe creation checks using the following elements. Since these are interfaces, you can create and use custom implementations that extend their fields.

Extension Elements
- CRecipeContainer
- CMatterPredicate

# CRecipeContainer
## Intro
CRecipeContainer holds a function that is executed when an item is created.
Although ResultSupplier also holds a function executed upon item creation, CRecipeContainer differs in that you can specify the provided elements and execution conditions in detail.

The default implementation is [CRecipeContainerImpl](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.impl.recipe/-c-recipe-container-impl/index.html).

## Impl
CRecipeContainer holds a list of condition and execution function combinations as fields.
```kotlin
interface CRecipeContainer(
    val predicate: (CRecioeContainer.Context) -> Boolean,
    val consumer: (CRecipeContainer.Context) -> Unit
)
```

The condition `predicate` is executed, and if the result is true, the `consumer` is executed. If the result is false, it is not executed.
Both `predicate` and `consumer` are lambda functions that receive the same Context, with `predicate` returning a Boolean and `consumer` returning Unit.

- [CRecipeContainer (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe-container/index.html)
- [CRecipeContainer.Context (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe-container/-context/index.html)

```kotlin
// Example Code
val container = CRecipeContainerImpl(
    predicate: { ctx -> ctx.userID.toString() == "069a79f4-44e9-4726-a5be-fca90e38aaf5" }, // only 'Notch'
    consumer: { ctx ->
        Bukkit.getPlayer(ctx.userID)?.giveExpLevels(100)
    }
)
```


# CMatterPredicate
## Intro
CMatterPredicate is a checking mechanism that can be used for inspections beyond the `candidate` and `amount` checks when processing CMatter.
It holds a lambda function `predicate` that accepts a Context and returns a Boolean.

- [CMatterPredicate](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.matter/-c-matter-predicate/index.html)
- [CMatterPredicate.Context](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.matter/-c-matter-predicate/-context/index.html)

In CMatter, it is defined as:
```kotlin
val predicate: Set<CMatterPredicate>?
```
This allows you to specify multiple custom conditions.
If multiple custom conditions are specified, the check is considered to have failed unless all of them evaluate to true.

## Impl
It holds a lambda function field that takes Context as an argument and returns a Boolean.


Implementation example (Performs checks on enchantment elements. Default implementation in CEnchantMatterImpl)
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