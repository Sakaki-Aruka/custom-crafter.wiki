
# ResultSupplier
　CustomCrafter における成果物の供給は
- 通常レシピ: [ResultSupllier](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.result/-result-supplier/index.html) 
- 自動クラフトレシピ: [AutoCraftResultSupplier](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.objects.result/-auto-craft-result-supplier/index.html)  

が担っています。  
  
ResultSupplier / AutoCraftResultSupplier は f という名前のフィールド関数を持ち、その関数は ResultSupplier.Config / AutoCraftResultSupplier.Config を受け取って `List<ItemStack>` を返します。  
戻り値の List<ItemStack> はすべて統合された後に `CRecipe.getResults` などを通じて提供されます。  

また、Config の `list` は、この ResultSupplier が実行されるまでに収集した他の ResultSupplier / AutoCraftResultSupplier から提供された全てのアイテムを含んだ変更可能リストであり、特定のアイテムを削除したりすることができます。  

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
  
`Config` の `shiftClicked` と `calledTimes` を無視して、1 回のクラフトで指定した ItemStack を 1 度だけ与えたい場合には [ResultSupplier#single](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.result/-result-supplier/-companion/single.html) を利用することができます。  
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
上記のレシピに対して以下のような入力アイテムがあり、プレイヤーが Shift をクリックしながらクラフトしたとき、
```kotlin
val input: Map<CoordinateComponent, ItemStack> = mapOf(
  CoordinateComponent(0, 0) to ItemStack(Material.APPLE, 64),
  CoordinateComponent(1, 0) to ItemStack(Material.GOLD_INGOT, 32)
)
```
ResultSupplier.Config の shiftClicked と calledTimes はそれぞれ以下のようになります。
- shiftClicked = true
- calledTimes = 32
  
しかし ResultSupplier#single によって作成された ResultSupplier は shiftClicked と calledTimes を考慮しないため提供されるアイテムは 個数 1 の ENCHANTED_GOLDEN_APPLE になります。  

---

Example Code 3  

`Config` の `shiftClicked` と `calledTimes` の呼び出し回数を考慮しつつアイテムを渡す処理を組み立てるには [ResultSupplier#timesSingle](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.result/-result-supplier/-companion/times-single.html) を利用することができます。  
```kotlin
val result = ResultSupplier.timesSingle(
  ItemStack(Material.ENCHANTED_GOLDEN_APPLE)
)
```
  
Example Code 2-1 のレシピの result を上記の Example Code 3 のものに置き換えて同じ入力を与えると、 shiftClicked と calledTimes を考慮するので ResultSupplier は個数 32 の ENCHANTED_GOLDEN_APPLE を提供します。

# Config
基本的な機能は ResultSupplierConfig で定義されており、ResultSupplier.Config / AutoCraft.Config ではそれぞれに特化した機能を含んだ実装がされています。  
ユーザーサイドで初期化を行うことはできません。  

それぞれで定義・実装されている機能は以下の通りです。  
## ResultSupplierConfig
- `relation: MappedRelation`: レシピの配置と入力されたアイテム配置の紐づけ
- `mapped: Map<CoordinateComponent, ItemStacK>`: 入力されたアイテムの配置とアイテムの実体(ItemStack)
- `shiftClicked: Boolean`: 作成時にプレイヤーがシフトを押しながら作成したか否か
- `calledTimes: Int`: `shiftClicked = true` のときに限り、最小の作成個数が代入される
- `list: List<ItemStack>`: この ResultSupplier が実行されるまでに他の ResultSupplier から提供されたアイテムのリスト

## ResultSupplier.Config 
- `crafterID: UUID`: 作成するプレイヤーの UUID
- `isMultipleDisplayCall: Boolean`: `CustomCrafterAPI.USE_MULTIPLE_RESULT_CANDIDATE_FEATURE` が true の場合にのみ、一覧画面に表示するためのアイテム回収か否かを示す。その他の場合はすべて false

## AutoCraftResultSupplier.Config
- `autoCrafterBlock: Block`: 自動クラフトを呼び出したクラフターブロックのブロックインスタンス
