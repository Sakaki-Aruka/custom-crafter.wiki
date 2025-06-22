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

## Impl
CRecipeContainer は条件と実行する関数の組み合わせのリストをフィールドに持ちます。  
```kotlin
data class CRecipeContainer(
  val consumers: List<Pair<Predicate, Consumer>>
)
```  
この `Predicate` と `Consumer` は Java の関数型インターフェースではなく、 CRecipeContainer 内に定義されている(マーカー)インターフェースです。(v5.0.10-1 からインターフェースへ変更されました。)  
Predicate と Consumer にはそれぞれ NormalPredicate/Consumer と AutoCraftPredicate/Consumer という実装クラスが存在します。  
これらは名前の通り、通常レシピに適用可能な NormalPredicate/Consumer と、自動化レシピ(AutoCraftRecipe) の `autoCraftContainers` にのみ適用可能な AutoCraftPredicate/Consumer というような区別をされています。  
それらはすべて関数型のプロパティを持ちますが、実行時に提供される値の型が異なります。

### CRecipeContainer.NormalPredicate
NormalPredicate は NormalConsumer を実行するための条件の判定結果を返す関数をプロパティにもつクラスです。  
以下の引数を取り、それらを利用して Boolean を返すように実装します。  
- crafterID: UUID
- relate: MappedRelation
- mapped: Map<CoordinateComponent, ItemStack>
- list: MutableList\<ItemStack>
  
実装例  
```kotlin
val predicate = CRecipeContainer.NormalPredicate { crafterID, relate, mapped, list ->
  crafterID.toString() == "069a79f4-44e9-4726-a5be-fca90e38aaf5"
}
```
  
関数を実行するのに条件を持たせず、常に実行したい場合は `Consumer.True` を利用することができます。  
```kotlin
val predicate = CRecipeContainer.NormalPredicate.True
/*
 * Predicate.True equals Predicate { _, _, _, _ -> true }
 */
```

### CRecipeContainer.NormalConsumer
NormalConsumer は実行する関数本体です。  
NormalPredicate と同じ引数を取り、戻り値は持ちません。  

### CRecipeContainer.AutoCraftPredicate
AutoCraftPredicate は AutoCraftConsumer を実行するための条件の判定結果を返す関数をプロパティにもつクラスです。  
以下の引数を取り、それらを利用して Boolean を返すように実装します。
- Block: この Predicate を格納する自動クラフトレシピが実行されたブロック
- MappedRelation: レシピと入力の対応 (座標のみ)
- Map<CoordinateComponent, ItemStack>: 座標と実際のアイテムの対応
- MutableList\<ItemStack>: この条件の判定を行うまでに ResultSupplier によって提供された成果物の可変リスト

実装例
```kotlin
val predicate = CRecipeContainer.AutoCraftPredicate { block, _, _, _ ->
  block.location.blockX == 0
  && block.location.blockY == 0
  && block.location.blockZ == 0
}
```

### CRecipeContainer.AutoCraftConsumer
AutoCraftConsumer は AutoCraftPredicate とペアとなり実行される関数本体です。  
AutoCraftPredicate と同じ型の引数を取り、戻り値を持ちません。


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

