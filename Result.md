# ResultSupplier
　CustomCrafter における成果物の供給は [ResultSupllier](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.result/-result-supplier/index.html) が担っています。  
  
ResultSupplier は func という名前のフィールド関数を持ち、その関数は [ResultSupplier.Config](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.result/-result-supplier/-config/index.html) を受け取って `List<ItemStack>` を返します。  
戻り値の List<ItemStack> はすべて統合された後に `CRecipe.getResults` などを通じて提供されます。  

また、ResultSupplier.Config の `list` は、この ResultSupplier が実行されるまでに収集した他の ResultSupplier から提供された全てのアイテムを含んだ変更可能リストであり、特定のアイテムを削除したりすることができます。  

---

Example Code 1
```kotlin
val result = ResultSupplier { config ->
  if (config.crafterID == UUID.fromString("069a79f4-44e9-4726-a5be-fca90e38aaf5")) {
    // only for Notch
    listOf(ItemStack(Material.ENCHANTED_GOLDEN_APPLE))
  }  else emptyList()
}
```
  
---
Example Code 2  
  
`ResultSupplier.Config` の `shiftClicked` と `calledTimes` を無視して、1 回のクラフトで指定した ItemStack を 1 度だけ与えたい場合には [ResultSupplier#single](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.result/-result-supplier/-companion/single.html) を利用することができます。  
```kotlin
val result = ResultSupplier.single(
  ItemStack(Material.ENCHANTED_GOLDEN_APPLE)
)
```
 
Example Code 2-1
```kotlin
val result = ResultSupplier.single(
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
上記のレシピに対して以下のような入力アイテムがあり、クラフターが Shift をクリックしながらクラフトしたとき、
```kotlin
val input: Map<CoordinateComponent, ItemStack> = mapOf(
  CoordinateComponent(0, 0) to ItemStack(Material.APPLE, 64),
  CoordinateComponent(1, 0) to ItemStack(Material.GOLD_INGOT, 32)
)
```
ResultSupplier.Config の shiftClicked と calledTimes はそれぞれ以下のようになります。
- shiftClicked = true
- calledTimes = 32
  
しかし ResultSupplier#single によって作成された ResultSupplier はshiftClicked と calledTimes を考慮しないため提供されるアイテムは 個数 1 の ENCHANTED_GOLDEN_APPLE になります。  

---

Example Code 3  

`ResultSupplier.Config` の `shiftClicked` と `calledTimes` の呼び出し回数を考慮しつつアイテムを渡す処理を組み立てるには [ResultSupplier#timesSingle](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.result/-result-supplier/-companion/times-single.html) を利用することができます。  
```kotlin
val result = ResultSupplier.timesSingle(
  ItemStack(Material.ENCHANTED_GOLDEN_APPLE)
)
```
  
Example Code 2-1 のレシピの result を上記の Example Code 3 のものに置き換えて同じ入力を与えると、 shiftClicked と calledTimes を考慮するので ResultSupplier は個数 32 の ENCHANTED_GOLDEN_APPLE を提供します。

# ResultSupplier.Config
ResultSupplier.Config は ResultSupplier で利用可能なクラフト時の情報を渡すデータクラスです。  
ユーザーサイドで初期化を行うことはできません。  
  
v5.0.8 では以下の要素が実装されています。  
- `crafterID: UUID`: 作成するプレイヤーの UUID
- `relation: MappedRelation`: レシピの配置と入力されたアイテム配置の紐づけ
- `relation: Map<CoordinateComponent, ItemStacK>`: 入力されたアイテムの配置とアイテムの実体(ItemStack)
- `list: List<ItemStacK>`: この ResultSupplier が実行されるまでに他の ResultSupplier から提供されたアイテムのリスト
- `shiftClicked: Boolean`: 作成時にプレイヤーがシフトを押しながら作成したか否か
- `calledTimes: Int`: `shiftClicked = true` のときに限り、最小の作成個数が代入される
- `isMultipleDisplayCall: Boolean`: `CustomCrafterAPI.USE_MULTIPLE_RESULT_CANDIDATE_FEATURE` が true の場合にのみ、一覧画面に表示するためのアイテム回収か否かを示す。その他の場合はすべて false
