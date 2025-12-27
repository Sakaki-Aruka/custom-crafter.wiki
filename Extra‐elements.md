
# Extra elements
CustomCrafter のレシピでは以下の要素を利用して検索やクラフト画面などをカスタムすることができます。  
- CRecipeContainer
- CMatterPredicate
- CraftUIDesigner

# CRecipeContainer
## Intro
　CRecipeContainer はアイテム作成時に実行される関数を持ちます。  
ResultSupplier もアイテム作成時に実行される関数ではありますが、提供される要素や実行条件を細かく指定することができる点が異なります。  

デフォルト実装は [CRecipeContainerImpl](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.impl.recipe/-c-recipe-container-impl/index.html) です。
  
## Impl
CRecipeContainer は条件と実行する関数の組み合わせのリストをフィールドに持ちます。  
```kotlin
interface CRecipeContainer(
    val predicate: (CRecioeContainer.Context) -> Boolean,
    val consumer: (CRecipeContainer.Context) -> Unit
)
```   

条件となる `predicate` が実行され、その結果が true であれば `consumer` が実行され、 false のときは 実行されません。  
predicate と consumer は同じ Context を受け取り Boolean と Unit を返すラムダ関数です。  

- [CRecipeContainer (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe-container/index.html)
- [CRecipeContainer.Context (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe-container/-context/index.html)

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
　CMatterPredicate は CMatter のチェック時に candidate や数量以外の検査のために利用することができるチェック機能です。  
コンテキストを受け取り Boolean を返却するラムダ関数 `predicate` を持ちます。  

- [CMatterPredicate](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.api.interfaces.matter/-c-matter-predicate/index.html)
- [CMatterPredicate.Context](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.api.interfaces.matter/-c-matter-predicate/-context/index.html)
  
CMatter では  
```kotlin
val predicate: Set<CMatterPredicate>?
```  
のように定義されており、複数の独自条件を指定することができます。  
複数個の独自条件が指定されている場合は、全てが true にならなければチェックに失敗したと判定します。  
  
## Impl
Context を引数にとり Boolean を返すラムダ関数をフィールドに持ちます。  
  
  
実装例 (エンチャント要素に対する判定を行う。 CEnchantMatterImpl でのデフォルト実装)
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
[CraftUIDesigner](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.ui/-craft-u-i-designer/index.html) はクラフト画面のカスタマイズを行うことができます。  
以下の要素について設定することができます。  
- クラフト画面のタイトル
- 成果物が配置されるスロット番号
- アイテム作成時にクリックされるスロット番号と配置されるアイテム
- 空きスロットのスロット番号と配置されるアイテム

上記の要素はすべてコンテキストを受け取ってコンテンツを返すようになっており、プレイヤーごとにクラフト画面をカスタマイズすることができます。  

変更を適用するには [CustomCrafterAPI#setCraftUIDesigner](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/set-craft-u-i-designer.html) を利用します。

## Impl

実装例 (デフォルト UI)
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