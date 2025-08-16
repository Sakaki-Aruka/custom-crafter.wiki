# CustomCrafterAPI
CustomCrafterAPI ではこのプラグインが動作するモードをなど設定することができます。  

# Constants
## API_VERSION
CustomCrafterAPI のバージョン文字列です。  
CustomCrafter 本体のバージョンとは異なり、 CustomCrafter v5.0 を API v0.1 として番号を割り振っています。  

## IS_STABLE
CustomCrafterAPI が安定バージョンかを示す真偽値です。  
v5.0.11 現在では `false` です。  

## IS_BETA
CustomCrafterAPI がベータバージョンかを示す真偽値です。  
v5.0.11 現在では `true` です。  

## AUTHORS
CustomCrafterAPI の作成者の名前の集合です。  
v5.0.11 現在では `Sakaki-Aruka` のみが含まれています。

## AUTO_CRAFTING_CONFIG_COMPABILITIES
自動クラフト機能のバージョン間での互換性を示す設定を返却します。  (`Map<String, Set<String>>`)

# Properties Functions
## getResultGiveCancel: boolean
CustomCrafter の作成画面からアイテムを作成したときに、全ての作成フローを CustomCrafterAPI が担うか否かを示す真偽値を返します。  
デフォルトでは `false` を返します。  

## setResutlGiveCancel (boolean)
CustomCrafter の作成画面からアイテムを作成したときに、全ての作成フローを CustomCrafterAPI が担うか否かを設定します。  

`false` に設定したとき、`CreateCustomItemEvent` を発行して CustomCrafterAPI 側での処理を停止します。  
このとき成果物の付与などは行われないため、作成後を自分のプラグインで実装したい場合には `false` に設定することを推奨します。  

## getBaseBlock: Material
CustomCrafter のクラフト画面を開くために作業台の下に設置する必要のあるブロックの種類を返します。  
デフォルトでは金ブロック (`Mateiral.GOLD_BLOCK`) が設定されています。  

## setBaseBlock (Material)
CustomCrafter のクラフト画面を開くために作業台の下に設置する必要のあるブロックの種類を設定します。  
`Material.isBlock` を満たさない引数を受け取ると `IllegalArgumentException` を送出します。  

## getUseMultipleResultCandidateFeature: boolean
クラフト時に入力されたアイテムに対して複数のレシピがヒットしたときに、それら全てを表示して選択する機能が有効になっているかを返します。  
デフォルトは `false` です。  

## setUseMultipleResultCandidateFeature (boolean)
クラフト時に入力されたアイテムに対して複数のレシピがヒットしたときに、それら全てを表示して選択する機能を有効にするかを設定します。  

## getUseAutoCraftingFeature: boolean
自動クラフト機能が有効化されているかを返します。  
デフォルトでは `false` を返します。  

## setUseAutoCraftingFeature (boolean)
自動クラフト機能を有効化するかを設定します。  
機能の有効化に失敗した際には自動で `false` に再設定されます。    

## getBaseBlockSideSize: int
クラフト画面を開くために作業台の下に設置しなければいけないブロックの一辺のサイズを返します。  
デフォルトは 3 ブロックなので 3 が返却されます。  

## setBaseBlockSideSize (int): boolean
クラフト画面を開くために作業台の下に設置しなければいけないブロックの一辺のサイズを設定します。  
偶数、または 3 未満が入力された場合は設定に失敗し `false` が返却されます。  

# Functions
## getRecipes
登録されている全てのカスタムレシピを**イミュータブルな**リストにして返却します。  

## getRandomNCoordinates
与えられたサイズの `CoordinateComponent` の集合を返却します。  
返却される集合に含まれる要素はランダムに生成されたものではなく、`0` から `与えられた数字 - 1` までを `CoordinateComponent` に変換したものになります。

## registerRecipe
カスタムレシピを登録します。  
`RegisterCustomRecipeEvent` を発行し、これがキャンセルされた場合にはレシピを登録しません。  

## unregisteRecipe
カスタムレシピの登録を解除します。  
`UnregisterCustomRecipeEvent` を発行し、これがキャンセルされた場合にはレシピの登録解除を行いません。  





