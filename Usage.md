### Building abilities

### Lua API

* BuildingHelper:PlaceBuilding(player, name, location, construction_size, pathing_size, angle)
* BuildingHelper:UpgradeBuilding(building, newName)
* BuildingHelper:RemoveBuilding( building, bForcedKill )
* BuildingHelper:BlockGridSquares(construction_size, pathing_size, location)
* BuildingHelper:BlockPSO(size, location)
* BuildingHelper:AddGridType(size, location, grid_type, shape)
* BuildingHelper:RemoveGridType(size, location, grid_type, shape)
* BuildingHelper:GetCellGridTypes(x,y)
* BuildingHelper:CellHasGridType(x,y,grid_type)
* BuildingHelper:AreaMeetsCriteria( size, location, grid_type, option )
* BuildingHelper:SnapToGrid( size, location )
* BuildingHelper:GetConstructionSize(unit)
* BuildingHelper:GetBlockPathingSize(unit)
* BuildingHelper:MeetsHeightCondition(location)
* IsBuilder(unit)
* IsCustomBuilding(unit)
* DrawGridSquare( x, y, color )

### Map Blockers

Apart from using blocked gridnav terrain to define non-buildable areas, you can also define areas blocked for construction without blocking any pathing. This is done as follows:

1. Creating a block in Hammer (Shift+B) using the trigger material
2. Tying it to a trigger_dota entity (Ctrl+T)
3. Name the entity with the keyword **[bh_blocked](http://puu.sh/mJ8R8/04d93ce306.jpg)**

The shape can only be a rectangle and can not be rotated. If you need different shapes, use more rectangles.