`slime`: 
Is a variable with the type `IdentifiableTypeGroup`. 

It holds all slimes with the group name 'SlimesGroup'
This includes base slimes and largos.
This is way less computationally expensive then Get<T>(), but it only allows you to get slimes that are available in game.

**MUST BE CALLED IN `SaveDirectorLoading` OR LATER**

If you need members of the group earlier, use Get<SlimeDefinition>(slime);