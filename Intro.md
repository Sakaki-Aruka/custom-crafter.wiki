# CustomCrafter
　CustomCrafter は 1 x 1 から 6 x 6 のレシピを提供するレシピプラグインです。  
Minecraft 標準のアイテムの種類だけを参照する単純なレシピから、入力されたアイテムが持つデータやプレイヤーが持つデータ、果ては外部のデータベースが持つデータを判定に利用することができるなど今までにない機能を多く利用することができます。  

# Acknowledgement
This product includes software developed by the IMT Atlantique. 

# Installation
　CustomCrafter はサーバーの `plugins` ディレクトリに配置するプラグインと、API を提供するライブラリとしての両方で利用します。  
プラグインとして利用する jar ファイルは GitHub のリリースから取得することができます。  
前提プラグインや設定ファイルなどは用意せずにそのまま利用することができます。  
  
ライブラリとしての　CustomCrafter は Maven Central から依存関係として自分のプラグインに組み込むことができます。  
リンクはこちらから [Maven Central (custom-crafter-api)](https://central.sonatype.com/artifact/io.github.sakaki-aruka/custom-crafter-api)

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
　「レシピ」とそれに必要な「素材」についてはそれぞれ CRecipe と CMatter というインターフェースが存在し、それらに対応する CRecipeImpl と CMatterImpl という標準の実装が存在します。それらを利用することで基本的なアイテムを扱うレシピを作成することができますが、インターフェースを継承し独自のフィールドを持ったクラスを作成することでより高度な処理を実装することも可能です。  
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
