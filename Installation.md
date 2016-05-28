## Installation


0. **Important Note**: If you were using the [old version of the library](https://github.com/stephenfournier/Dota-2-Building-Helper), make sure to remove all BuildingHelper related scripts from gamemode and order filter.
1. Dependencies
  - Barebones [timers](https://github.com/bmddota/barebones/blob/source2/game/dota_addons/barebones/scripts/vscripts/libraries/timers.lua) and [notifications](https://github.com/bmddota/barebones/blob/source2/game/dota_addons/barebones/scripts/vscripts/libraries/notifications.lua) libraries.
  - Recommended for file combining: [ModKit](https://github.com/stephenfournier/Dota-2-ModKit/releases)
2. Download the [latest release](https://github.com/MNoya/BuildingHelper/releases)
3. Panorama
    * Copy the panorama folder into **`content/dota_addons/YOURADDON/`**
    * Add the following lines to your **`panorama/layout/custom_game/custom_ui_manifest.xml`**
    ```xml
    <CustomUIElement type="Hud"  layoutfile="file://{resources}/layout/custom_game/building_helper.xml" />
    <CustomUIElement type="Hud"  layoutfile="file://{resources}/layout/custom_game/selection.xml" />
    ```
   *Note*: If you have the [latest barebones](https://github.com/bmddota/barebones) you can skip the selection.xml line
4. Lua and Datadriven files
    * Copy the scripts folder into **`game/dota_addons/YOURADDON/`**
      * Note on *Net Tables*: If your game folder didn't have a custom_net_tables.txt file on game scripts folder, ignore this. Otherwise, **don't replace your file** but add these lines inside the `custom_net_tables` list:
    ```c
    "builders",
    "selection",
    "construction_size",
    "building_settings",
    ```

    * In your `addon_game_mode.lua` file, add a require statement
    ```lua
    require("libraries/buildinghelper")
    ```

    * Also add a precache statement inside the `Precache(context)` function
    ```lua
    PrecacheResource("particle_folder", "particles/buildinghelper", context)
    ```
    * Combine the npc keyvalues to make sure all the required units/items/abilities are included
5. Particle files
    - Copy the particles folder into **`content/dota_addons/YOURADDON/`**
    - Copy the materials folder into **`game/dota_addons/YOURADDON/`**