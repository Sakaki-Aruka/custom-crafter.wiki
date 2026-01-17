

# CustomCrafter
　CustomCrafter は 1 x 1 から 6 x 6 のレシピを提供するレシピプラグインです。  
Minecraft 標準のアイテムの種類だけを参照する単純なレシピから、入力されたアイテムが持つデータやプレイヤーが持つデータ、果ては外部のデータベースが持つデータを判定に利用することができるなど今までにない機能を多く利用することができます。  

# Acknowledgement
This product includes software developed by the IMT Atlantique. 

# Important notice
CustomCrafter はバージョン 5.X.X の現在、全てが試験的なバージョンとして扱われています。  
そのため、 1 つのバージョンアップでクラスや関数が大幅に変更される可能性があります。  

CustomCrafter のレシピを実装したプラグインを利用する場合は、利用しているバージョンとサーバーに導入されている CustomCrafter のバージョンに互換性があるものかを確認するようにしてください。  


# Installation
　CustomCrafter は 1 つの jar ファイルがサーバーの `plugins` ディレクトリに配置するプラグインと、API を提供するライブラリの両方として機能します。  

なお、 CustomCrafter 単体ではレシピを提供しないため、別途プラグインを作成するか第三者が作成したレシピプラグインを導入する必要があります。  
この仕様はレシピの柔軟性を確保するためですので、ご理解の程よろしくお願いいたします。  

CustomCrafter 単体で提供される機能は以下のとおりになります。  
- CustomCrafter 専用画面からバニラのレシピをクラフトする機能
- 適切な条件下で作業台をクリックしたときに専用画面を開く機能 (デフォルトでは有効。権限設定でトグル可能)
- CustomCrafterAPI の各種設定値を変更可能なコマンド (デフォルトでは管理者権限が必要)
- CustomCrafter 専用画面を開くコマンド (デフォルトでは無効。権限設定を行うことで利用可能)

## Plugin
プラグインとして利用する jar ファイルは GitHub のリリースや Modrinth などから取得することができます。  
[Modrinth ページ](https://modrinth.com/plugin/custom-crafter-api)  

利用時は CustomCrafter とレシピを実装したプラグインの jar ファイルを `plugins` ディレクトリに配置してからサーバーを起動してください。  
 
## Library  
### License
CustomCrafter は MIT ライセンスのもと提供されています。    

### Dependency
ライブラリとしての　CustomCrafter は Maven Central から依存関係として自分のプラグインに組み込むことができます。  
リンクはこちらから [Maven Central (custom-crafter-api)](https://central.sonatype.com/artifact/io.github.sakaki-aruka/custom-crafter-api)  

なお CustomCrafter はレシピの登録・解除を 1 ヶ所で管理しなければいけない都合から、実行時に依存関係が提供される形を取ります。そのため依存関係のスコープを適切に設定する必要があります。  
Maven では `provided`, Gradle では `compileOnly` が適切なスコープとなります。  

CustomCrafter を利用するプラグインを Kotlin で実装する場合には、 Kotlin 標準ライブラリ (kotlin-stdlib) も実行時に依存関係が提供される形を取らなければいけません。  
(CustomCrafter が Kotlin で実装されており、サーバー起動時に kotlin-stdlib をロードするよう指定しているため)
こちらも Maven では `provided`, Gradle では `compileOnly` を利用してください。  

### API
CustomCrafter は拡張レシピのための様々な API を提供します。  
適切な設定を行うことによって、レシピ決定後の処理をハンドルすることや検索処理のみを利用することもできます。  

# Recipe in CustomCrafter
　この Wiki におけるレシピとは基本的に CRecipe インターフェース、またはそれを実装したクラスのことを指し Minecraft オリジナルのレシピとは区別されます。  
レシピをユーザーに提供するためには構成するパーツを定義し、 CustomCrafter に登録する必要があります。  
主に定義しなければいけないパーツは以下の 3 つになります。  
- 素材
- 成果物
- アイテムの配置  

(成果物とは入力されたアイテムがレシピと合致した際に取得することができるアイテムのことを指します)

上記の要素に加えてアイテム作成時に実行される関数などの要素が用意されていますが、挙げた 3 つの要素は常に定義する必要があります。  

# Implementation of elements
　「レシピ」とそれに必要な「素材」についてはそれぞれ CRecipe と CMatter というインターフェースが存在し、それらに対応する CRecipeImpl と CMatterImpl という標準の実装が存在します。(CustomCrafter では基本的に `Impl` サフィックスが付くクラスが標準実装となります。) それらを利用することで基本的なアイテムを扱うレシピを作成することができますが、インターフェースを継承し独自のフィールドを持ったクラスを作成することでより高度な処理を実装することも可能です。  
「成果物」と「アイテムの配置」に関してはそれぞれ ResultSupplier と CoordinateComponent というクラスが用意されているので、それらを利用して組み立てることになります。  
  
各要素の実装に関するページへのリンクはこちら
- [素材](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Material)
- [アイテムの配置 / レシピ](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Recipe)
- [成果物](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Result)

# Implementation of extra elements
　上記のセクションで紹介した通り、CustomCrafter にはアイテム作成時などにより高度な処理をするために利用可能な様々な仕組みが用意されています。  
それらを利用することでレシピの検索により細かい条件を設けたり、クラフト画面をプレイヤーごとにカスタムすることが可能です。  
  
要素の実装に関するページへのリンクはこちら
- [レシピ検索時に実行される関数 (CMatterPredicate)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements#cmatterpredicate)
- [アイテム作成時の関数 (CRecipeContainer)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements#crecipecontainer)
- [クラフト画面のカスタマイズ (CraftUIDesigner)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements#craftuidesigner)

# Events
　CustomCrafter はレシピを構成する要素以外にも、様々なイベントを提供しています。  
これらは Bukkit の Event を実装するクラスのため、Minecraft のイベントリスナーを実装するときと同じような形でリスナーを作成することができます。  
CustomCrafterAPI では以下のイベントを提供しています。イベントの種類に関しては今後のアップデートによって追加される可能性があります。  
- [レシピの登録](https://github.com/Sakaki-Aruka/custom-crafter/wiki/CustomCrafter-API)
- [レシピの登録解除](https://github.com/Sakaki-Aruka/custom-crafter/wiki/CustomCrafter-API)
- [レシピ作成直前(キャンセル可)](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Events#precreatecustomitemevent)
- [レシピ作成](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Events#createcustomitemevent)
