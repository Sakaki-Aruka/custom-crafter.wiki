
# Events
　CustomCrafter では、いくつかのイベントを Bukkit のイベントと同じように扱えるイベントとして実装しています。  

  
# RegisterRecipe
　レシピを登録する際にイベントが発行されます。  
このイベントはキャンセル可能です。  

[RegisterCustomRecipeEvent (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-register-custom-recipe-event/index.html)
  
Example Code
```kotlin
// 登録されたレシピの名前をすべて出力する
class RegisterRecipeListener(): Listener {
    @EventHandler
    fun RegisterCustomRecipeEvent.onRegister() {
        println("registered recipes: ${this.recipes.joinToString { it.name }}")
    }
}
```

# UnregisterRecipe
レシピの登録を解除する際にイベントが発行されます。  
このイベントはキャンセル可能です。  

[UnregisterCustomRecipeEvent (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-unregister-custom-recipe-event/index.html)
  
Example Code
```kotlin
// 登録解除されたレシピの名前をすべて出力する
class UnregisterRecipeListener(): Listener {
    @EventHandler
    fun UnregisterCustomRecipeEvent.onUnregister() {
        println("unregistered recipes: ${this.recipes.joinToString { it.name }}")
    }
}
```

# CreateCustomItemEvent
アイテム作成時に発行されます。  
キャンセルはできません。  

[CreateCustomItemEvent (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-create-custom-item-event/index.html)
  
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

[CustomCrafterAPIPropertiesChangeEvent (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-custom-crafter-a-p-i-properties-change-event/index.html)

- `propertyName: String`: プロパティの名前
- `oldValue: Property<T>`: 変更前の値 (T 型)
- `newValue: Property<T>`: 変更後の値 (T 型)

`oldValue` や `newValue` といった `Property<T>` 型の変数から値を安全に取得するには `PropertyKey<T>` で既に定義されているキーを利用する必要があります。([Property<T>.getOrNull()](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-custom-crafter-a-p-i-properties-change-event/-property/get-or-null.html) /  [PropertyKey<T> (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-custom-crafter-a-p-i-properties-change-event/-property-key/index.html))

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
        val type: Material = this.newValue.getOrNull(key) ?: return
        println("Custom Crafter のベースブロックが ${type.name} に変更されました！")
    }
}
```


