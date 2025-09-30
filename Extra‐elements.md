# Extra elements
　CustomCrafter では以下の要素でデフォルトの実装に代わり独自の実装を利用することができます。  
- CRecipeFilter
- CRecipeContainer
- CMatterPredicate

# CRecipeFilter
## Intro
　CRecipeFilter はレシピにおける素材の整合性チェックに用いられる要素であり、デフォルトでは以下の要素に対するチェックのフィルターが実装され適用されています。  
- エンチャントされたアイテム
- エンチャント本など他のアイテムに付与できるエンチャントを持つアイテム
- ポーション (スプラッシュポーション、残留ポーションを含む)
  
これらは `CRecipeFilter<out T: CMatter>` を実装しており、`T` 型には CMatter を実装したクラスを必要とします。  
なお、デフォルトで実装されているフィルターは以下の CMatter 継承インターフェースに対するものとなっています。  
- CEnchantMatter
- CEnchantmentStoreMatter
- CPotionMatter
  
## Impl
　CRecipeFilter の実装クラスでは 2 つのメソッドを実装する必要があります。  
### metaTypeCheck
ItemMeta を引数に取り、対象とする CMatter の実装クラスのチェックで必要であれば true を返す必要があります。  
  
デフォルトで実装されている CEnchantmentStoreMatter のチェックフィルタである EnchantStorageFilter では、チェックする対象のアイテムが ItemMeta として EnchantmentStorageMeta を持っている必要があるため以下のような実装がなされています。  
```kotlin
override fun metaTypeCheck(meta: ItemMeta): Boolean {
  return meta is EnchantmentStorageMeta
}
```
  
フィルタが ItemMeta 自体から取得することができる場合は、デフォルトで実装されている CEnchantMatter のチェックフィルタである EnchantFilter でなされている以下のような実装をすることができます。  
```kotlin
override fun metaTypeCheck(meta: ItemMeta): Boolean = true
```
  
## normal
引数に取った `ItemStack` が `CRecipeFilter<out T: CMatter>` に指定した T 型の要素に合致するか否かを返します。  
戻り値の型は `Pair<CRecipeFilter.ResultType, Boolean>` であり、ResultType で必要か否かを示したうえで Boolean で実際の結果を返します。  
  
ResultType は NOT_REQUIRED, FAILED, SUCCESS のいずれかであり、ペアの Boolean の値が効果を持つのは ResultType.SUCCESS の場合のみとなります。  
以下は CRecipeFilter\<CEnchantMatter> の実装クラスである EnchantFilter の normal 実装になります。  
```kotlin
// EnchantFilter: CRecipeFilter<CEnchantMatter>
    override fun normal(
        item: ItemStack,
        matter: CEnchantMatter
    ): Pair<CRecipeFilter.ResultType, Boolean> {
        val itemEnchants: Map<Enchantment, Int> = item.enchantments
        if (matter.enchantComponents.isNotEmpty() && itemEnchants.isEmpty()) return CRecipeFilter.ResultType.FAILED to false
        else if (matter.enchantComponents.isNotEmpty()) return CRecipeFilter.ResultType.NOT_REQUIRED to true

        return CRecipeFilter.ResultType.SUCCESS to matter.enchantComponents.all { base(itemEnchants, it) }
    }

    internal fun base(
        enchants: Map<Enchantment, Int>,
        required: CEnchantComponent
    ): Boolean {
        return when (required.strict) {
            EnchantStrict.INPUT -> true
            EnchantStrict.NOT_STRICT -> true
            EnchantStrict.ONLY_ENCHANT -> {
                enchants.keys.contains(required.enchantment)
            }
            EnchantStrict.STRICT -> {
                enchants.getOrDefault(required.enchantment, -1) == required.level
            }
        }
    }
```

# CRecipeContainer
## Intro
　CRecipeContainer はアイテム作成時に実行される関数を持ちます。  
ResultSupplier もアイテム作成時に実行される関数ではありますが、提供される要素や実行条件を細かく指定することができる点が異なります。  
通常レシピ用の `CRecipeContainer` と自動クラフトレシピ用の `CAutoCraftRecipeContainer` が存在します。  

## Impl
CRecipeContainer / CAutoCraftRecipeContainer は条件と実行する関数の組み合わせのリストをフィールドに持ちます。  
```kotlin
data class CRecipeContainer(
    val predicate: (Context) -> Boolean,
    val consumer: (Context) -> Unit
)
```   

条件となる `predicate` が実行され、その結果が true であれば consumer が実行され、 false のときは consumer は実行されません。  
predicate と consumer は同じ Context を受け取り Boolean と Unit を返すラムダ関数です。  
Context のフィールドは CRecipeContainer.Context と CAutoCraftRecipeContainer.Context で異なります。  

```kotlin
// Example Code
val container = CRecipeContainer(
    predicate: { ctx -> ctx.userID.toString() == "069a79f4-44e9-4726-a5be-fca90e38aaf5" }, // only 'Notch'
    consumer: { ctx ->
        Bukkit.getPlayer(ctx.userID)?.giveExpLevels(100)
    }
)
```  


# CMatterPredicate
## Intro
　CMatterPredicate は CMatter のチェック時に candidate や数量以外の検査のために利用することができるチェック機能です。  
  
CMatter では  
```kotlin
val predicate: Set<CMatterPredicate>?
```  
のように定義されており、複数の独自条件を指定することができます。  
複数個の独自条件が指定されている場合は、全てが true にならなければチェックに失敗したと判定します。  
  
## Impl
いくつかの引数を持ち Boolean を返す関数だけをフィールドに取ります。  
  
引数
- self: ItemStack
- mapped:  Map<CoordinateComponent, ItemStack>
- recipe: CRecipe
- crafterID: UUID
  
実装例
```kotlin
val predicate = CMatterPredicate { self, mapped, recipe, crafterID ->
  crafterID.toString() == "069a79f4-44e9-4726-a5be-fca90e38aaf5"
}
```

