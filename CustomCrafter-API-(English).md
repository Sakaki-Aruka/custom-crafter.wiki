# CustomCrafterAPI
You can configure and retrieve information and operational settings for the **CustomCrafterAPI**.

---

# Functions
You can use the following functions to configure, set, and verify recipes and other settings provided by the CustomCrafterAPI:
- [getRecipes](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/get-recipes.html): Returns all recipes registered in the CustomCrafterAPI.
- [registerRecipe](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/register-recipe.html): Registers a recipe with the CustomCrafterAPI.
- [unregisterReicpe](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/unregister-recipe.html): Unregisters a recipe from the CustomCrafterAPI.
- [hasFullCompatibility](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/has-full-compatibility.html): Checks if there is full compatibility between the specified version string and the current CustomCrafterAPI.
- [getRandomNCoordinates](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/get-random-n-coordinates.html): Returns [CoordinateComponent](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter.api.objects.recipe/-coordinate-component/index.html) instances for a given size.

---

# Preferences
You can set, retrieve, and restore the default settings for the following items:
- BaseBlock: The type of block that must be placed under the crafting table.
- BaseBlockSide: The side length of the block that must be placed under the crafting table.
- ResultGiveCancel: Determines whether the CustomCrafterAPI handles the entire crafting flow when an item is created from the CustomCrafter-exclusive UI.
- UseCustomCraftUI: Determines whether the CustomCrafter-exclusive UI can be opened from a crafting table.
- UseMultipleResultCandidateFeature: Determines whether to enable the mode that displays all matching recipes when multiple recipes match the input items.
- AllCandidateNotDisplayableitem: The item displayed when there is no product available in the mode that displays all recipes matching the input items.

---

# Constants
You can retrieve data for the following items:
- [API_VERSION](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/-a-p-i_-v-e-r-s-i-o-n.html): The CustomCrafterAPI version string (does not include the patch version).
- [IS_STABLE](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/-i-s_-s-t-a-b-l-e.html): Whether the CustomCrafterAPI is a stable version.
- [IS_BETA](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/-i-s_-b-e-t-a.html): Whether the CustomCrafterAPI is a beta version.
- [AUTHORS](https://sakaki-aruka.github.io/custom-crafter/-custom_-crafter/io.github.sakaki_aruka.customcrafter/-custom-crafter-a-p-i/-a-u-t-h-o-r-s.html): The names of the CustomCrafterAPI authors.