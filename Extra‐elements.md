
# Extra elements
CustomCrafter のレシピでは以下の要素によってレシピ作成時の判定に細かな条件を設けることができます。またこれらはインターフェースであるため、フィールドを拡張した実装を作成して利用することができます。
  
拡張要素
- CRecipeContainer
- CMatterPredicate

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

