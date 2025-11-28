# Events
CustomCrafter implements several events that can be handled in the same way as Bukkit events.

---

# (Un)RegisterRecipe
An event is fired when a recipe is registered or unregistered.
This event is **cancellable**.

Example Code 1
```kotlin
// Listens for the recipe registration event and cancels the registration of shapeless recipes only.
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
// Listens for the recipe unregistration event and cancels the unregistration of shaped recipes only.
class UnregisterRecipeListener(): Listener {
    @EventHandler
    fun UnregisterCustomRecipeEvent.onUnregister() {
        if (this.recipe.type == CRecipeType.NORMAL) {
            this.setCancelled(true)
        }
    }
}
```

---

# PreCreateCustomItemEvent
This event is fired immediately before item creation.
It is a **cancellable** event. If cancelled, both the subsequent item creation and the `CreateCustomItemEvent` are cancelled.

It includes the following elements:
- `player: Player`: The player who attempted to craft.
- `view: CraftView`: A pair of input items and their placement. Details → [(CustomCrafter KDoc) CraftView](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.objects/-craft-view/index.html)
- `clickType: ClickType`: The type of click. Details → [(Paper JavaDoc) ClickType](https://jd.papermc.io/paper/1.21.4/org/bukkit/event/inventory/ClickType.html)

Example Code 1
```kotlin
// Cancels crafting only when Shift is held down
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
The `clickType` will only be `LEFT` or `SHIFT_LEFT`.

---

# CreateCustomItemEvent
This event is fired when an item is created.
It **cannot be cancelled**.

In addition to the elements of `PreCreateCustomItemEvent`, it includes the following element:
- `result: Search.SearchResult?`: The result of the recipe search.
    - Details 1 → [(CustomCrafter KDoc) Search.SearchResult](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.search/-search/-search-result/index.html)
    - Details 2 → [(CustomCrafter Wiki) Search#search](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.search/-search/search.html)

Example Code 1
```kotlin
// Outputs the crafter's name to the console
class CreateCustomItemEventListener(): Listener {
    @EventHandler
    fun CreateCustomItemEvent.onCreateItem() {
        println("crafter = ${this.player.name}")
    }
}
```

---

# CustomCrafterAPIPropertiesChangeEvent
This event is only fired when a mutable property of the CustomCrafterAPI is changed.
It includes the old value and the new value of the property.

- `propertyName: String`: The name of the property.
- `old: Property<T>`: The old value (of type T).
- `new: Property<T>`: The new value (of type T).

To safely retrieve the value from variables of type `Property<T>`, such as `old` or `new`, you must use a key already defined in `PropertyKey<T>`. ([Property<T>.getOrNull()](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-custom-crafter-a-p-i-properties-change-event/-property/get-or-null.html) / [PropertyKey<T> (KDoc)](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.event/-custom-crafter-a-p-i-properties-change-event/-property-key/index.html))

Example Code
```kotlin
// Outputs to the console that the type of block required to open the Custom Crafter interface has changed
class APIPropertiesChangeListener(): Listener {
    @EventHandler
    fun <T> CustomCrafterAPIPropertiesChangeEvent<T>.onChange() {
        val key = CustomCrafterAPIPropertiesChangeEvent.PropertyKey.BASE_BLOCK
        if (this.propertyName != key.propertyName) {
            return
        }
        val type: Material = this.new.getOrNull(key) ?: return
        println("Custom Crafter's base block has been changed to ${type.name}!")
    }
}
```