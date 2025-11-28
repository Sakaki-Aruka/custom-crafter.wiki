# CMatter
"Materials" are essential for recipes in CustomCrafter, and classes implementing the [CMatter interface](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.matter/-c-matter/index.html) are used for them.

# Required elements for CMatter implement classes
Classes implementing the CMatter interface are required to implement the following fields:
```kotlin
    val name: String
    val candidate: Set<Material>
    val amount: Int
    val mass: Boolean
    val predicates: Set<CMatterPredicate>?
```
## name
This is the name of the material. Since it is used internally, any appropriate string will suffice.
However, duplication is not recommended.

## candidate
This is the set of items that should be recognized as this material.
```kotlin
candidate = setOf(Material.STONE, Material.COBBLESTONE)
```
If set like this, Stone and Cobblestone will be recognized as this material.

## amount
The number of this material required to complete one instance of the recipe.
It is generally recommended that this value be 1, but a larger number can also be specified.

## mass
Determines whether only one of this material is consumed per craft, regardless of the number of other materials.
It is primarily recommended for use only when incorporating non-stackable items in survival mode, such as water buckets or cake, into a recipe.

## predicates
A set of [CMatterPredicate](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.matter/-c-matter-predicate/index.html) classes, which allows you to define custom inspection criteria in addition to the checks performed by the fields above.
Since this element is optional, you may specify null.
Details are described on the [Implementation of extra elements](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements) page of this Wiki.

# Default implementation classes of CMatter
CustomCrafter implements several classes that provide standard implementations of the CMatter interface.

- [CMatterImpl](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.impl.matter/-c-matter-impl/index.html): The most basic implementation class for CMatter.
- [CEnchantMatterImpl](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.impl.matter.enchant/-c-enchant-matter-impl/index.html): An implementation class for CEnchantMatter, which includes the enchantments on the input item as inspection criteria.
- [CEnchantmentStoreMatterImpl](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.impl.matter.enchant/-c-enchantment-store-matter-impl/index.html): An implementation class for CEnchantmentStoreMatter, which includes enchantments that can be applied to other items using an anvil (like enchanted books) as inspection criteria.
- [CPotionMatterImpl](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.impl.matter.potion/-c-potion-matter-impl/index.html): An implementation class for CPotionMatter, which includes the potion effects on the input item as inspection criteria.

Refer to the following code for defining the most basic material using the CMatterImpl class.
For definitions using other implementation classes, refer to the section below, "Implementation of extensions".

```kotlin
// Definition of the most basic material: only Stone, 1 amount, no custom predicates, not mass
val normalMatter: CMatter = CMatterImpl("STONE", setOf(Material.STONE), 1, false, null)

// The code above can also be written as follows:
val normalMatter2: CMatter = CMatterImpl.single(Material.STONE)
```

# Implementation of extensions
About the three CMatter implementation classes other than CMatterImpl.
## CEnchantMatterImpl
In addition to the CMatter elements, this implementation class contains a set of [CEnchantComponent](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.objects.matter.enchant/-c-enchant-component/index.html) elements to take enchantments as inspection criteria. (`enchantComponents: Set<CEnchantComponent>`)
The input item is considered to match the CMatter only if the inspection results of all included CEnchantComponent elements are true.

The elements of CEnchantComponent are as follows:
- `level: Int`: The required enchantment level.
- `enchantment: Enchantment`: The required enchantment type. Reference: [(PaperMC Enchantment)](https://jd.papermc.io/paper/1.21.4/org/bukkit/enchantments/Enchantment.html)
- `strict: EnchantStrict`: The level of inspection.
  - NOT_STRICT: The presence of this enchantment does not affect the inspection result.
  - ONLY_ENCHANT: The level is irrelevant; it is sufficient if this enchantment is present.
  - STRICT: Both the level and the enchantment must match.

Example Code
```kotlin
// Considers only a Diamond Pickaxe enchanted with Efficiency 1 as a matching material
val enchantMatter: CEnchantMatter = CEnchantMatterImpl(
    name = "EnchantMatter",
    candidate = setOf(Material.DIAMOND_PICKAXE),
    amount = 1,
    mass = false,
    predicates = null,
    enchantComponents = setOf(
        CEnchantComponent(
            level = 1,
            enchantment = Enchantment.EFFICIENCY,
            strict = EnchantStrict.STRICT
        )
    )
)
```

## CEnchantmentStoreMatterImpl
This implementation class includes a set of conditions for enchantments that can be applied to other items as `storedEnchantComponents: Set<CEnchantComponent>`.
The CEnchantComponent used is the same as the one used in CEnchantMatterImpl, so the explanation is omitted here.

Example Code
```kotlin
// Considers only an Enchanted Book containing Efficiency 1 as a matching material
val enchantStoreMatter: CEnchantmentStoreMatter = CEnchantmentStoreMatterImpl(
    name = "EnchantmentStoreMatter",
    candidate = setOf(Material.ENCHANTMENT_BOOK),
    amount = 1,
    mass = true,
    predicates = null,
    storedEnchantComponents = setOf(
        CEnchantComponent(
            level = 1,
            enchantment = Enchantment.EFFICIENCY,
            strict = EnchantStrict.STRICT
        )
    )
)
```

## CPotionMatterImpl
In addition to the CMatter implementation, this implementation class contains a set of [CPotionComponent](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.objects.matter.potion/-c-potion-component/index.html) elements to take potion effects as inspection criteria. (`potionComponents: Set<CPotionComponent>`)
The input item is considered to match the CMatter only if the inspection results of all included CPotionComponent elements are true.

The elements of CPotionComponent are as follows:

- `effect: PotionEffect`: The required potion effect data. Reference: [(PaperMC PotionEffect)](https://jd.papermc.io/paper/1.21.4/org/bukkit/potion/PotionEffect.html)
- `strict: CPotionComponent.PotionStrict`: The level of inspection.
    - NOT_STRICT: The presence of this potion effect does not affect the inspection result.
    - ONLY_EFFECT: The level is irrelevant; it is sufficient if this potion effect is present.
    - STRICT: Both the level and the potion effect must match.

Example Code
```kotlin
// Considers only a (Splash) Potion of Glowing with a duration of 100 ticks and amplifier 1 as a material
val potionMatter: CPotionMatter = CPotionMatterImpl(
    name = "PotionMatter",
    candidate = setOf(Material.POTION, Material.SPLASH_POTION),
    amount = 1,
    mass = true,
    predicates = null,
    potionComponents = setOf(
        CPotionComponent(
            PotionEffect(
                PotionEffectType.GLOWING,
                100, // duration
                1 // amplifier
            ),
            CPotionComponent.PotionStrict.STRICT
        )
    )
)
```