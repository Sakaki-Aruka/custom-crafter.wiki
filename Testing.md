CustomCrafter を利用したテストについて  

# Requirements

CustomCrafterAPI をテストで利用するには、PaperAPI のモックライブラリが必要になります。  
CustomCrafterAPI 本体のテストでは [MockBukkit](https://github.com/MockBukkit/MockBukkit) を利用しています。  

# Test

基本的に一般的なソフトウェアのテストと同じように記述しますが、 `CustomCrafterAPI` など一部のクラスはステートフルな振る舞いをするため、実行される際の状態に注意する必要があります。  

テスト例  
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

        CustomCrafterAPI.setCraftUIDesigner(anonymous)

        val nullContext = CraftUIDesigner.Context()
        assertTrue((0..<54).filter { it % 9 > 5 }.map { CoordinateComponent.fromIndex(it) }
            .containsAll(CustomCrafterAPI.getCraftUIDesigner().blankSlots(nullContext).keys)
        )

        CustomCrafterAPI.setCraftUIDesignerDefault()
    }
``` 