# Events
　CustomCrafter では、いくつかのイベントを Bukkit のイベントと同じように扱えるイベントとして実装しています。  
  
# (Un)RegisterRecipe
　レシピを登録、解除する際にイベントが発行されます。  
このイベントはキャンセル可能です。  
  
Example Code 1
```kotlin
// レシピ登録イベントをリッスンし、不定形レシピの登録のみキャンセルする。
class RegisterRecipeListener(): Listener {
    @EventHandler
    fun RegisterCustomRecipeEvent.onRegister() {
        if (this.recipe.type == CRecipeType.AMORPHOUS) {
            this.setCancelled(true)
        }
    }
}
```
  
Example Code 2
```kotlin
// レシピ登録解除イベントをリッスンし、定型レシピの登録解除のみキャンセルする。
class UnregisterRecipeListener(): Listener {
    @EventHandler
    fun UnregisterCustomRecipeEvent.onUnregister() {
        if (this.recipe.type == CRecipeType.NORMAL) {
            this.setCancelled(true)
        }
    }
}
```

# PreCreateCustomItemEvent
アイテム作成の直前に発行されます。  
キャンセル可能イベントで、キャンセルすると直後のアイテム作成と CreateCustomItemEvent の両方がキャンセルされます。  
  
以下の要素を含みます。
- `player: Player` : クラフトを試みたプレイヤー 
- `view: CraftView` : 入力されたアイテムと配置のペア。詳細→ [(CustomCrafter KDoc) CraftView](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object/-craft-view/index.html)
- `clickType: ClickType` : クリックの種類。詳細→ [(Paper JavaDoc) ClickType](https://jd.papermc.io/paper/1.21.4/org/bukkit/event/inventory/ClickType.html)
  
Example Code 1
```kotlin
// Shift を押しながらのクラフトのみキャンセル
class PreCreateCustomItemEventListener(): Listener {
    @EventHandler
    fun PreCreateCustomItemEvent.onPreCreate() {
        if (this.clickType == ClickType.SHIFT_LEFT) {
            this.setCancelled(true)
        }
    }
}
```
  
\[Notice]
clickType には LEFT もしくは SHIFT_LEFT のみが入ります。  

# CreateCustomItemEvent
アイテム作成時に発行されます。  
キャンセルはできません。  
  
PreCreateCustomItemEvent の要素に加えて、以下の要素を含みます。  
- `result: Search.SearchResult?` : レシピの検索結果。
	- 詳細 1 → [(CustomCrafter KDoc) Search.SearchResult](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.search/-search/-search-result/index.html)
	- 詳細 2 → [(CustomCrafter Wiki) Search]()
  
Example Code 1
```kotlin
// 作成者の名前をコンソールに出力する
class CreateCustomItemEventListener(): Listener {
    @EventHandler
    fun CreateCustomItemEvent.onCreateItem() {
        println("crafter = ${this.player.name}")
    }
}
```

# CustomCrafterAPIPropertiesChangeEvent
CustomCrafterAPI の変更可能なプロパティが変更された場合にのみ発行されます。  
変更前の値と変更後の値を含みます。  

- `propertyName: String`: プロパティの名前
- `old: Property<T>`: 変更前の値 (T 型)
- `new: Property<T>`: 変更後の値 (T 型)

`old` や `new` といった `Property<T>` 型の変数から値を安全に取得するには `PropertyKey<T>` で既に定義されているキーを利用する必要があります。([Property<T>.getOrNull()](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.event/-custom-crafter-a-p-i-properties-change-event/-property/get-or-null.html?query=fun%20%3CS%3E%20getOrNull(key:%20CustomCrafterAPIPropertiesChangeEvent.PropertyKey%3CS%3E):%20S?) /  [PropertyKey<T> (KDoc)](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.event/-custom-crafter-a-p-i-properties-change-event/-property-key/-companion/index.html))

Example Code
```kotlin
// Custom Crafter のインターフェースを開くために設置するブロックの種類が変更されたことをコンソールに出力する
class APIPropertiesChangeListener(): Listener {
    @EventHandler
    fun <T> CustomCrafterAPIPropertiesChangeEvent<T>.onChange() {
        val key = CustomCrafterAPIPropertiesChangeEvent.PropertyKey.BASE_BLOCK
        if (this.propertyName != key.propertyName) {
            return
        }
        val type: Material = this.new.getOrNull(key) ?: return
        println("Custom Crafter のベースブロックが ${type.name} に変更されました！")
    }
}
```


