

# Extra elements
CustomCrafter のレシピでは以下の要素を利用して検索やクラフト画面などをカスタムすることができます。  
- CMatterPredicate
- CRecipePredicate
- CraftUIDesigner


# CMatterPredicate
## Intro
　CMatterPredicate は CMatter のチェック時に candidate や数量以外の検査のために利用することができるチェック機能です。  
コンテキストを受け取り Boolean を返却する `test` 関数のみが定義された関数型インターフェースとなっています。    

- [CMatterPredicate](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.matter/-c-matter-predicate/index.html)
- [CMatterPredicate.Context](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.matter/-c-matter-predicate/-context/index.html)
  
CMatter では  
```kotlin
val predicate: Collection<CMatterPredicate>?
```  
のように定義されており、複数の独自条件を指定することができます。  
複数個の独自条件が指定されている場合は、全てが true にならなければチェックに失敗したと判定します。  

5.0.17 での検索処理非同期化に伴い非同期スレッドから呼び出される場合があります。  
非同期スレッドから呼び出されているかどうかは `CMatterPredicate.Context` の `isAsync` の値を用いて判定することができます。  
  
## Impl
実装例 (エンチャント要素に対する判定を行う。 CEnchantMatterImpl でのデフォルト実装)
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

# CRecipePredicate
## Intro
CRecipePredicate はレシピ全体に対する検査に利用することができるチェック機能です。  
CRecipePredicate.Context を受け取り Boolean を返す `test` 関数のみが定義されている関数型インターフェースです。  
- [CRecipePredicate](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe-predicate/index.html)
- [CRecipePredicate.Context](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe-predicate/-context/index.html)   
  
CRecipe では
```kotlin
val predicates: List<CRecipePredicate>?
```  
のように定義されており、複数の独自条件を設定することができます。  

5.0.17 での検索処理非同期化に伴い、非同期スレッドから呼び出されることがあります。  
`CRecipePredicate.Context` が持つ `isAsync` の値を確認することで非同期スレッドから呼び出されているかどうかを確認することができます。  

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
