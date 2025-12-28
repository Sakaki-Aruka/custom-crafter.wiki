# Testing with CustomCrafter

# Requirements

To use CustomCrafterAPI in your tests, a mock library for the PaperAPI is required.  
The core CustomCrafterAPI tests utilize [MockBukkit](https://github.com/MockBukkit/MockBukkit).

# Test

Tests are generally written in the same manner as standard software testing. However, since some classes such as `CustomCrafterAPI` exhibit stateful behavior, you must be mindful of the state at the time of execution.

Test Example
```kotlin
    @Test
    fun craftUIDesignerTest() {
        val anonymous = object: CraftUIDesigner {
            override fun blankSlots(context: CraftUIDesigner.Context): Map<CoordinateComponent, ItemStack> {
                val blank = ItemStack.of(Material.STONE)
                return (0..<54).filter { it % 9 > 5 }
                    .map { CoordinateComponent.fromIndex(it) }
                    .associateWith { blank }
            }

            override fun makeButton(context: CraftUIDesigner.Context): Pair<CoordinateComponent, ItemStack> {
                return CoordinateComponent.fromIndex(35) to ItemStack.of(Material.STONE)
            }

            override fun resultSlot(context: CraftUIDesigner.Context): CoordinateComponent {
                return CoordinateComponent.fromIndex(44)
            }

            override fun title(context: CraftUIDesigner.Context): Component {
                return "".toComponent()
            }
        }

        // Set the custom designer
        CustomCrafterAPI.setCraftUIDesigner(anonymous)

        val nullContext = CraftUIDesigner.Context()
        assertTrue((0..<54).filter { it % 9 > 5 }.map { CoordinateComponent.fromIndex(it) }
            .containsAll(CustomCrafterAPI.getCraftUIDesigner().blankSlots(nullContext).keys)
        )

        // Reset to default to avoid affecting other tests due to stateful behavior
        CustomCrafterAPI.setCraftUIDesignerDefault()
    }
```