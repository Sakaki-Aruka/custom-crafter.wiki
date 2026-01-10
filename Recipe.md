


# CRecipe
　CustomCrafter におけるレシピは [CRecipe](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe/index.html) の実装クラスが用いられます。  
  
デフォルトの実装クラスで [CRecipeImpl](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.impl.recipe/-c-recipe-impl/index.html) が用意されていますが、複雑な処理を行いたい場合には以下のフィールドとメソッドを実装した独自のクラスを用いることもできます。  
  
## Fields
```kotlin
    val name: String
    val items: Map<CoordinateComponent, CMatter>
    val type: CRecipeType
    val containers: List<CRecipeContainer>?
    val results: List<ResultSupplier>?
```  
### name
一部機能での表示に用いられます。  
重複していても問題はありませんが、識別性を考慮して独立した名付けを行うことを推奨します。  

### items
6 x 6 のクラフト領域における座標を示す CoordinateComponent と、素材 (CMatter) の組み合わせでアイテムの配置を表現します。  

クラフト領域の左上を (0, 0) とし、右下を (5, 5) とする座標をとります。  
```
(0,0) (1,0) (2,0) (3,0) (4,0) (5,0)
(0,1) (1,1) (2,1) (3,1) (4,1) (5,1)
(0,2) (1,2) (2,2) (3,2) (4,2) (5,2)
(0,3) (1,3) (2,3) (3,3) (4,3) (5,3)
(0,4) (1,4) (2,4) (3,4) (4,4) (5,4)
(0,5) (1,5) (2,5) (3,5) (4,5) (5,5)
```  

---

なお  
```
(0,0) (1,0) (1,0) (1,1) 
```
は
```
xxoooo
xxoooo
oooooo
oooooo
oooooo
oooooo
```
の `x` の領域のみと一致するのではなく、配置が同一であれば一致したとみなされます。  
よって
```
oooooo
oooooo
oooooo
oooooo
ooooxx
ooooxx
```
の `x` の領域も最初の 4 つの座標と一致するとみなされます。

### type
レシピのタイプを示します。  
- `CRecipe.Type.SHAPED` : 定形レシピ。items で指定した形の配置が要求される
- `CRecipe.Type.SHAPELESS` : 不定形レシピ。このとき items の CoordinateComponent は適当な値で良い

### results
このレシピの成果物を提供する [ResultSupplier](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.result/-result-supplier/index.html) のリストです。  
複数の ResultSupplier によって成果物を提供することが許可されています。
    
なお、この要素はオプショナルなため null に設定することも可能です。  
その場合、レシピは作成者に対して成果物を提供しません。  
  
詳細は当 Wiki の [Result ページ](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Result)に掲載しています。

### predicates
このレシピ全体を俯瞰して判定処理を下す [CRecipePredicate](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe-predicate/index.html) のリストです。  
この要素も results と同じくオプショナルなため null に設定することが可能です。  

詳細は当 Wiki の [Extra elements ページ](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements) に掲載しています。  

# Default implementation class of CRecipe
CustomCrafter は CRecipe インターフェースを実装した CRecipeImpl を用意しています。  

定形、不定形レシピの組み立ての例を以下に示します。  
## CRecipe.Type.SHAPED

```kotlin
val matter: CMatter = CMatterImpl.of(Material.STONE)
val shapedRecipe: CRecipe = CRecipeImpl(
  name = "shapedlRecipe",
  items = mapOf(
    CoordinateComponent(0, 0) to matter,
    CoordinateComponent(1, 0) to matter, 
    CoordinateComponent(2, 0) to matter, 
    CoordinateComponent(0, 1) to matter,
    CoordinateComponent(2, 1) to matter,
    CoordinateComponent(0, 2) to matter,
    CoordinateComponent(1, 2) to matter,
    CoordinateComponent(2, 2) to matter
  ),
  type = CRecipe.Type.SHAPED
)
```
  
以下のコードは上記のものと同じ CRecipe を組み立てます。  
([CoordinateComponent#square](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.objects.recipe/-coordinate-component/-companion/square.html))

```kotlin
val shapedRecipe: CRecipe = CRecipeImpl(
  name = "shapedRecipe",
  items = CoordinateComponent.square(3)
      .map { c -> c to CMatterImpl.of(Material.STONE) }
      .toMap(),
  results = listOf(ResultSupplier.timesSingle(ItemStack(Material.COMMAND_BLOCK))),
  type = CRecipe.Type.SHAPED
)
```
  
また、CMatter の配置を文字列で指定することも可能です。  
([CoordinateComponent.recipeMapFromStringList()](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.objects.recipe/-coordinate-component/-companion/recipe-map-from-string-list.html))
```kotlin
val stringList: List<String> = listOf(
    "s,s,s",
    "s,,s",
    "s,s,s"
)
val relate: Map<String, CMatter> = mapOf(
    "s" to CMatterImpl.of(Material.STONE)
)
val recipeMap = CoordinateComponent.recipeMapFromStringList(stringList, matter)
val shapedRecipe: CRecipe = CRecipeImpl(
    name = "shapedRecipe",
    items = recipeMap
)
```

## CRecipe.Type.SHAPELESS
不定形レシピは以下のメソッドを使うことでより容易に作成することができます。  
### [CRecipeImpl.shapeless()](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.impl.recipe/-c-recipe-impl/-companion/shapeless.html)
この関数は CMatter を座標と紐付けることなくリストとして渡すことでレシピを構築することができます。
```kotlin
// 丸石 8 個を要求する不定形レシピ
val shapelessRecipe: CRecipe = CRecipeImpl.shapeless(
    name = "shapelessRecipe",
    items = List(8) { CMatterImpl.of(Material.STONE) }
)
```

### [CoordinateComponent.getN()](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.objects.recipe/-coordinate-component/-companion/get-n.html)
この関数は指定された長さの CoordinateComponent のリストを返却します。  
```kotlin
// 石 8 個を要求してコマンドブロックを作成する不定形レシピ
val shapelessRecipe: CRecipe = CRecipeImpl(
    name = "shapelessRecipe",
    items = CoordinateComponent.getN(8)
        .map { c -> c to CMatterImpl.of(Material.STONE) }
        .toMap(),
    results = listOf(ResultSupplier.timesSingle(ItemStack.of(Material.COMMAND_BLOCK))),
    type = CRecipe.Type.SHAPELESS
)
```

# Register recipes
　定義した CRecipe を CustomCrafterAPI を通してプレイヤーに提供するには、 [CustomCrafterAPI#registerRecipe](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/register-recipe.html) から登録する必要があります。  
  
これは名前の通り CustomCrafter にレシピを登録するものであり、[Event 解説ページ (GitHub Wiki)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Events) にも記載されているようにキャンセル可能イベントとなります。  
そのため CustomCrafterAPI を利用している他のプラグインからのキャンセルにより完了できない可能性があります。  

# Unregister recipes
　レシピの登録と同じように、 [CustomCrafterAPI#unregisterRecipe](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/unregister-recipe.html) では登録を解除することができます。  
  
この関数も同じようにキャンセル可能イベントであるため、何かしらの理由によってキャンセルされた場合はレシピは削除されず、引き続き利用可能になります。  

また、すべてのレシピを一括で登録解除することも可能です。  
その場合は [CustomCrafterAPI#unregisterAllRecipes](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/unregister-all-recipes.html) を呼び出します。  
