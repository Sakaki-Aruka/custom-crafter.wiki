Here is the English translation of the document, formatted within four backticks.

# Events
CustomCrafter implements several events that can be handled in the same way as standard Bukkit events.  
  
# RegisterRecipe
This event is fired when a recipe is registered.  
This event is cancellable.  
  
Example Code
```kotlin
// Listens to the recipe registration event and cancels the registration if the recipe is AMORPHOUS.
class RegisterRecipeListener(): Listener {
    @EventHandler
    fun RegisterCustomRecipeEvent.onRegister() {
        if (this.recipe.type == CRecipeType.AMORPHOUS) {
            this.isCancelled = true
        }
    }
}
```

# UnregisterRecipe
This event is fired when a recipe is unregistered.  
This event is cancellable.  
  
Example Code
```kotlin
// Listens to the recipe unregistration event and cancels only the unregistration of NORMAL (shaped) recipes.
class UnregisterRecipeListener(): Listener {
    @EventHandler
    fun UnregisterCustomRecipeEvent.onUnregister() {
        if (this.recipe.type == CRecipeType.NORMAL) {
            this.isCancelled = true
        }
    }
}
```

# PreCreateCustomItemEvent
This event is fired immediately before an item is created.  
It is a cancellable event; if cancelled, both the subsequent item creation and the `CreateCustomItemEvent` will be aborted.  
  
It contains the following elements:
- `player: Player`: The player attempting to craft.
- `view: CraftView`: A pair containing the input items and their arrangement. Details → [(CustomCrafter KDoc) CraftView](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.object/-craft-view/index.html)
- `clickType: ClickType`: The type of click performed. Details → [(Paper JavaDoc) ClickType](https://jd.papermc.io/paper/1.21.4/org/bukkit/event/inventory/ClickType.html)
  
Example Code 1
```kotlin
// Cancels crafting only when performed with a Shift-click.
class PreCreateCustomItemEventListener(): Listener {
    @EventHandler
    fun PreCreateCustomItemEvent.onPreCreate() {
        if (this.clickType == ClickType.SHIFT_LEFT) {
            this.isCancelled = true
        }
    }
}
```
  
[Notice]
The `clickType` will only contain either `LEFT` or `SHIFT_LEFT`.  

# CreateCustomItemEvent
This event is fired during item creation.  
It cannot be cancelled.  
  
In addition to the elements in `PreCreateCustomItemEvent`, it includes:  
- `result: Search.SearchResult?`: The recipe search result.
    - Details 1 → [(CustomCrafter KDoc) Search.SearchResult](https://sakaki-aruka.github.io/custom-crafter/custom-crafter/io.github.sakaki_aruka.customcrafter.api.search/-search/-search-result/index.html)
    - Details 2 → [(CustomCrafter Wiki) Search]()
  
Example Code 1
```kotlin
// Outputs the crafter's name to the console.
class CreateCustomItemEventListener(): Listener {
    @EventHandler
    fun CreateCustomItemEvent.onCreateItem() {
        println("crafter = ${this.player.name}")
    }
}
```

# CustomCrafterAPIPropertiesChangeEvent
This event is fired only when a mutable property of the CustomCrafterAPI is changed.  
It includes the values before and after the change.  

- `propertyName: String`: The name of the property.
- `oldValue: Property<T>`: The value before the change (Type T).
- `newValue: Property<T>`: The value after the change (Type T).

To safely retrieve values from `Property<T>` variables like `oldValue` or `newValue`, you must use keys already defined in `PropertyKey<T>`. ([Property<T>.getOrNull()](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-custom-crafter-a-p-i-properties-change-event/-property/get-or-null.html) / [PropertyKey<T> (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-custom-crafter-a-p-i-properties-change-event/-property-key/index.html))

Example Code
```kotlin
// Outputs to the console when the block type required to open the CustomCrafter interface is changed.
class APIPropertiesChangeListener(): Listener {
    @EventHandler
    fun <T> CustomCrafterAPIPropertiesChangeEvent<T>.onChange() {
        val key = CustomCrafterAPIPropertiesChangeEvent.PropertyKey.BASE_BLOCK
        if (this.propertyName != key.propertyName) {
            return
        }
        val type: Material = this.newValue.getOrNull(key) ?: return
        println("The CustomCrafter base block has been changed to ${type.name}!")
    }
}
```