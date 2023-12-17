## THIS PAGE IS CURRENTLY UNDER CONSTRUCTION!
`LibraryUtils.cs` or `SR2E.Library.LibraryUtils` is the main part of the library.

There are many methods, fields, properties that are there for you to use.

When creating with this, you should use `using static SR2E.Library.LibraryUtils`

## Functions

[CreateSlimeDef](https://github.com/ThatFinnDev/SR2Essentials/wiki/CreateSlimeDefFunction)

[GetIdentifiableType](https://github.com/ThatFinnDev/SR2Essentials/wiki/GetIdentifiableType)

[AddStructure](https://github.com/ThatFinnDev/SR2Essentials/wiki/AddStructure)

[AddTranslation](https://github.com/ThatFinnDev/SR2Essentials/wiki/AddTranslationFunction)

[CreateEatmap](https://github.com/ThatFinnDev/SR2Essentials/wiki/CreateEatmapFunction)

[MergeDiet](https://github.com/ThatFinnDev/SR2Essentials/wiki/MergeDiet)

[SwitchSlimeAppearances](https://github.com/ThatFinnDev/SR2Essentials/wiki/SwitchSlimeAppearances)

[SpawnActor](https://github.com/ThatFinnDev/SR2Essentials/wiki/SpawnActorFunction)

[CreatePlortType](https://github.com/ThatFinnDev/SR2Essentials/wiki/CreatePlortTypeFunction)

[MelonPreferences_Entry.disableWarning](https://github.com/ThatFinnDev/SR2Essentials/wiki/MelonPreferences_Entry.disableWarning)


`IdentifiableType.MakeSellable(this IdentifiableType ident, float marketValue, float marketSaturation, bool hideInMarket=false)` - Makes an IdentifiableType sellable

`IdentifiableType.MakeNOTSellable()` - Makes an IdentifiableType not sellable

`Type.il2cppTypeof()` - Returns injected il2cpp type of type it's called in

`Get<T>(string name)` - Run this to get any object using only its type and its name.

`GetSlime(string name)` - Get an entry with the provided name from the [slimes IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/slimes-IdentifiableTypeGroup)

`GetBaseSlime(string name)` - Get an entry with the provided name from the [baseSlimes IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/baseSlimes-IdentifiableTypeGroup)

`GetLargo(string name)` - Get an entry with the provided name from the [largos IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/largos-IdentifiableTypeGroup)

`GetPlort(string name)` - Get an entry with the provided name from the [plorts IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/plorts-IdentifiableTypeGroup)

`GetCraft(string name)` - Get an entry with the provided name from the [crafts IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/crafts-IdentifiableTypeGroup)

`GetFood(string name)` - Get an entry with the provided name from the [food IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/food-IdentifiableTypeGroup)

`GetFruit(string name)` - Get an entry with the provided name from the [fruits IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/fruits-IdentifiableTypeGroup)

`GetMeat(string name)` - Get an entry with the provided name from the [meat IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/meat-IdentifiableTypeGroup)

`GetVeggie(string name)` - Get an entry with the provided name from the [veggies IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/veggies-IdentifiableTypeGroup)

`GameObject.getObjRec<T>(string name)` - Gets a child from the game object it's called on, only using its name and type.
`Transform.getObjRec<T>(string name)` - Read above.

`GameObject.getAllChildren()` - Returns a list of GameObject which are all children of this object.
`Transform.getAllChildren()` - Read above.

`GameObject.RemoveComponent<T>()` - Removes a component from a gameobject and returns true if it was successful.
`Transform.RemoveComponent<T>()` - Read above.

## Variables

[slimes IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/slimes-IdentifiableTypeGroup)

[baseSlimes IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/baseSlimes-IdentifiableTypeGroup)

[largos IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/largos-IdentifiableTypeGroup)

[meat IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/meat-IdentifiableTypeGroup)

[food IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/food-IdentifiableTypeGroup)

[veggies IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/veggies-IdentifiableTypeGroup)

[fruits IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/fruits-IdentifiableTypeGroup)

[plorts IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/plorts-IdentifiableTypeGroup)

[crafts IdentifiableTypeGroup](https://github.com/ThatFinnDev/SR2Essentials/wiki/crafts-IdentifiableTypeGroup)

[weatherStates Il2CppArrayBase WeatherStateDefinition](https://github.com/ThatFinnDev/SR2Essentials/wiki/weatherStates-Il2CppArrayBase-WeatherStateDefinition-)

`inGame` - Use this boolean to tell if the game is loaded in. (in gameplay, such as on the ranch)

`IdentifiableType.isSellable` - Use this boolean to tell if an IdentifiableType is sellable.
