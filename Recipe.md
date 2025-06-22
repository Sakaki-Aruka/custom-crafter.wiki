
# CRecipe
　CustomCrafter におけるレシピは [CRecipe](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.recipe/-c-recipe/index.html) の実装クラスが用いられます。  
  
デフォルトの実装クラスで [CRecipeImpl](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.recipe/-c-recipe-impl/index.html) が用意されていますが、複雑な処理を行いたい場合には以下のフィールドとメソッドを実装したクラスを用いなければいけません。  
  
v5.0.10 より自動クラフト機能が追加され、CRecipe インターフェースを継承した AutoCraftRecipe インターフェースが登場しました。  
自動クラフト機能でカスタムレシピを提供するには、AutoCraftRecipe インターフェースの実装クラスを利用する必要があります。自動クラフトレシピは通常のレシピとしても機能させることができ、その場合の機能はこのページに記載されている通りの働きをします。特化したについては本 Wiki の AutoCraftRecipe ページをご覧ください。  


## Fields
```kotlin
    val name: String
    val items: Map<CoordinateComponent, CMatter>
    val type: CRecipeType
    val containers: List<CRecipeContainer>?
    val results: List<ResultSupplier>?
    val filters: Set<CRecipeFilter<CMatter>>?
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
- `CRecipeType.NORMAL` : 定形レシピ。items で指定した形の配置が要求される
- `CRecipeType.AMORPHOUS` : 不定形レシピ。このとき items の CoordinateComponent は適当な値で良い

### results
このレシピの成果物を提供する ResultSupplier のリストです。  
複数の ResultSupplier によって成果物を提供することが許可されています。
    
なお、この要素はオプショナルなため null に設定することも可能です。  
その場合、レシピは作成者に対して成果物を提供しません。  
  
詳細は当 Wiki の [Result ページ](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Result)に掲載しています。

### containers, filters
詳細は当 Wiki の [Implementation of extra elements](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements) ページに記載しています。

## Methods
CRecipe の実装クラスは以下のメソッドを実装する必要があります。  
```kotlin
fun replaceItems(
  newItems: Map<CoordinateComponent, CMatter>
): CRecipe
```  
このメソッドは `newItems` を現在の items と交換した CRecipe のインスタンスを返却する必要があります。  
  
CRecipeImpl における実装は以下の通りです。  
```kotlin
    override fun replaceItems(newItems: Map<CoordinateComponent, CMatter>): CRecipeImpl {
        return CRecipeImpl(
            this.name,
            newItems,
            this.containers,
            this.results,
            this.filters,
            this.type
        )
    }
```

# Default implementation class of CRecipe
CustomCrafter は CRecipe インターフェースを実装した CRecipeImpl を用意しています。  

定形、不定形レシピの組み立ての例を以下に示します。  
## CRecipeType.NORMAL

```kotlin
val matter: CMatter = CMatterImpl.single(Material.STONE)
val normalRecipe: CRecipe = CRecipeImpl(
  name = "normalRecipe",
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
  type = CRecipeType.NORMAL
)
```
  
以下のコードは上記のものと同じ CRecipe を組み立てます。  
([CoordinateComponent#square](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.recipe/-coordinate-component/-companion/square.html))

```kotlin
val normalRecipe: CRecipe = CRecipeImpl(
  name = "normalRecipe",
  items = CoordinateComponent.square(3)
      .map { c -> c to CMatterImpl.single(Material.STONE) }
      .toMap(),
  type = CRecipeType.NORMAL
)
```

## CRecipeType.AMORPHOUS
([CustomCrafterAPI#getrandomNCoordinates](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/get-random-n-coordinates.html))
```kotlin
val amorphousRecipe: CRecipe = CRecipeImpl(
  name = "amorphousRecipe",
  items = CustomCrafterAPI.getRandomNCoordinates(8)
      .map { c -> c to CMatterImpl.single(Material.STONE) }
      .toMap(),
  type = CRecipeType.AMORPHOUS
)
```

# Register recipes
　定義した CRecipe を CustomCrafter を通してプレイヤーに提供出来るようにするには、 [CustomCrafterAPI#registerRecipe](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/register-recipe.html) から登録する必要があります。  
  
これは名前の通り CustomCrafter にレシピを登録するものであり、[Event ページ]() にも記載されているようにキャンセル可能イベントであるため CustomCrafterAPI を利用している他のプラグインからのキャンセルにより完了できない可能性があります。  

# Unregister recipes
　レシピの登録と同じように、 [CustomCrafterAPI#unregisterRecipe](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/unregister-recipe.html) では登録を解除することができます。  
  
この関数も同じようにキャンセル可能イベントであるため、何かしらの理由によってキャンセルされた場合はレシピは削除されず、引き続き利用可能になります。  
