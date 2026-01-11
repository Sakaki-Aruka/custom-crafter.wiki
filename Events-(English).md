# Events
In CustomCrafter, several events are implemented as handleable events, just like standard Bukkit events.

# RegisterRecipe
This event is fired when a recipe is registered. 
This event is cancellable.

[RegisterCustomRecipeEvent (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-register-custom-recipe-event/index.html)

Example Code
```kotlin
// Print the names of all registered recipes
class RegisterRecipeListener(): Listener {
    @EventHandler
    fun RegisterCustomRecipeEvent.onRegister() {
        println("registered recipes: ${this.recipes.joinToString { it.name }}")
    }
}
```

# UnregisterRecipe
This event is fired when a recipe is unregistered. 
This event is cancellable.

[UnregisterCustomRecipeEvent (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-unregister-custom-recipe-event/index.html)

Example Code
```kotlin
// Print the names of all unregistered recipes
class UnregisterRecipeListener(): Listener {
    @EventHandler
    fun UnregisterCustomRecipeEvent.onUnregister() {
        println("unregistered recipes: ${this.recipes.joinToString { it.name }}")
    }
}
```

# CreateCustomItemEvent
This event is fired when an item is created. 
It cannot be cancelled.

[CreateCustomItemEvent (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-create-custom-item-event/index.html)

- `result: Search.SearchResult?` : The search result of the recipe.
    - Details 1 → [(CustomCrafter KDoc) Search.SearchResult](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.search/-search/-search-result/index.html)
    - Details 2 → [(CustomCrafter Wiki) Search](https://github.com/Sakaki-Aruka/custom-crafter/wiki/Search-(English))

Example Code 1
```kotlin
// Print the creator's name to the console
class CreateCustomItemEventListener(): Listener {
    @EventHandler
    fun CreateCustomItemEvent.onCreateItem() {
        println("crafter = ${this.player.name}")
    }
}
```

# CustomCrafterAPIPropertiesChangeEvent
This event is fired only when the mutable properties of CustomCrafterAPI are changed. 
It includes both the old and new values.

[CustomCrafterAPIPropertiesChangeEvent (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-custom-crafter-a-p-i-properties-change-event/index.html)

- `propertyName: String`: The name of the property.
- `oldValue: Property<T>`: The value before the change (type T).
- `newValue: Property<T>`: The value after the change (type T).

To safely retrieve values from `Property<T>` types like `oldValue` or `newValue`, you must use the keys already defined in `PropertyKey<T>`. ([Property<T>.getOrNull()](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-custom-crafter-a-p-i-properties-change-event/-property/get-or-null.html) / [PropertyKey<T> (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-custom-crafter-a-p-i-properties-change-event/-property-key/index.html))

Example Code
```kotlin
// Print to the console when the block type used to open the Custom Crafter interface is changed
class APIPropertiesChangeListener(): Listener {
    @EventHandler
    fun <T> CustomCrafterAPIPropertiesChangeEvent<T>.onChange() {
        val key = CustomCrafterAPIPropertiesChangeEvent.PropertyKey.BASE_BLOCK
        if (this.propertyName != key.propertyName) {
            return
        }
        val type: Material = this.newValue.getOrNull(key) ?: return
        println("The base block for Custom Crafter has been changed to ${type.name}!")
    }
}
```