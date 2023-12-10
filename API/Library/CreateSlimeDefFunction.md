`CreateSlimeDef(string Name, Color32 VacColor, Sprite Icon, SlimeAppearance baseAppearance, string appearanceName, string RefID)`: 

Creates and returns a new `SlimeDefinition`. 

Parameter information:
- `Name` Slime definition name.
- `VacColor` Color of vac slot filler.
- `Icon` Icon inside vac.
- `baseAppearance` The appearance the slime is based off of.
- `appearanceName` Name of the copied appearance.
- `RefID` ID for saving.


Note, you have to set the prefab manually

**MUST BE CALLED IN `SaveDirectorLoading`**