
# Search
　CustomCrafter をライブラリとして利用する場合、コア機能であるレシピの検索機能を利用することができます。  
検索は [Search#search](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.search/-search/search.html) で行います。  
```kotlin
val player: Player = ~~~
val view: CraftView = ~~~
val searchResult: Search.SearchResult = Search.search(player.uniqueId, view)
```
  
上記のように記述することで検索結果を含む `SearchResult` クラスを取得することができます。  

また、バージョン 5.0.17 以降では [Search#asyncSearch](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.search/-search/async-search.html) から非同期で検索を行うことが可能になりました。  
この関数は与えられたレシピに対する検索処理を複数の仮想スレッドに分割して実行します。  
DB や WebAPI の呼び出しといった 1 tick (50ms) 以内に処理を終えるのが難しく、従来の検索処理ではゲームループに影響を与えてしまうような処理を含んだレシピの検索に向いています。  
CustomCrafterAPI デフォルトのクラフト画面や全候補表示機能からの検索にはすべてこの非同期検索が利用されます。  
```kotlin
val player: Player = ~~~
val view: CraftView = ~~~
val future: CompletableFuture<Search.SearchResult> = Search.asyncSearch(player.uniqueId, view)
val result: Search.SearchResult = future.get()
```

## CraftView
　CraftView はレシピ検索のために必要な引数のクラスであり、入力アイテムとその配置を保持しています。  

---

## SearchResult
　SearchResult は Search 検索の結果を示すクラスです。    
  
vanilla メソッドで Minecraft バニラの検索結果 (Nullable) を取得し、customs メソッドでカスタムレシピの検索結果を取得することができます。  
```kotlin
val result: Search.SearchResult = ~~~

val vanilla: Recipe? = result.vanilla()
val customs: List<Pair<CRecipe, MappedRelation>> = result.customs()
```
`customs` メソッドの戻り値 `List<Pair<CRecipe, MappedRelation>>` は、入力アイテムにマッチするレシピと、そのレシピ内の対応関係を示すリストです。 
  
Minecraft バニラのレシピは 1 つの入力に対しての成果物が 1 つしか無いため Recipe (ここでの Recipe は Minecraft 側のレシピを指す) が単体で返却されます。  
しかしカスタムレシピは 1 つの入力に対して複数のレシピがマッチする可能性があるため結果がリストで返却されます。

# VanillaSearch
　CustomCrafter ではカスタムレシピだけでなく通常レシピの検索もサポートしています。  
`VanillaSearch#search` に `World` と `CraftView` を渡すと Nullable なレシピが返却されます。  
```kotlin
// #: cobblestone
// 
// ###
// # #
// ###
val view = CraftView(
    materials = CoordinateComponent.square(3).associateWith { ItemStack.of(Material.COBBLESTONE) },
    result = ItemStack.empty()
)
// You can get a furnace recipe.
val vanillaRecipe: Recipe = VanillaSearch.search(Bukkit.getWorlds().first(), view) ?: return
val furnace: ItemStack = vanillaRecipe.getResult()
```
