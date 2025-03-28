# ResultSupplier
　CustomCrafter における成果物の供給は [ResultSupllier](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.result/-result-supplier/index.html) が担っています。  
  
ResultSupplier は func という名前のフィールド関数を持ち、その関数は [ResultSupplier.Config](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.result/-result-supplier/-config/index.html) を受け取って `List<ItemStack>` を返します。  
戻り値の List<ItemStack> はすべて統合された後に `CRecipe.getResults` などを通じて提供されます。  

また、ResultSupplier.Config の `list` は、この ResultSupplier が実行されるまでに収集した他の ResultSupplier から提供された全てのアイテムを含んだ変更可能リストであり、特定のアイテムを削除したりすることができます。  

Example Code
```kotlin
val result = ResultSupplier { config ->
  if (config.crafterID == UUID.fromString("069a79f4-44e9-4726-a5be-fca90e38aaf5")) {
    // only for Notch
    listOf(ItemStack(Material.ENCHANTED_GOLDEN_APPLE))
  }  else emptyList()
}
```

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