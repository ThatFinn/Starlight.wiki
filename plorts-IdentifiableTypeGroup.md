`plorts`: 
Is a variable with the type `IdentifiableTypeGroup`. 

It holds food items with the group name 'PlortGroup' and that are labeled as plort.
This is way less computationally expensive then Get<T>(), but it only allows you to get plorts that are available in game.

**MUST BE CALLED IN `SaveDirectorLoading` OR LATER**

If you need members of the group earlier, use Get<IdentifiableType>(name);