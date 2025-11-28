# CustomCrafterAPI
CustomCrafterAPI の情報や動作設定を設定・取得することができます。

# Functions
以下の関数を利用して CustomCrafterAPI が提供するレシピなどの設定・確認を行うことができます
- [getRecipes](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/get-recipes.html): CustomCrafterAPI に登録されているすべてのレシピを返す
- [registerRecipe](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/register-recipe.html): CustomCrafterAPI にレシピを登録する
- [unregisterReicpe](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/unregister-recipe.html): CustomCrafterAPI からレシピを登録解除する
- [hasFullCompatibility](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/has-full-compatibility.html): 引数に指定されたバージョン文字列と現在の CustomCrafterAPI に完全な互換性があるかどうか
- [getRandomNCoordinates](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/get-random-n-coordinates.html): 与えられたサイズの [CoordinateComponent](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.objects.recipe/-coordinate-component/index.html) を返します

# Preferences
以下の項目について、設定・取得・デフォルト設定に戻すことができます。
- BaseBlock: 作業台の下に設置しなければいけないブロックの種類
- BaseBlockSide: 作業台の下に設置しなければいけないブロックの一辺の長さ
- ResultGiveCancel: CustomCrafter 専用の UI からアイテムを作成したときに、すべての作成フローを CustomCrafterAPI が担うかどうか
- UseCustomCraftUI: CustomCrafter 専用の UI を作業台から開けるようにするかどうか
- UseMultipleResultCandidateFeature: 入力されたアイテムに一致するレシピが複数あるときにそのすべてを表示するモードを有効にするかどうか
- AllCandidateNotDisplayableitem: 入力されたアイテムに一致するレシピをすべて表示するモードで成果物がないときに表示するアイテム

# Constants
以下の項目についてデータを取得することができます
- [API_VERSION](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/-a-p-i_-v-e-r-s-i-o-n.html): CustomCrafterAPI のバージョン文字列 (パッチバージョンは含みません)
- [IS_STABLE](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/-i-s_-s-t-a-b-l-e.html): CustomCrafterAPI が安定バージョンかどうか
- [IS_BETA](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/-i-s_-b-e-t-a.html): CustomCrafterAPI がベータバージョンかどうか
- [AUTHORS](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/-a-u-t-h-o-r-s.html): CustomCrafterAPI の作成者の名前