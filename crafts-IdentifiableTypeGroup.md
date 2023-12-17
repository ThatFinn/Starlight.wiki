`crafts`: 
Is a variable with the type `IdentifiableTypeGroup`. 

It holds SlimeScience items with the group name 'CraftGroup.
This is way less computationally expensive then Get<T>(), but it only allows you to get SlimeScience items that are available in game.

**MUST BE CALLED IN `SaveDirectorLoading` OR LATER**

If you need members of the group earlier, use Get<IdentifiableType>(name);