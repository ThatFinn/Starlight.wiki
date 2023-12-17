`largos`: 
Is a variable with the type `IdentifiableTypeGroup`. 

It holds largos with the group name 'LargoGroup'
This only includes largos and no base slimes.
This is way less computationally expensive then Get<T>(), but it only allows you to get largos that are available in game.

**MUST BE CALLED IN `SaveDirectorLoading` OR LATER**

If you need members of the group earlier, use Get<SlimeDefinition>(slime);