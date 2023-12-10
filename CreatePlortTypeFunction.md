`CreatePlortType(string Name, Color32 VacColor, Sprite Icon, string RefID, float marketValue, float marketSaturation)`:

Creates a new plort identifiable type (Returns `IdentifiableType`)

Parameter information:
- `Name` Name of the plort type.
- `VacColor` Color of the vac slot filler.
- `Icon` The image inside the vac slot.
- `RefId` The saving ID.
- `marketValue` Base value of the plort on the plort market.
- `marketSaturation` The saturation of the plort on the plort market.


Note, you have to set the prefab manually

**MUST BE CALLED IN `SaveDirectorLoading`**