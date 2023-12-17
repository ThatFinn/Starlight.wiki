`baseSlimes`: 
Is a variable with the type `IdentifiableTypeGroup`. 

It holds slimes with the group name 'BaseSlimeGroup'
This only includes base slimes and no largos.
This is way less computationally expensive then Get<T>(), but it only allows you to get baseslimes that are available in game.

**MUST BE CALLED IN `SaveDirectorLoading` OR LATER**

If you need members of the group earlier, use Get<SlimeDefinition>(slime);