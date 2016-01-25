## Installation

1. Dependencies
  - Barebones [timers](https://github.com/bmddota/barebones/blob/source2/game/dota_addons/barebones/scripts/vscripts/libraries/timers.lua) and [notifications](https://github.com/bmddota/barebones/blob/source2/game/dota_addons/barebones/scripts/vscripts/libraries/notifications.lua) libraries.
  - Recommended for file combining: [ModKit](https://github.com/stephenfournier/Dota-2-ModKit/releases)
2. Download the [latest release](https://github.com/MNoya/BuildingHelper/releases)
3. Panorama
    * Copy the panorama folder into **`content/dota_addons/YOURADDON/`**
       - Be wary the [custom_net_tables.txt](https://github.com/MNoya/BuildingHelper/blob/master/scripts/custom_net_tables.txt) file might need manual merging if you already have nettables in your addon!
    * Add the following line to your **`panorama/layout/custom_ui_manifest.xml`**
    ```xml
    <CustomUIElement type="Hud"  layoutfile="file://{resources}/layout/custom_game/building_helper.xml" />
    ```
4. Lua and Datadriven files
    * Copy the scripts folder into **`game/dota_addons/YOURADDON/`**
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