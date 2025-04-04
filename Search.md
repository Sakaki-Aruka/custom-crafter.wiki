# Search
　CustomCrafter をライブラリとして利用する場合、コア機能であるレシピの検索機能を利用することができます。  
```kotlin
val player: Player
val searchResult: Search.SearchResult = Search.search(
  player.uniqueID,
  view, //CraftView
) ?: run {
  println("No matched recipes are there.")
}
```
```kotlin
val player: Player
val searchResult: Search.SearchResult = Search.search(
  player,
  list, // List<ItemStack>
) ?: run {
  println("No matched recipes are there.")
}
```
  
上記のように記述することで検索結果を含む `SearchResult` クラスを取得することができます。  

## CraftView
　CraftView はレシピ検索のために必要な引数のクラスであり、入力アイテムとその配置を保持しています。  
利用側でコンストラクタを使用した初期化はできず、以下の方法によってのみ取得することができます。  

---

CustomCrafter のクラフトインベントリを `CraftView#fromInventory` に渡す。    
```kotlin
// Get a CraftView instance from CraftView#fromInventory
val gui: Inventory = CustomCrafterAPI.getCraftingGUI()
// Put items or something
val view = CraftView.fromInventory(gui) ?: return
```
なお、インベントリから取得する方法は戻り値が Nullable になります。

---
  
`CraftView#fromJson` に適切な Json 文字列を渡す
```kotlin
val json: String = // Valid CraftView json string
val view: CraftView.fromJson(json)
```
適切な Json 文字列が渡されていない場合、解析エラーが発生するおそれがあります。

## SearchResult
　SearchResult は Search#search で得られる検索の結果を示すクラスです。  
利用側でコンストラクタを使用することはできず、検索の結果として提供されるもののみを操作することになります。  
  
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
`VanillaSearch#search` に `World` と `Inventory` を渡すと Nullable なレシピが返却されます。  
このときに必要とされる Inventory は CustomCrafter の GUI である必要があります。  
```kotlin
val gui: Inventory = CustomCrafterAPI.getCraftingGUI()
val cobblestone = ItemStack(Material.COBBLESTONE)
for (x in (0..<3)) {
  for (y in (0..<3)) {
    if (x == 1 && y == 1) continue
    gui.setItem(x + y*9, cobblestone)
  }
}
// You can get a furnace recipe.
val vanillaRecipe: Recipe = VanillaSearch.search(Bukkit.getWorlds().first(), gui) ?: return
val furnace: ItemStack = vanillaRecipe.getResult()
```
