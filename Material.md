# CMatter
　CustomCrafter におけるレシピには「素材」が必須であり、それらは [CMatter インターフェース](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.interfaces.matter/-c-matter/index.html)を実装したクラスが用いられます。  
  
# Required elements to CMatter implement classes
　CMatter インターフェースの実装クラスには以下のフィールドの実装が求められます。
```kotlin
    val name: String
    val candidate: Set<Material>
    val amount: Int
    val mass: Boolean
    val predicates: Set<CMatterPredicate>?
```
## name
この素材の名前です。内部的に利用されるものなので適当な文字列で構いません。  
ただし重複させることは推奨されていません。  

## candidate
この素材として認識させるアイテムの集合です。  
```kotlin
candidate = setOf(Material.STONE, Material.COBBLESTONE)
```  
とすると、石と丸石がこの素材として認識されます。  

## amount
レシピを 1 回完成させるために必要なこの素材の個数です。  
通常、この値は 1 とするのが推奨されますが、それより大きい数を指定することもできます。  

## mass
他の素材の数に関係なく、 1 回のクラフトでこの素材を 1 つだけ消費するか否かを設定します。  
主に水バケツやケーキなどサバイバルではスタックできないアイテムをレシピに組み込む際にのみ利用することを推奨します。  

## predicates
[CMatterPredicate](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.matter/-c-matter-predicate/index.html) クラスの集合で、上記のフィールドによる検査に加えて、独自の検査内容を記述することができます。  
この要素はオプショナルなため、null を指定することも可能です。
詳細は当 Wiki の [Implementation of extra elements](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Extra%E2%80%90elements) ページに記載されています。  

# Default implementation classes of CMatter
　CustomCrafter は CMatter インターフェースを実装したクラスを標準でいくつか実装しています。  

- [CMatterImpl](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.matter/-c-matter-impl/index.html): 最もベーシックな CMatter の実装クラス
- [CEnchantMatterImpl](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.matter.enchant/-c-enchant-matter-impl/index.html): 入力されたアイテムが持つエンチャントを検査条件に持つ CEnchantMatter の実装クラス
- [CEnchantmentStoreMatterImpl](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.matter.enchant/-c-enchantment-store-matter-impl/index.html): エンチャント本など金床を利用して他のアイテムへ付与可能なエンチャントを検査条件にもつ CEnchantmentStoreMatter の実装クラス
- [CPotionMatterImpl](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.matter.potion/-c-potion-matter-impl/index.html): 入力アイテムが持つポーション効果を検査条件に持つ CPotionMatter の実装クラス

CMatterImpl クラスで最もベーシックな素材を定義するには以下のコードを参考にしてください。  
その他の実装クラスを用いた定義はこの下のセクション "Implementation of extensions" を参照してください。  
  
```kotlin
// 素材に石のみ、1個、独自条件なしの最もベーシックな素材の定義
val normalMatter: CMatter = CMatterImpl("STONE", setOf(Material.STONE), 1, false, null)

// 上記のコードは以下のようにも書くことができる
val normalMatter2: CMatter = CMatterImpl.single(Material.STONE)
```

# Implementation of extensions
　CMatterImpl 以外の 3 つの CMatter 実装クラスについて
## CEnchantMatterImpl
この実装クラスは CMatter の要素に加えて、エンチャントを検査条件として取るための [CEnchantComponent](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.matter.enchant/-c-enchant-component/index.html) の集合を要素に持ちます。(`enchantComponents: Set<CEnchantComponent>`)  
含まれる CEnchantComponent の検査結果がすべて true になる場合のみ、入力されたアイテムが CMatter に一致したとみなされます。  
  
CEnchantComponent の要素については以下の通りです。  
- `level: Int` : 要求するエンチャントのレベル
- `enchantment: Enchantment` : 要求するエンチャントの種類。 参照 [(PaperMC Enchantment)](https://jd.papermc.io/paper/1.21.4/org/bukkit/enchantments/Enchantment.html) 
- `strict: EnchantStrict` : 検査のレベル
  - NOT_STRICT: このエンチャントの存在は検査結果に影響を及ぼさない
  - ONLY_ENCHANT: レベルは関係なく、このエンチャントが存在していれば良い
  - STRICT: レベルとエンチャントが一致しなければいけない

Example Code
```kotlin
// 効率強化 1 が付与されたダイヤモンドピッケルのみを一致する素材とみなす
val enchantMatter: CEnchantMatter = CEnchantMatterImpl(
  name = "EnchantMatter",
  candidate = setOf(Material.DIAMOND_PICKAXE), 
  amount = 1, 
  mass = false, 
  predicates = null, 
  enchantComponents = setOf(
    CEnchantComponent(
      level = 1,
      enchantment = Enchantment.EFFICIENCY,
      strict = EnchantStrict.STRICT
    )
  )  
)
```

## CEnchantmentStoreMatterImpl
この実装クラスには他のアイテムに付与可能なエンチャントに対する条件の集合が  `storedEnchantComponents: Set<CEnchantComponent>` として含まれます。  
利用される CEnchantComponent は CEnchantMatterImpl で利用したものと同一であるため、ここでの説明は省略します。  

Example Code  
```kotlin
// 効率強化 1 を要素に含むエンチャント本のみを一致する素材とみなす
val enchantStoreMatter: CEnchantmentStoreMatter = CEnchantmentStoreMatterImpl(
  name = "EnchantmentStoreMatter",
  candidate = setOf(Material.ENCHANTMENT_BOOK),
  amount = 1,
  mass = true,
  predicates = null,
  storedEnchantComponents = setOf(
    CEnchantComponent(
      level = 1,
      enchantment = Enchantment.EFFICIENCY,
      strict = EnchantStrict.STRICT
    )
  )
)
```

## CPotionMatterImpl
この実装クラスは CMatter の実装に加えて、ポーション効果を検査条件として取るための [CPotionComponent](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object.matter.potion/-c-potion-component/index.html) の集合を要素に持ちます。(`potionComponents: Set<CPotionComponent>`)  
含まれる CPotionComponent の検査結果がすべて true になる場合のみ、入力されたアイテムが CMatter に一致したとみなされます。  
  
CPotionComponent の要素については以下の通りです。  

- `effect: PotionEffect`: 要求するポーション効果のデータ。参照 [(PaperMC PotionEffect)](https://jd.papermc.io/paper/1.21.4/org/bukkit/potion/PotionEffect.html)
- `strict: CPotionComponent.PotionStrict`:  検査のレベル
	- NOT_STRICT: このポーション効果の存在は検査結果に影響を及ぼさない
	- ONLY_EFFECT: レベルは関係なく、このポーション効果が存在していれば良い
	- STRICT: レベルとポーション効果が一致しなければならない

Example Code  
```kotlin
// 効果時間 100 ticks, 効果レベル 1 の発光(スプラッシュ)ポーションのみを素材としてみなす
val potionMatter: CPotionMatter = CPotionMatterImpl(
  name = "PotionMatter",
  candidate = setOf(Material.POTION, Material.SPLASH_POTION),
  amount = 1,
  mass = true,
  predicates = null,
  potionComponents = setOf(
    CPotionComponent(
      PotionEffect(
        PotionEffectType.GLOWING,
        100, // duration
        1// amplifier
      ),
      CPotionComponent.PotionStrict.STRICT
    )
  )
)
```