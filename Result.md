

# ResultSupplier
　CustomCrafter における成果物の供給は [ResultSupllier](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.api.interfaces.result/-result-supplier/index.html) が担っています。  
これは CRecipe などと同じくインターフェースであり、デフォルト実装である [ResultSupplierImpl](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.impl.result/-result-supplier-impl/index.html) が用意されています。  
追加のフィールドを持たせたい場合などは ResultSupplier を実装したクラスを作成して利用することができます。  

  
ResultSupplier は f という名前のフィールド関数を持ち、その関数は ResultSupplier.Context を受け取って `List<ItemStack>` を返します。  
戻り値の List<ItemStack> はすべて統合された後に `CRecipe.getResults` などを通じて提供されます。  

また、Config の `list` は、この ResultSupplier が実行されるまでに収集した他の ResultSupplier から提供された全てのアイテムを含んだ変更可能リストであり、特定のアイテムを削除したりすることができます。  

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
  
`Context` の `shiftClicked` と `calledTimes` を無視して、1 回のクラフトで指定した ItemStack を 1 度だけ与えたい場合には [ResultSupplierImpl#single](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.impl.result/-result-supplier-impl/-companion/single.html) を利用することができます。  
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
上記のレシピに対して以下のような入力アイテムがあり、プレイヤーが Shift をクリックしながらクラフトしたとき、
```kotlin
val input: Map<CoordinateComponent, ItemStack> = mapOf(
  CoordinateComponent(0, 0) to ItemStack(Material.APPLE, 64),
  CoordinateComponent(1, 0) to ItemStack(Material.GOLD_INGOT, 32)
)
```
ResultSupplier.Context の shiftClicked と calledTimes はそれぞれ以下のようになります。
- shiftClicked = true
- calledTimes = 32
  
しかし ResultSupplierImpl#single によって作成された ResultSupplier は shiftClicked と calledTimes を考慮しないため提供されるアイテムは 個数 1 の ENCHANTED_GOLDEN_APPLE になります。  

---

Example Code 3  

`Context` の `shiftClicked` と `calledTimes` の呼び出し回数を考慮しつつアイテムを渡す処理を組み立てるには [ResultSupplierImpl#timesSingle](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter%205.0.15-p1/io.github.sakaki_aruka.customcrafter.impl.result/-result-supplier-impl/-companion/times-single.html) を利用することができます。  
```kotlin
val result = ResultSupplierImpl.timesSingle(ItemStack(Material.ENCHANTED_GOLDEN_APPLE))
```
  
Example Code 2-1 のレシピの result を上記の Example Code 3 のものに置き換えて同じ入力を与えると、 shiftClicked と calledTimes を考慮するので ResultSupplier は個数 32 の ENCHANTED_GOLDEN_APPLE を提供します。

# Context
ResultSupplier に提供される情報を持つクラスです。  
ユーザーサイドで初期化を行うことはできません。  

## ResultSupplier.Context
- `recipe: CRecipe`: この ResultSupplier を持つ CRecipe
- `crafterID: UUID`: このレシピを作成しようとしているプレイヤーの ID
- `relation: MappedRelation`: レシピの配置と入力されたアイテム配置の紐づけ
- `mapped: Map<CoordinateComponent, ItemStacK>`: 入力されたアイテムの配置とアイテムの実体(ItemStack)
- `shiftClicked: Boolean`: 作成時にプレイヤーがシフトを押しながら作成したか否か
- `calledTimes: Int`: `shiftClicked = true` のときに限り、最小の作成個数が代入される
- `list: List<ItemStack>`: この ResultSupplier が実行されるまでに他の ResultSupplier から提供されたアイテムのリスト
- `isMultipleDisplayCall: Boolean`: 全候補表示システムから呼び出されたか否か
