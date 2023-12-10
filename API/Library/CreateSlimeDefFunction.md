`CreateSlimeDef(string Name, Color32 VacColor, Sprite Icon, SlimeAppearance baseAppearance, string appearanceName, string RefID)`: 

Creates and returns a new `SlimeDefinition`. 

Parameter information:
- `Name` Slime definition name.
- `VacColor` Color of vac slot filler.
- `Icon` Icon inside vac.
- `baseAppearance` Appearance that the slime is based off of.
- `appearanceName` Name of copied appearance.
- `RefID` ID for saving.


Note, you have to set the prefab manually

**MUST BE CALLED IN `SaveDirectorLoading`**